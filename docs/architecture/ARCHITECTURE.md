# Architecture foundation

**Status:** Architecture in progress  
**Working branch:** `architecture/foundation`  
**Canonical branch:** `main` (must remain unchanged during this work)

This document records confirmed decisions separately from unresolved decisions. Provisional examples are not production configuration.

## 1. Goals and non-goals

Build a self-hosted WireGuard VPN with a small registration and access-management portal. Users are managed as accounts and devices; groups map to separately routed network segments. The design prioritizes least privilege, simple onboarding, operational transparency, and data minimization.

The service does not establish or verify civil/legal identity. A username is a chosen account label. The system verifies only control of the submitted email delivery path and the registered OpenPGP key.

## 2. Confirmed architectural decisions

### 2.1 VPN data plane

- Replace Headscale/Tailscale with directly managed Linux WireGuard.
- Use the standard WireGuard kernel implementation and `wireguard-tools`; do not introduce a VPN control-plane product as a dependency.
- Keep a small privileged server-side management component (working name: `vpnctl`) for peer, address, group, and firewall lifecycle operations.
- Generate each device's WireGuard private key on that device. The server receives and stores only the public key.
- Assign a unique VPN address to each device. On the server, each peer's `AllowedIPs` is limited to that device's individual address (/32 for IPv4, /128 for IPv6), not an entire group subnet.
- Use a separate subnet per group. Subnet separation alone is not isolation: firewall policy must default-deny group-to-group and client-to-client traffic, with explicit exceptions only.
- Do not assume all groups can communicate. Cross-group access requires an explicit administrative grant.
- A member's ordinary network access is limited to the member's own group segment and explicitly authorized resources; membership alone grants no access to another group's subnet or services.
- A registration request or invitation never activates a VPN peer automatically. An administrator reviews the request and assigns/approves group membership; each device has its own WireGuard key pair and unique VPN address, and its peer is activated only after the required approval and provisioning steps.
- Only the principal system administrator (Hauptadministrator) may assign or change administrator roles. Ordinary group members cannot promote themselves or others.
- Preserve the existing Headscale deployment and client access during planning. No cutover, firewall change, or removal of old addresses until a tested migration plan is approved.

### 2.2 Registration and group lifecycle

The public registration form requires:
- chosen username;
- email address;
- desired group name as free text;
- optional message.

The public interface must not disclose whether a requested group already exists. A request does not create a group or grant access. Group creation and membership approval are administrative actions. A new group request must be visibly flagged for administrators as requiring group creation. The group model supports both long-lived general-purpose groups and topic-/project-specific groups. The currently discussed examples are `Administration`, `Infrastruktur`, `Familie`, `Gäste`, and `Die Haiden`; this is not yet a complete or closed catalogue. `Die Haiden` is an ordinary full-featured group, with its own subnet and the same membership, invitation, permission, and notification capabilities as any project group. Group names are human-readable labels; implementations should also assign stable unique internal identifiers.

Every invitation requires explicit approval by either an administrator of the target group or a system administrator. An invitation or an invitation request alone never creates membership or grants VPN access. The workflow should be low-friction for authorized approvers (a clear pending queue and a small number of deliberate actions to approve or reject), while preventing uncontrolled group growth. Any group member may initiate an invitation only for their own group. Members cannot initiate invitations into other groups. Initiating an invitation does not confer approval authority. A group administrator of the target group may approve any pending invitation for that group, including one they initiated themselves; a system administrator may also approve it. A second, independent approver is not required. If the inviter and approver are the same person, that fact must be explicit in the administrative record and in the notification. Group members may formally object to a pending invitation. The group's internal communication channel is the standard place to discuss the invitation and seek consensus; access to that discussion follows current group membership. Objections are submitted to the group administrator and/or system administrator for review; they are not silently discarded or treated as an automatic rejection. If a majority of the group objects, the invitation is suspended and the inviter is prompted to seek consensus within the group before the invitation can proceed. The invitation remains suspended while this consensus process is unresolved; an administrator must not bypass that suspension merely by approving the invitation. The objection majority is measured against all existing members of the target group, not merely those who participate or cast an objection. A majority therefore requires more than half of the existing group membership to object; non-responses and abstentions do not reduce the denominator and are not themselves counted as objections. The membership denominator is frozen at the moment the planned invitation is first formally announced/issued to the group for consideration. The system records the set and count of existing group members at that moment; later joins or departures do not retroactively change the denominator for that invitation. The objection period, definition/evidence of consensus, and procedure for resuming or closing a suspended invitation remain to be specified. Eligibility checks, pending-invitation limits, expiry, reminders, and abuse controls also remain to be specified. Group membership changes are auditable lifecycle events. After a successful join, all members who already belong to that same group are notified; other groups are not notified. This notification is a transparency measure and identifies the new member, inviter, approver, group, and event time. If inviter and approver are identical, the notification must show that clearly rather than implying two different people.

