# Internal PKI and service TLS architecture

**Status:** architecture baseline; implementation and CA-policy details remain subject to review.  
**Scope:** VPN-connected services and clients. No live private keys, passwords, CA fingerprints, host addresses, or deployment secrets belong here.

## 1. Normative baseline

- Every independently addressed service has its own TLS service identity and server certificate.
- Each service instance should have its own private key. Never copy one private key across unrelated services or hosts.
- HTTP application traffic uses HTTPS only. Plain HTTP is permitted only for a narrowly documented bootstrap or ACME challenge exception; it must not carry application sessions, credentials, or data.
- Non-HTTP protocols use their native TLS mode where supported. Do not label a protocol HTTPS when it is not HTTP.
- Service-to-service connections use authenticated TLS where supported. Validate the peer certificate and expected service identity; encryption without identity verification is insufficient.
- VPN transport encryption and application TLS are complementary layers. VPN membership does not replace service authentication or TLS.
- Fail closed on missing, expired, untrusted, name-mismatched, or revoked certificates. No silent plaintext fallback.

## 2. PKI trust architecture

The intended hierarchy is:

1. **Offline Root CA** — trust anchor, used only to sign or renew subordinate CA certificates. Its private key is not present on routine service hosts or in Kubernetes.
2. **Issuing Intermediate CA** — protected signing authority for service certificates, with narrowly defined certificate profiles and issuance policy.
3. **Service leaf certificates** — one service identity per certificate; SAN is authoritative for hostname verification; leaf certificates have CA:FALSE and serverAuth EKU.

The existing internal CA hierarchy has been validated for its current origin certificate. Reuse of the existing Intermediate CA for a wider service namespace is **not yet an approved policy decision**. Before broad issuance, review its name, scope, key protection, constraints, issuance records, renewal and revocation procedures. If its current service-specific identity is too narrow, establish a separate general-purpose issuing intermediate signed by the offline Root CA. Do not create another Root CA merely to add services.

The PKI must be autonomous and recoverable independently of the VPN management application, Kubernetes, Mini-HQ, NK-Admin, or any single workload cluster. These systems may request, consume, inventory, and monitor certificates; they must not be runtime dependencies for Root CA recovery or signing-authority recovery.

## 3. Certificate profile

Every service leaf certificate must have:

- critical Basic Constraints with CA:FALSE;
- Key Usage appropriate to the key algorithm and TLS implementation;
- Extended Key Usage serverAuth;
- Subject Alternative Name (SAN) containing the exact service DNS identity;
- Subject Key Identifier and Authority Key Identifier;
- a bounded lifetime and documented renewal threshold;
- a unique private key generated for the service instance or endpoint.

Do not rely on Common Name (CN) alone. Do not issue wildcard certificates by default. Add multiple SANs only when they are aliases for the same logical service and share the same trust boundary and operational owner. Separate unrelated services and independently administered endpoints.

Client certificates are a separate policy and are not implied by this server-certificate standard. WireGuard peer keys remain WireGuard credentials; X.509 server certificates do not replace WireGuard peer identity or authorization.

## 4. DNS and network boundaries

- Internal service names resolve only through the VPN's authenticated internal DNS view.
- Do not publish internal-only A/AAAA records in public DNS.
- A certificate can remain valid when its hostname has no public A/AAAA record; DNS-01 is an option for public ACME issuers, while an internal CA does not require public DNS.
- Firewall and reverse-proxy policy must independently restrict service access to authorized VPN identities/subnets. Private DNS is not an access-control boundary.
- Publicly reachable VPN control-plane/bootstrap endpoints, if required for remote client enrollment or connectivity, are explicitly documented exceptions. Do not make the control plane unreachable by requiring an already-established VPN to bootstrap the VPN itself.
- Never close shared listener ports globally without accounting for other virtual hosts and control-plane services on those ports.

## 5. Issuance, renewal, revocation

The operational design must provide:

- a service inventory mapping service name, owner, host/instance, SANs, issuer, certificate serial/fingerprint, validity, renewal method, and deployment location;
- a documented and auditable issuance workflow. The CA private key must never be copied to service hosts, CI runners, or Kubernetes workloads;
- automated renewal where practical, with alerting before expiry and verification after deployment;
- a tested revocation process and documented client enforcement mechanism (CRL, OCSP, short-lived certificates, or another explicit approach);
- atomic certificate/key deployment, ownership and file permissions, service reload, and post-deployment TLS verification;
- backup and recovery procedures for CA certificates, encrypted private keys, issuance state, and revocation state. Never store unencrypted CA private keys in Git;
- fail-closed handling for unavailable CA, failed renewal, invalid chain, or failed deployment. Existing valid certificates may continue until expiry according to policy; never silently downgrade transport security.

A specific CA management product or automation mechanism has not yet been selected. Prefer self-hosted, free/open-source components and existing hardware; avoid introducing a paid hosted PKI or mandatory external relay/service.

## 6. Client trust

- Install and manage the Root CA trust anchor on each supported client through a controlled procedure.
- Distribute the Root CA certificate, never the Root CA private key.
- Ensure applications use the operating system trust store where possible; document applications that maintain a separate trust store.
- Test hostname validation, full chain construction, expiry handling, and revocation behavior on Linux, Windows, macOS, and Android as applicable.
- Never instruct users to bypass certificate warnings or disable verification.

## 7. Relationship to the VPN and Kubernetes repositories

This repository owns VPN-side requirements: internal naming and DNS boundaries, VPN access policy, client trust onboarding, and the requirement that services use authenticated TLS.

The DomiZ-DMZ/k3s repository owns Kubernetes-specific integration: ingress termination, workload-to-workload TLS, certificate delivery to workloads, and cluster monitoring. Kubernetes must consume the independent PKI; it must not host or become a recovery dependency for the offline Root CA.

## 8. Acceptance criteria

- Every in-scope service is inventoried and has a unique service certificate and private key.
- Clients validate the expected SAN and full trusted chain.
- No application data or credentials traverse plaintext HTTP.
- Service-to-service TLS verifies peer identity wherever supported.
- Internal DNS records are not publicly published.
- Network access remains restricted independently of DNS.
- Renewal, expiry alerting, revocation, and recovery have been tested.
- No private keys, passphrases, tokens, or recovery material are present in repository history.
- Operational changes are separately approved, tested, evidenced, and rollback-capable.

## 9. Open decisions

- Whether to retain the current service-named Intermediate CA for a broader namespace or issue a dedicated general-purpose Intermediate CA.
- CA issuance and renewal automation, including signer isolation and audit format.
- Certificate lifetime and renewal thresholds.
- Revocation mechanism and client enforcement.
- Exact service inventory, DNS names, and per-service owners.
- Whether any protocol-specific legacy exception is necessary; each exception requires an owner, reason, scope, expiry, and compensating controls.
