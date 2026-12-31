# Public edge connectivity for Marvlin

**Status:** target architecture; not deployed or host-validated.  
**Decision:** use the existing small Hetzner node as Marvlin's public edge, subject to a read-only inventory and isolation/port-conflict review.  
**Workstream:** `infrastructure/marvlin-k3s-services`

## 1. Goal

Provide stable public Internet reachability for explicitly approved services hosted privately on Marvlin, despite Marvlin using mobile Internet with a changing public IP and potentially carrier-grade NAT.

Marvlin must initiate and maintain an outbound encrypted site-to-site tunnel to the Hetzner edge. No inbound connection to Marvlin's mobile ISP address is required. The Hetzner node is the stable public rendezvous and forwarding point.

The edge is hosted on the user's existing small Hetzner node. Do not provision another VPS by default.

## 2. Existing-service preservation is mandatory

The Hetzner node already hosts services, including the Headscale environment. This design must not disrupt or silently reconfigure any existing service, listener, public endpoint, firewall rule, DNS record, route, certificate, process or data.

Before implementation, perform a read-only inventory of:
- current public IPv4/IPv6 addresses and provider routing;
- listening TCP/UDP ports, process ownership and socket activation;
- existing reverse proxies, TLS termination and virtual hosts;
- Headscale/Headplane/API/client-control endpoints and their current public exposure;
- firewall rules, nftables/iptables chains, Docker networks and container port mappings;
- existing DNS records and certificate automation;
- current resource headroom and failure/recovery procedures.

The new edge must run in a strongly isolated execution/network boundary (prefer a dedicated VM or equivalent isolated environment; a dedicated container alone is not automatically a sufficient security boundary). Use a dedicated service identity, filesystem/data paths, network segment and explicit firewall allowlists.

Do not take over an occupied port or insert a new proxy in front of an existing service. If the required public listener cannot be added without changing an existing service, stop and present alternatives for approval. A provider-assigned additional IP or separately allocated endpoint may be evaluated; do not assume one is available.

## 3. Network topology

1. External clients and mail transfer agents connect to the Hetzner node's approved public endpoints.
2. The edge applies protocol-specific routing and policy.
3. Marvlin initiates WireGuard to the Hetzner edge and reconnects when the mobile ISP changes its address.
4. The tunnel uses stable tunnel-side addresses; routes are narrowly scoped.
5. The edge forwards only approved traffic to dedicated private ingress or mail-gateway endpoints on Marvlin.
6. Kubernetes control-plane, Rancher, observability, databases, Ollama and other private services are never exposed by generic forwarding.

The tunnel is an outbound-initiated connection from Marvlin. Keepalives and endpoint roaming are configured and tested for mobile connectivity. Tunnel health must be observable without collecting VPN user traffic or connection metadata.

## 4. Public web ingress

- Public HTTPS is opt-in per hostname and service.
- TLS termination may occur at the edge, with authenticated/encrypted forwarding to Marvlin; alternatively TLS passthrough may be used where required. Select only after reviewing existing listeners and certificate ownership.
- The edge forwards only explicitly configured hostnames/paths to a dedicated private ingress endpoint.
- Private services (Rancher, Kubernetes API, Grafana, Prometheus, Loki, Keycloak administration, Ollama and databases) remain VPN-only.
- No wildcard route to Kubernetes and no arbitrary ClusterIP forwarding.
- Apply request-size/time limits, rate limits, access logs with sensitive data redacted, and DDoS/provider firewall controls where available.
- Public exposure requires an explicit service owner, threat review, authentication design, DNS/certificate plan and rollback procedure.

The existing Headscale client-control endpoint and other Hetzner public endpoints retain their current behavior. No proxy consolidation or port sharing is assumed.

## 4a. Domain and DNS plan: `dmz.contact`

The project has the domain `dmz.contact` available for this service. Treat it as the candidate mail domain and public service namespace, subject to a read-only DNS-zone review and confirmation of current use before changing records.

Proposed naming (not yet published):
- `mx1.dmz.contact`: public SMTP edge/gateway hostname; public A/AAAA records point to the approved Hetzner edge address(es).
- `dmz.contact`: MX record points to `mx1.dmz.contact` for addresses at `@dmz.contact`.
- `webmail.dmz.contact`: private/VPN-only webmail hostname; do not publish a public route unless separately approved.
- `mail.dmz.contact`: optional private service identity for internal mail routing; not a public MX target unless deliberately selected.
- `edge.dmz.contact`: optional public HTTPS edge name only if useful; do not create a catch-all hostname.

Mail DNS controls:
- SPF authorizes only the actual outbound SMTP edge/relay; publish one consolidated SPF policy for the domain.
- DKIM uses a dedicated selector and key for this mail system; keep the private key in protected secret storage and rotate it deliberately.
- DMARC starts with a monitoring policy (`p=none`) while reports and alignment are validated; tighten enforcement only after legitimate senders are inventoried and verified.
- Reverse DNS/PTR for the Hetzner outbound SMTP IP should resolve to `mx1.dmz.contact`, with matching forward DNS.
- Enable DNSSEC if supported by the authoritative DNS operator and validate the chain.
- Do not publish AAAA records unless IPv6 routing, firewalling, SMTP reachability and PTR are all actually working.
- No DNS record, MX cutover, SPF/DKIM/DMARC publication or PTR change is authorized by this document.

Before DNS changes, inventory the authoritative DNS provider, current zone contents, existing mail providers and all current SPF/DKIM/DMARC records. Preserve unrelated records. Avoid publishing private service IPs, tunnel addresses or Kubernetes endpoints.

## 5. Email transport