### 2.3 Network confidentiality and member isolation

- Membership in the same group does not grant a member the ability to observe, capture, inspect, redirect, or interfere with another member's VPN traffic.
- VPN transport must remain cryptographically protected between device endpoints and the VPN gateway. Group membership must not create shared packet visibility or weaken peer authentication.
- Client-to-client traffic is denied by default, including between members of the same group. Any explicitly permitted application access must not grant general packet-capture or network-interception capability.
- Group membership is an authorization scope, not a shared trusted network. Shared subnets or routes must not be implemented in a way that exposes other members' packets.
- Protection against a compromised VPN gateway, endpoint, or application server is a separate threat-model question; WireGuard transport encryption alone does not provide end-to-end encryption for application messages.

### 2.3 Internal group communication

- Every group must have its own internal communication channel as a standard portal capability. The channel supports day-to-day group communication and, in particular, discussion of invitations, objections, and consensus-building.
- Access is limited to current members of the respective group. Membership changes must be reflected in channel authorization; suspended, removed, or revoked members must not retain access.
- The channel must support a clear, attributable record of invitation-related objections and the resulting administrative handling, without treating silence as consent.
- The internal communication capability must support both shared group conversations and private direct messages between members of the same group. Direct messages are available only between users who are current members of that group; cross-group direct messaging rules remain separate and must not be inferred from membership in one shared group.
- Group members must not be able to read or intercept one another's private messages or communication traffic merely because they share group membership.
- **Confirmed: end-to-end encryption is mandatory for all group conversations and private direct messages.** The portal, application server, database operators, system administrators, and service operators must not be able to decrypt or read message content. Only the authorized current group members or the actual direct-message participants may decrypt the respective content. Server/database access alone must never be sufficient to recover plaintext. This is a security boundary, not an optional feature.
- The portal may process only the metadata strictly necessary to route, authorize, deliver, and manage messages. The exact metadata fields, their visibility, retention, and deletion rules remain open. The cryptographic protocol, key establishment, membership-change handling, device synchronization, key rotation/revocation, and recovery behavior must be designed before implementation; none may introduce a server-side plaintext or escrow capability.
- **Confirmed: message decryption keys remain on users' end devices.** The portal, application server, database, backups, and administrators must not receive or hold private message-decryption keys or a server-side key escrow copy. Decryption takes place only on authorized end devices.
- **Confirmed: message and attachment retention is one calendar month** from the message's send time (calendar-month arithmetic, not a fixed 30-day interval). Retrieval or forwarding does not extend the expiry. The same expiry applies to all associated attachments.
- **Confirmed: clients must not persistently store message history or attachment copies.** Official clients may hold the material temporarily as required to display and use it, but must not create durable local message/attachment archives. The detailed handling of transient memory, caches, operating-system backups, notifications, and key material remains a security-design requirement.
- **Confirmed: backups are complete with respect to retained message data, but contain encrypted data only.** Backups may include the full set of still-retained message and attachment ciphertext; they must never contain plaintext or private decryption keys. Restore must enforce the original calendar-month expiry and must never make expired content accessible again.
- A ciphertext backup without the corresponding user-held keys does not by itself provide message-history recovery after all authorized devices/keys are lost. Device-to-device key availability, multi-device enrollment, key loss, and recovery behavior remain unresolved and must not be solved by introducing server-side key escrow.
- **Confirmed: on leaving a group, that group's message history must be deleted from every registered end device belonging to the departing account.** The departure is not considered complete until all registered devices have confirmed deletion. Handling devices that are offline, lost, or permanently unavailable, including any timeout or administrative exception, remains unresolved.
- The exact shared-channel model (persistent discussion, threads, announcements, or a combination), moderation powers, notification rules, and export policy remain open. The one-calendar-month message/attachment expiry is confirmed above.
- System administrators may administer membership and channel lifecycle but must not gain a mechanism to decrypt message content. Administrative authority over invitations must not imply access to private conversations.

