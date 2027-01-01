# Nextcloud: TLS on both VPN hops

**Status:** in progress; architecture accepted, Root CA, Intermediate CA, and origin certificate created and verified; deployment pending.  
**Decision date:** 2027-01-01  
**Scope:** the existing Nextcloud service hosted on Marvlin and reached through the Tailscale/Headscale network.

## Decision

Use HTTPS on both proxy hops (Option B):

1. A VPN client connects to `https://nextcloud.dmz.contact`.
2. The Hetzner reverse proxy terminates public TLS with its Let's Encrypt certificate.
3. Hetzner opens a second, independently verified TLS connection over the Tailscale network to Marvlin.
4. Marvlin's nginx proxy terminates that origin TLS connection and forwards HTTP to the Nextcloud application on its isolated Docker network.

The service is intended to remain VPN-only. Public DNS and the public certificate do not authorize or provide public application access. Headscale split DNS directs the service name to the Hetzner VPN-side endpoint for connected clients.

## Logical topology

```text
VPN client
  |
  | HTTPS: nextcloud.dmz.contact
  | Tailscale / Headscale
  v
Hetzner reverse proxy
  - public Let's Encrypt certificate
  - TLS termination
  - upstream certificate and hostname verification REQUIRED
  |
  | HTTPS over Tailscale
  | verify Marvlin private CA chain
  | verify DNS SAN: nextcloud-origin.dmz.contact
  v
Marvlin nginx reverse proxy
  - private-CA-issued origin certificate
  - TLS termination
  |
  | HTTP on isolated Docker network only
  v
Nextcloud application
```

The concrete Tailscale addresses and host-specific operational details are maintained in the private deployment evidence, not duplicated in this public repository.

## Security requirements

- Do not expose Marvlin directly to the public Internet.
- Bind the Marvlin origin HTTPS listener only to its Tailscale interface/address.
- Hetzner must use `proxy_ssl_verify on`, a deliberately configured trust bundle, SNI, and the expected origin DNS name. Encryption without certificate and hostname verification is not an acceptable implementation.
- The expected origin identity is `nextcloud-origin.dmz.contact`; the origin certificate must contain this exact DNS SAN and the `serverAuth` extended key usage.
- The public-facing name remains `nextcloud.dmz.contact` and uses the Hetzner Let's Encrypt certificate.
- Never transfer the Root CA private key or any CA private key to Hetzner, GitHub, or this repository. Only public CA certificates may be distributed.
- Never commit private keys, passphrases, CSRs containing private material, access tokens, or host evidence containing secrets.
- Keep the existing Marvlin HTTP listener on port 8080 as a rollback path until end-to-end HTTPS acceptance is complete. It must not be mistaken for the final transport.
- Do not change public DNS as part of this migration.
- Nextcloud trusted domains, trusted proxies, overwrite host/protocol/CLI URL, and forwarded headers must be aligned with the final proxy topology and then tested.

## Private CA status — 2027-01-01

The Root CA was created on Marvlin and verified successfully.

| Property | Verified value |
|---|---|
| Subject / issuer | `CN=Marvlin Nextcloud Root CA` (self-signed) |
| Key | RSA 4096-bit, encrypted with AES-256-CBC |
| Signature | SHA-384 |
| Validity | 2027-01-01 through 2036-12-29 |
| Basic constraints | critical, `CA:TRUE, pathlen:1` |
| Key usage | critical, `keyCertSign,cRLSign` |
| Private-key permissions | `root:root 0600` |
| Public-certificate permissions | `root:root 0644` |
| Self-verification | `openssl verify -CAfile root-ca.crt root-ca.crt` → `OK` |
| Encrypted-key check | Valid key check succeeded with the correct passphrase; an invalid passphrase was rejected |

The Root CA private key and public certificate are stored under `/home/dome/private-ca/` on Marvlin. The key is encrypted and root-readable only. This is not equivalent to offline storage. The Root CA has signed the Intermediate CA; the Root key should now be taken out of routine use. Its protected backup/recovery procedure still needs to be documented. Do not delete or relocate it without an explicit, verified recovery plan.

Root certificate SHA-256 fingerprint:

```text
30:F4:FC:72:F0:8F:2E:C4:D4:3C:F5:AE:2B:F0:30:C0:D1:CD:FF:14:68:0F:2A:74:31:6E:B9:6F:4F:EA:98:2D
```

Evidence generated on Marvlin (root-only directory):

- `/root/nextcloud-https-evidence/root-ca-creation-20270101T153024Z.txt`
- `/root/nextcloud-https-evidence/root-ca-verification-20270101T153135Z.txt`

No private key or passphrase is stored in this repository.

### Intermediate CA — created and verified

The Intermediate CA was generated on Marvlin and signed by the Root CA on 2027-01-01. The certificate chain verification against the Root CA succeeded.