The mail platform is intended to receive mail from ordinary external Internet mail servers, not only VPN members. This requires a public SMTP receiving endpoint and appropriate public DNS.

Target flow:
- External MTAs -> public MX hostname -> Hetzner edge SMTP gateway.
- Edge gateway -> encrypted site-to-site tunnel -> private mail service on Marvlin (planned Stalwart).
- If Marvlin/tunnel is unavailable, the edge SMTP gateway durably queues accepted messages and retries delivery.
- Outbound mail from Marvlin -> edge SMTP relay -> external MX destinations, avoiding dependence on mobile ISP port-25 policy.
- IMAP, authenticated SMTP submission, webmail and administration remain VPN-only unless separately approved.

Mail acceptance must be honest: the edge must not return successful SMTP acceptance unless it has durably accepted responsibility for the message. Queue capacity, disk alerts, retry/backoff, expiry, bounce handling, duplicate delivery behavior and recovery must be tested. The queue is sensitive mail data and requires encryption-at-rest strategy, restricted access, backup/recovery and defined retention.

Public mail prerequisites:
- stable public address and provider support for inbound TCP/25;
- DNS MX and A/AAAA records;
- working reverse DNS/PTR for outbound reputation;
- SPF, DKIM and DMARC;
- valid TLS and certificate renewal;
- outbound TCP/25 or a separately approved upstream SMTP relay;
- abuse controls, rate limits, monitoring and incident procedures.

Do not assume Hetzner's current IP, port allocation, PTR control or provider mail policy without checking the actual account/node. Do not publish DNS or change mail routing until the domain and cutover plan are approved.

## 6. Failure behavior

- Marvlin mobile IP changes: WireGuard endpoint roaming/reconnect restores the tunnel; public edge address remains stable.
- Mobile link outage: private services become unavailable remotely; the public edge remains reachable.
- Marvlin or tunnel outage: SMTP gateway queues mail durably; public web requests receive a controlled unavailable response and are not redirected to unrelated services.
- Edge outage: public ingress and mail acceptance may fail. This is a separate failure domain and requires monitoring and documented recovery; a single edge node is not HA.
- Queue/storage exhaustion: stop accepting new mail with an appropriate temporary SMTP failure rather than falsely acknowledging delivery.
- Tunnel peer/key uncertainty: fail closed; do not fall back to exposing Marvlin directly.

## 7. Security boundaries

- Separate edge identity, keys, filesystem, network segment and firewall rules from existing Hetzner services.
- WireGuard peer keys are distinct from user VPN credentials and are stored/rotated independently.
- Permit only the edge-to-Marvlin service flows required for approved web backends and SMTP delivery.
- Do not route the entire Hetzner host network or all Kubernetes networks through the tunnel.
- No general-purpose shell, Kubernetes API or admin UI exposure through the edge.
- Apply default-deny ingress/egress, least privilege, patched pinned components, secret handling, structured security logs and alerting.
- Do not log mail bodies, credentials, authentication tokens, private messages or full HTTP request bodies.
- Preserve the VPN privacy requirement: no inspection or retention of VPN participant traffic/connection metadata for monitoring.
- The edge is not a second identity or authorization authority. Mini-HQ and the relevant service remain responsible for application authorization.

## 8. Implementation gates

**E0 — Read-only Hetzner inventory (blocking):** map existing services, addresses, ports, firewall, routing, DNS, certificates, resource headroom and recovery. No changes.

**E1 — Isolation and port feasibility:** design the dedicated execution/network boundary and prove required listeners can be added without disturbing existing services. If not, stop for an explicit alternative decision.

**E2 — Tunnel proof:** establish a dedicated WireGuard peer from Marvlin to Hetzner; test changing mobile endpoint, CGNAT, reconnect, MTU, DNS, routing, firewall and reboot recovery. Keep Kubernetes private.

**E3 — Private web ingress:** route one non-sensitive test service through the edge; prove public allowlist behavior and that Rancher/Kubernetes API/observability/Ollama remain unreachable from non-VPN networks.

**E4 — Mail gateway:** deploy a durable SMTP gateway/queue at the edge and private mail server in Kubernetes; test external receive, queue during tunnel outage, replay, outbound relay, authentication, SPF/DKIM/DMARC, TLS, PTR and abuse controls.

**E5 — Production acceptance:** independent external-network tests, mobile-network tests, monitoring/alerts, queue/storage recovery, edge recovery, backup/restore and documented rollback.

Every acceptance result is one of `UNKNOWN`, `INCOMPLETE`, `PASS`, `FAIL` or `NOT_APPLICABLE`. No test is considered passing without retained evidence.

## 9. Open decisions

1. Exact Hetzner node, current public addresses and available port/listener capacity.
2. Dedicated VM versus another sufficiently isolated execution boundary.
3. Whether a separate public IP is needed to avoid all existing listener conflicts.
4. Edge reverse-proxy and SMTP gateway implementation.
5. Confirmed use of `dmz.contact`, authoritative DNS operator, current zone contents and PTR control.
6. SMTP queue capacity, encrypted storage, backup and retention.
7. TLS termination location and internal TLS requirements.
8. Tunnel addressing, MTU, keepalive and allowed route set.
9. RPO/RTO and monitoring/alert delivery independent of Marvlin.

## 10. Non-goals and authorization

- This document does not authorize changes to the Hetzner host, existing services, Headscale, firewall, public endpoints, DNS or certificates.
- It does not authorize installation, deployment, port binding, network changes or mail cutover.
- It does not authorize exposing Kubernetes administration or private application services.
- It does not claim that the current Hetzner node has spare ports, resources, a usable static IP, PTR control or permission for mail hosting.