### 2.3 Identity and privacy

- No legal name, identity document, or civil-identity verification.
- OpenPGP UID/keyserver data is not proof of civil identity.
- No intentional collection, retention, export, or analysis of traffic content or VPN connection metadata (such as destinations, peers contacted, session times, byte counts, or DNS queries).
- WireGuard and the operating system may expose transient runtime state required for operation. The implementation must not turn this into persistent monitoring or telemetry.
- Retain only the minimum administrative lifecycle audit events needed to explain account, group, key, invitation, and permission changes. Exact fields and retention periods remain open.

### 2.4 System email and OpenPGP

- Every system email must be digitally signed and individually encrypted for each recipient.
- No plaintext fallback, including for verification, approvals, invitations, group notices, or security alerts.
- Users' private OpenPGP keys remain with their owners.
- A public-key directory lookup is discovery only, never automatic trust or proof of ownership.
- Messages to multiple recipients are encrypted separately; recipient lists and other members' addresses/keys must not be exposed.
- A recipient without a currently valid verified key cannot receive ordinary system email. Bootstrap and recovery must therefore be solved before implementation.

### 2.5 Administration

- Admin web interface is not exposed on a public web port.
- Remote administration is performed through an authenticated SSH tunnel.
- The web service binds only to loopback on the server; the administrator opens a local forwarded port.
- Administrative actions are role-checked and lifecycle-audited.
- Existing public SSH access must remain available during VPN migration and recovery planning.

### 2.6 Internet egress and Tor

- **Confirmed: the portal's internal WireGuard network and public-Internet egress are separate routing functions.** Traffic to internal VPN services remains on the internal WireGuard network and must not be sent through a commercial VPN exit or Tor.
- **Confirmed: a shared commercial VPN-provider exit is the default public-Internet egress model for members.** The provider/account arrangement must explicitly permit the intended shared use; consumer-plan sharing or resale must not be assumed to be authorized.
- **Confirmed: full Tor routing is an optional, explicit opt-in mode, not the default.** A member may select the commercial VPN exit or full Tor mode, subject to the applicable group policy and global technical/security restrictions.
- Group administrators may restrict which egress modes are allowed for their group. System administrators may define global technical/security limits. How to resolve conflicting policies when one account belongs to multiple groups remains open.
- The member's personal Internet-egress choice is separate from group-resource access policy. Group membership must not silently rewrite general Internet routing beyond the explicitly selected and permitted egress mode.
- **Confirmed: fail closed if the selected commercial VPN or Tor egress is unavailable.** There must be no automatic direct-Internet fallback that bypasses the selected privacy route. Internal WireGuard routes must remain reachable according to their own policy.
- DNS, IPv6, UDP and other non-TCP traffic, unsupported applications/protocols, Tor compatibility, and leak-prevention behavior require a detailed routing design and tests before implementation.

### 2.7 Mail service boundary

- Self-hosted mail transport is required; no third-party SMTP credentials in the VPN backend.
- Prefer a separate mail-service trust boundary. The exact host/VM split and internal submission interface remain open.
- SMTP headers and transport metadata are not hidden by OpenPGP. This limitation must be documented honestly.
- Queue, delivery, and diagnostic retention must be minimized and must not expose message content or challenge tokens in logs.

## 3. Provisional network model

The following example ranges were discussed only as a starting point and are **not approved or configured**:

| Segment | Example subnet |
|---|---|
| Administration | `10.77.10.0/24` |
| Infrastructure | `10.77.20.0/24` |
| Family | `10.77.30.0/24` |
| Guests | `10.77.40.0/24` |

Before approval, check overlap with home LANs, existing VPN ranges, Docker networks, cloud networks, and future site-to-site links. Decide IPv6 explicitly; do not leave accidental IPv6 bypass paths.

## 4. Unresolved architecture decisions

These items must be decided before the corresponding implementation is considered ready.

### A. Network topology and addressing

1. What are the actual groups and which services/resources belong to each?
2. **Confirmed:** one user account may be a member of any number of groups; there is no exclusive membership or fixed group-count limit. Each group remains a separate network segment. All devices belonging to one user account inherit that account's group memberships; group membership is not assigned independently per device. The concrete WireGuard representation of these memberships (for example, per-device addresses in multiple group subnets versus another routing model) remains an implementation-design question.
3. Is the initial topology one central WireGuard gateway (hub-and-spoke), or are multiple gateways/sites required?
4. Which destinations may each group reach: gateway only, selected infrastructure hosts/services, other clients, or the internet?
5. **Confirmed egress policy:** public Internet traffic uses the member-selected, policy-permitted commercial VPN exit by default or optional full Tor mode; internal WireGuard destinations remain on the internal VPN. If the selected exit fails, direct Internet fallback is prohibited. Still define split/full-tunnel mechanics, DNS resolver, IPv6, UDP and leak prevention.
6. Which IPv4 ranges are safe after overlap checks? Is IPv6 required at launch?
7. Are client-to-client connections always denied, including within a group, unless explicitly allowed?

### B. Enrollment, invitations, and authorization

1. **Confirmed:** every invitation must be explicitly approved by a group administrator of the target group or a system administrator. The process must be simple enough not to become a bottleneck, but must prevent uncontrolled group growth. Define the allowed invitation initiators, concise approval UX, eligibility checks, limits on pending/open invitations, expiry/reminders, and abuse controls. The inviter does not gain approval authority merely by initiating an invitation.
2. **Confirmed:** any group member may initiate an invitation only into their own group. Members cannot invite into other groups. A group administrator of the target group may approve any invitation for that group, including one they initiated themselves; a system administrator may also approve it. Approval authority derives from the administrator role, not from initiating the invitation. No second, independent approver is required. Self-approval must be explicitly visible in the administrative record and in the notification sent to all existing members of the group after the successful join. Group-member objections and the majority-objection suspension rule described above apply regardless of whether the invitation was approved by a group administrator or system administrator.
3. Who may reject, suspend, remove, and reinstate members? May administrators invite across groups?
4. **Confirmed:** multi-group membership is allowed without a fixed count limit. Who approves each additional membership, and whether group membership is account-wide or individually assigned per device, remain open.
5. What is the exact state machine for request, email/key verification, pending approval, approved, provisioned, suspended, revoked, and deleted?
6. **Confirmed:** all devices belonging to a user account inherit the account's complete group membership; users cannot give different devices different group memberships. Still open: device limits, duplicate rules, device naming rules, and the concrete WireGuard representation of multi-group access.
7. What happens when a request asks for a nonexistent group, a similarly named group, or a group the requester is not allowed to join?

### C. OpenPGP bootstrap and mail

See Issue #1 for the detailed OpenPGP work. Remaining top-level decisions include:
1. How can the system prove both email-delivery-path control and private-key control without sending any plaintext email?
2. Which OpenPGP implementation, packet formats, algorithms, key sizes/curves, and minimum security policy are accepted?
3. Does the mail service send outbound system messages only, or also host personal mailboxes?
4. Does the service use its own signing key, independent of administrator keys?
5. What recovery path applies if a user loses their only private key?
6. What recovery/quorum process applies if the service signing key or sole administrator key is lost or compromised?
7. What are challenge expiry, retry, resend, rate-limit, and cleanup rules?
8. Which message fields are encrypted, including subject? What minimal outer subject/headers are acceptable?
9. How are queued messages re-authorized if a recipient is removed, suspended, or changes key before delivery?