| Property | Verified value |
|---|---|
| Subject | `CN=Marvlin Nextcloud Intermediate CA` |
| Issuer | `CN=Marvlin Nextcloud Root CA` |
| Key | RSA 4096-bit, encrypted with AES-256-CBC |
| Signature | SHA-384 with RSA |
| Validity | 2027-01-01 15:37:05 UTC through 2035-03-20 15:37:05 UTC |
| Basic constraints | critical, `CA:TRUE, pathlen:0` |
| Key usage | critical, `keyCertSign,cRLSign` |
| Private-key permissions | `root:root 0600` |
| Public-certificate permissions | `root:root 0644` |
| Chain verification | `openssl verify -CAfile root-ca.crt intermediate-ca.crt` → `OK` |

Intermediate certificate SHA-256 fingerprint:

```text
E4:D9:DB:9A:52:D2:22:FF:25:C6:FE:40:AB:C1:45:5C:2E:BA:FB:44:C3:11:C1:56:7C:21:F5:7B:5D:B8:1B:F9
```

The encrypted Intermediate private key, CSR, certificate, and extension file remain on Marvlin under `/home/dome/private-ca/`. Only the public certificate is eligible for distribution. Creation evidence:

- `/root/nextcloud-https-evidence/intermediate-ca-creation-20270101T153601Z.txt`

No private key or passphrase is stored in this repository.

### Origin server certificate — issued and verified

The origin leaf certificate was issued by the Intermediate CA on Marvlin. Chain validation, TLS server purpose, and exact DNS hostname verification all succeeded.

| Property | Verified value |
|---|---|
| Subject / SAN | `nextcloud-origin.dmz.contact` |
| Issuer | `CN=Marvlin Nextcloud Intermediate CA` |
| Key | RSA 3072-bit, unencrypted for unattended nginx startup; `root:root 0600` |
| Signature | SHA-384 with RSA |
| Validity | 2027-01-01 15:39:35 UTC through 2028-02-02 15:39:35 UTC |
| Basic constraints | critical, `CA:FALSE` |
| Key usage | critical, `digitalSignature,keyEncipherment` |
| Extended key usage | `serverAuth` |
| Subject alternative name | `DNS:nextcloud-origin.dmz.contact` |
| Chain / purpose / hostname | `openssl verify -CAfile root-ca.crt -untrusted intermediate-ca.crt -purpose sslserver -verify_hostname nextcloud-origin.dmz.contact nextcloud-origin.crt` → `OK` |
| Key/certificate match | Public-key SHA-256 hashes match |

Origin certificate SHA-256 fingerprint:

```text
C3:7A:1A:70:B0:A6:AB:4D:47:7F:6A:8D:A0:94:50:91:E2:ED:40:1B:B3:73:2F:4D:66:29:3C:EE:B8:5C:13:F6
```

The origin private key remains on Marvlin under `/home/dome/private-ca/nextcloud-origin.key`. The server full-chain file contains the leaf certificate followed by the Intermediate certificate; the Root certificate is not sent by the server. Only public CA certificates and the public origin certificate/full chain may be distributed to Hetzner. No private key or passphrase is stored in this repository.

Creation evidence:

- `/root/nextcloud-https-evidence/origin-cert-creation-20270101T153919Z.txt`

## Implementation status

| Milestone | Status |
|---|---|
| Agree on dual-hop HTTPS architecture | Accepted |
| Create and verify encrypted Root CA on Marvlin | Complete |
| Create Intermediate CA signed by Root CA | Complete; chain and CA extensions verified |
| Issue Marvlin origin certificate with DNS SAN and serverAuth | Complete; chain, TLS purpose, hostname, and key match verified |
| Transfer public CA trust material to Hetzner and verify fingerprint | Pending |
| Add Marvlin HTTPS listener and Tailscale-only port mapping | Pending |
| Configure Hetzner upstream TLS verification and SNI | Pending |
| Test end-to-end HTTPS and negative certificate/hostname cases | Pending |
| Align Nextcloud proxy/overwrite settings | Pending |
| Verify CalDAV/CardDAV, uploads, redirects, clients, and renewal | Pending |
| Retire port 8080 rollback only after acceptance | Pending |

## Acceptance criteria

Do not mark the migration complete until all of the following are demonstrated and retained as evidence:

1. A connected VPN client reaches the public service name over HTTPS.
2. Hetzner presents the expected Let's Encrypt certificate.
3. Hetzner reaches Marvlin over Tailscale using HTTPS.
4. Hetzner validates the complete private CA chain and the exact origin DNS identity; tests with an untrusted CA and a wrong hostname fail.
5. Marvlin's origin listener is not reachable through a public interface.
6. The Marvlin-to-Nextcloud HTTP hop remains confined to the intended Docker network.
7. Nextcloud produces correct HTTPS URLs and forwarded-client information.
8. Browser access, WebDAV, CalDAV/CardDAV, large uploads, and representative clients work.
9. Public certificate renewal and private origin certificate renewal/distribution are documented and tested.
10. Rollback is documented and port 8080 is retained until acceptance.

## Operational notes

- Make changes in small, evidence-backed milestones.
- Capture command output, exit status, UTC timestamps, and checksums in the protected evidence directory on the relevant host.
- Do not publish raw evidence, private configuration, or secret-bearing logs to this repository.
- Do not reload or recreate either proxy until configuration validation succeeds and a rollback path is available.