### D. Administration and authentication

1. Which SSH authentication policy is mandatory (keys only, allowed principals, source restrictions, emergency access)?
2. Does the admin UI require a second independent login/MFA in addition to the SSH tunnel?
3. Which roles exist (for example owner, administrator, group administrator, auditor), and which actions belong to each?
4. Is separation of duties required so the person who requests a change cannot approve it?
5. How are admin sessions, CSRF protection, session expiry, and emergency lockout handled?
6. How is access recovered if SSH keys or administrator credentials are lost?

### E. Data, audit, and privacy

1. Which exact lifecycle events and fields are retained, and for how long?
2. What is the deletion policy for rejected/abandoned registration requests, old public keys, revoked peers, and delivery failures?
3. Which operating-system, reverse-proxy, firewall, DNS, SSH, and mail logs must be disabled, minimized, or given short retention?
4. How are transient WireGuard counters/handshake/endpoint data prevented from being persisted or exported?
5. What abuse-prevention signals can be used without creating persistent traffic or user-behaviour tracking?
7. **Confirmed:** group conversations and direct messages require end-to-end encryption; the portal/operator must not be able to read message content. Exact permitted metadata and retention remain open.
6. How are privacy notices written so they accurately distinguish no intentional traffic logging from unavoidable transient runtime/transport metadata?

### F. Deployment, operations, and resilience

1. Which components run on the existing VPN host and which must be isolated on a separate VM (especially mail)?
2. Which database and storage model are used for accounts, groups, devices, challenges, public keys, and audit events?
3. How are secrets and service signing keys stored, backed up, rotated, and restored?
4. **Messaging backup/key boundary:** full backups contain retained message and attachment ciphertext only; private decryption keys remain on end devices. Define multi-device key availability, device-loss recovery, key revocation, and cryptographic expiry so restored backups cannot resurrect expired messages. No server-side key escrow is permitted.
5. **Confirmed group departure rule:** all registered devices must confirm deletion of that group's message history before departure is complete. Define behavior for offline, lost, or permanently unavailable devices.
4. What are backup scope, encryption, retention, restore tests, and recovery-time objectives?
5. How are updates, vulnerability handling, service health checks, and alerting performed without traffic monitoring?
6. What public ports are required for portal, WireGuard, SSH, and mail delivery? Which admin/service ports remain private?
7. What happens if the portal, database, mail service, DNS, or WireGuard gateway is unavailable?

### G. Migration and compatibility

1. What is the staged migration sequence from Headscale/Tailscale to WireGuard?
2. Which existing users/devices are migrated, retired, or re-enrolled, and how is each decision approved?
3. How are current Nextcloud and infrastructure routes/IP dependencies preserved or replaced?
4. What parallel-run period and rollback criteria are required?
5. How do we prove the new path works before changing firewall rules or disabling the old control plane?

## 5. Required design artefacts before implementation

- Threat model and trust-boundary diagram.
- Network topology and group access matrix.
- Address allocation and IPv6 policy.
- Account, invitation, membership, device, and key lifecycle state machines.
- API contract and authorization matrix.
- OpenPGP bootstrap, rotation, revocation, and recovery protocol.
- Data inventory, audit schema, retention/deletion schedule, and log policy.
- Deployment topology, port matrix, backup/recovery plan, and migration/rollback plan.
- Test plan covering negative cases, privilege boundaries, isolation, replay, concurrency, outage, and recovery.

## 6. Implementation guardrails

- Fail closed on missing/ambiguous authorization, invalid keys, failed verification, and unknown policy state.
- Never grant access based solely on a submitted group name, email UID, keyserver result, or possession of an unverified public key.
- Do not store client private WireGuard or OpenPGP keys.
- Do not configure broad peer `AllowedIPs` that allow one peer to claim another peer's address.
- Do not expose admin UI or management APIs publicly.
- Do not make a migration change that can strand public SSH access or the existing Nextcloud path.
- Keep implementation and deployment out of this architecture branch until the design is reviewed; no live server changes are authorized by this document.
