# Managed Kubernetes platform on Marvlin

**Status:** target architecture; not deployed or host-validated.  
**Workstream:** `infrastructure/marvlin-k3s-services`

## 1. Product requirement

Marvlin should provide a managed private-cloud experience, not merely a K3s installation. Administrators need one control plane for cluster/node lifecycle, identity and access, projects and tenants, workloads and GitOps, resource/storage allocation, structured logs and audit, metrics and alerts, policy enforcement, secrets, backups and recovery.

Self-service is allowed only within approved project entitlements. Project administrators must never receive cluster-wide privileges by default.

## 2. Known host constraints

Planning baseline from the latest recorded inventory (must be rechecked before changes):

- Ubuntu 26.04.1 LTS, x86-64;
- 16 logical CPUs, approximately 30 GiB RAM;
- approximately 182 GiB free on root filesystem at the last check;
- 4-TB disk allocation: 2 TB reserved for Nextcloud; the remaining capacity is intended for Ollama model storage, container storage and backups;
- the disk's current physical connection, partitioning, filesystem and mount state remain unverified and require read-only inventory before implementation;
- Headscale/Tailscale VPN address 100.64.0.5.

The 2-TB Nextcloud allocation is exclusive and must not be double-counted. The remaining disk capacity is shared only by the explicitly planned Ollama model store, container storage and backup allocation; exact budgets and boundaries must be set after read-only inventory. Do not mount, partition, format, initialize, reconfigure or otherwise modify the disk without separate explicit approval.

A single Marvlin node is one failure domain. Rancher on that same node does not make the cluster highly available. If Marvlin fails, its management UI also becomes unavailable. Host-level SSH/VPN recovery, version-controlled configuration and independent backups must remain usable without Rancher, Keycloak or the Kubernetes API.

## 3. Recommended management stack

| Concern | Selected baseline | Responsibility |
|---|---|---|
| Kubernetes | K3s | Kubernetes runtime on Marvlin |
| Management UI/lifecycle | Rancher Manager | Cluster, node, project, namespace, workload and RBAC administration |
| GitOps | Rancher Fleet | Git-backed desired state, deployment bundles, rollout status and drift reconciliation |
| Human IAM | Keycloak with OIDC | SSO, MFA, identity brokering and role/group claims |
| Authorization | Rancher roles + Kubernetes RBAC | Least-privilege global, cluster, project and namespace access |
| Policy-as-code | Kyverno | Enforce image, pod-security, resource and namespace standards |
| Ingress/certificates | Private ingress + cert-manager | VPN-only routes and certificate lifecycle |
| Metrics/alerts | Prometheus Operator + Alertmanager | Node, cluster, pod and application metrics and alerts |
| Dashboards | Grafana | Unified operational and resource dashboards |
| Structured logs | Fluent Bit or Vector -> Loki | JSON parsing, enrichment, search and controlled retention |
| Traces | OpenTelemetry Collector | Standardized tracing for explicitly instrumented services |
| Resource showback | OpenCost | CPU, memory, storage allocation by project/namespace/workload |
| Secrets | OpenBao + External Secrets Operator | Central secret lifecycle and controlled workload delivery |
| Storage | CSI-backed StorageClasses; Longhorn only after review | Persistent volumes, snapshots and storage visibility |
| Backup | Restic | Encrypted independent backups and verified restores |

Rancher + Fleet is the default management/GitOps combination. Do not install Argo CD in parallel by default; introduce another GitOps controller only for a documented requirement.

## 4. Management plane and cluster lifecycle

### Initial stage

1. Re-inventory and validate K3s compatibility with the actual Marvlin OS/kernel.
2. Install K3s with the Kubernetes API reachable only through the VPN/approved administrative path.
3. Install Rancher Manager using a supported, pinned release and documented installation method.
4. Manage the local cluster through Rancher; configure projects, namespaces, roles and workload views.
5. Configure Fleet to reconcile platform and application configuration from reviewed Git paths.
6. Keep a documented host-level recovery path that does not depend on the Rancher UI.

This is a managed single-node cluster, not HA.

### Expansion stage

When additional reliable hosts/nodes are approved, decide whether to introduce a dedicated management cluster and separate workload clusters. Use Rancher to register downstream clusters. Separate system, general workload and untrusted CI runner capacity where practical. Define node labels, taints/tolerations, maintenance windows, upgrade channels and rollback evidence.

Do not turn arbitrary participant devices into control-plane or storage nodes. Distributed compute requires a separate enrollment, trust, workload-isolation and resource-consent design.

## 5. IAM, SSO and authorization

### Authority boundary

Mini-HQ remains the intended authority for user accounts, group/project membership, invitations, approvals and resource entitlements. Keycloak is the proposed standards-based identity broker for platform SSO/MFA, not a competing membership database.

Target flow:

1. Mini-HQ provisions or authorizes an identity and its approved group/project memberships.
2. Keycloak authenticates the user and issues OIDC tokens with stable subject and approved role/group claims.
3. Rancher trusts the OIDC issuer and maps claims to global/project/cluster roles.
4. Kubernetes RBAC enforces namespace-level permissions.
5. Membership removal/revocation propagates to Keycloak and Rancher within a defined, tested SLA.
6. If identity, approval, membership or role mapping is UNKNOWN, access is denied.

The Mini-HQ ↔ Keycloak protocol and claim schema must be specified and tested before production. Do not assume Mini-HQ already exposes a compatible OIDC or SCIM interface.

### Minimum role catalogue

- **Platform owner:** platform governance and controlled break-glass administration.
- **Platform operator:** cluster lifecycle and system services; no default access to tenant data.
- **Security auditor:** read-only security posture and administrative audit evidence.
- **Project owner:** manages approved members and resources inside that project.
- **Project operator:** operates workloads in assigned namespaces.
- **Developer:** deploys through approved GitOps/CI paths; no cluster-admin.
- **Observer:** read-only project-scoped status and dashboards.
- **Service identity:** workload-specific, minimal API permissions and rotated/short-lived credentials.

Separate human identities from workload service accounts. Require MFA for privileged users. Do not share administrator accounts or long-lived kubeconfig files. Maintain a tightly controlled break-glass identity with alerting and documented recovery.

Use Rancher projects/namespaces for administrative grouping, but enforce actual tenant isolation with RBAC, NetworkPolicy, Pod Security Admission, quotas, storage access controls and secret boundaries. A namespace alone is not a complete boundary against hostile workloads.

## 6. Structured logging, audit and observability

### Pipeline

Applications and platform components emit structured JSON. A node-level Fluent Bit or Vector agent parses and enriches events with cluster, node, namespace, pod, container, workload, service, severity, timestamp and trace/correlation ID, then forwards them to Loki. Grafana provides search, dashboards and alert links.

Prometheus handles metrics and Alertmanager handles alerts. OpenTelemetry Collector handles supported traces/telemetry. Keep metrics, logs, traces and audit records logically distinct so access and retention can be controlled independently.

### Standard event fields

Where applicable: UTC RFC 3339 timestamp, severity, service/component, cluster, namespace, workload, instance, event name, outcome, trace/correlation ID, actor subject/service identity for administrative events, and deployment revision.

Never log passwords, tokens, private keys, session cookies, full request bodies, private messages, document contents or secret payloads. Redact at source and collection boundaries. Do not use email addresses or other direct identifiers as metric labels.

### Audit events and privacy

Capture necessary administrative lifecycle events: authentication/authorization changes, role grants/revocations, cluster/policy changes, deployment approvals, secret-access metadata, quota changes, backup/restore operations and break-glass use.

Configure Kubernetes API audit policy to record security-relevant metadata while excluding Secret request/response bodies and other sensitive payloads. Restrict audit access and protect integrity.

The VPN privacy rule remains in force: do not collect or retain VPN traffic or connection metadata for monitoring. Do not capture private message or attachment content. Define retention periods, access roles, deletion behavior and storage budgets independently for logs, audit, metrics and traces before enabling central collection. This document does not assume a retention period.

## 7. Resource management and project allocation

### Admission and scheduling controls

Apply policy to every tenant namespace:

- ResourceQuota for aggregate CPU/memory requests and limits, object counts and PVCs;
- LimitRange for default and maximum per-container CPU/memory and storage;
- mandatory CPU and memory requests for schedulable workloads;
- storage classes and per-project PVC quotas;
- bounded priority classes;
- restricted pod security: non-root, dropped capabilities, no privilege escalation;
- approved image registries and image provenance;
- no privileged pods, hostPath mounts, host networking, host PID namespaces, arbitrary node selectors or cluster-wide RBAC for tenants.

Exceptions require a reviewed platform policy change.

### Capacity and autoscaling

Prometheus dashboards must show allocatable versus requested and observed CPU/memory, pod density, disk/inode use, PVC capacity, node pressure and saturation.

OpenCost reports allocation by cluster, namespace, project, workload and label. It provides showback estimates; it does not enforce budgets or charge users. Mini-HQ owns approvals and entitlements; Kubernetes quotas and admission policy enforce them.

HPA may scale replicas on validated metrics. VPA should start in recommendation-only mode; automatic changes require testing. A fixed single Marvlin node has no cluster autoscaling capacity. Do not promise resources that do not exist.

Do not set production quotas from nominal hardware totals. First measure allocatable resources after K3s and management services are installed. Reserve headroom for OS, K3s, Rancher, IAM, observability, backups and emergency operations. The 2-TB Nextcloud allocation must not be double-counted; the remaining disk capacity must be budgeted separately among Ollama models, container storage and backups.

GPU allocation is a later capability, only after hardware inventory and driver/runtime validation. No GPU capacity is assumed here.

## 8. Network and workload security

- Kubernetes API, Rancher UI, Grafana, Loki, Prometheus, Keycloak administration and all control-plane endpoints are VPN-only.
- The existing small Hetzner node is the selected public-edge host for Marvlin, subject to read-only inventory, isolation design and port-conflict review. Marvlin initiates a persistent WireGuard tunnel outbound, so changing mobile-ISP addresses and CGNAT do not require inbound reachability to Marvlin.
- The edge may forward only explicitly approved public HTTPS services and public SMTP transport to dedicated private endpoints. External email reception uses a durable SMTP queue at the edge; IMAP, authenticated submission, webmail and administration remain VPN-only by default.
- Existing Hetzner services, Headscale, public client-control endpoints, listeners, firewall rules, DNS, certificates and data must remain unchanged. No proxy takeover, port sharing or firewall modification is assumed. If a new listener cannot be added without disturbing an existing service, stop and request an explicit alternative decision.
- Public ingress is disabled by default; every exception requires explicit approval and threat review. See [public edge connectivity](public-edge-connectivity.md) for topology, failure behavior and acceptance gates.
- Enforce default-deny ingress/egress between tenant namespaces; allow only documented service dependencies.
- Use TLS for ingress and sensitive service-to-service traffic.
- Apply Pod Security Admission and Kyverno policies; pin images and use a controlled registry where practical.
- Treat CI runners as untrusted code execution: isolate them, restrict egress, avoid privileged mode and host/container-runtime sockets, and use ephemeral workers where practical.
- Encrypt Kubernetes secrets at rest and use an independently recoverable secrets root.
- Host access, K3s recovery and backup restoration must work if Rancher, Keycloak or the cluster is unavailable.

## 9. Storage and backup management

A managed experience includes volume provisioning, usage visibility, expansion policy, snapshots where supported, backup status and restore workflows.

The 4-TB disk has an explicit allocation plan: 2 TB for Nextcloud, with the remaining capacity intended for Ollama model storage, container storage and backups. Its actual device, filesystem, mount and health state must first be verified read-only. Do not configure Longhorn or any StorageClass against it until its topology and the required boundaries are approved.

On the existing NVMe, confirm filesystem, mount layout, free space and data paths before assigning StorageClasses. A single-node local volume is not replicated storage. Longhorn on one node does not provide host-level HA and adds resource overhead; evaluate it only after disk topology and the multi-node roadmap are known.

Restic remains the independent backup layer. Back up application-consistent database exports and associated files, Kubernetes configuration and recovery-critical metadata. Store encrypted backups outside Marvlin's failure domain. Include Rancher/Fleet configuration and Keycloak recovery data. Run scheduled isolated restore tests and expose backup/restore status in an operations dashboard.

## 10. Namespace and ownership layout

- `cattle-system`: Rancher Manager
- `fleet-system`, `fleet-local`: Fleet controllers and local GitOps state
- `kube-system`: K3s-managed components
- `platform-iam`: Keycloak and identity integration
- `platform-policy`: Kyverno and policy reports
- `platform-ingress`: ingress and cert-manager
- `platform-observability`: Prometheus, Grafana, Alertmanager, Loki and telemetry collectors
- `platform-cost`: OpenCost
- `platform-secrets`: OpenBao / External Secrets Operator
- `platform-backup`: Restic jobs and backup status
- separate tenant Rancher projects/namespaces for GitLab, Nextcloud, Collabora, OpenProject, Kimai, Haben evaluation and future workloads
- `gitlab-runners`: isolated runner control and execution workloads

Do not deploy all services into one namespace. System components and tenant workloads have separate ownership and RBAC.

## 11. Rollout milestones

- **P0 — Read-only inventory:** recheck OS/kernel, CPU/RAM, disks/filesystems, free space, mounts, VPN/network, existing services, firewall and backup destinations. Confirm the 2-TB Nextcloud allocation and inspect the 4-TB disk read-only, including device identity, partition table, filesystem, mount state, health and existing data. Do not modify it.
- **P1 — Kubernetes foundation:** validate supported K3s version, VPN-only API, CNI/network policy enforcement, ingress, DNS, storage classes, certificates, RBAC, host recovery and reboot behavior.
- **P2 — Management experience:** install Rancher, configure cluster/project views, global/project roles, namespace templates and Fleet. Prove recovery without Rancher UI.
- **P3 — IAM and policy:** integrate Keycloak using the agreed Mini-HQ identity contract; configure MFA, role mapping, revocation, break-glass and Kyverno baseline policies.
- **P4 — Observability and resource governance:** deploy Prometheus, Grafana, Alertmanager, Loki, log collector, OpenTelemetry and OpenCost. Establish redaction, audit, retention, access controls, quotas, limits and project dashboards.
- **P5 — Storage and backup:** approve StorageClasses and capacity budgets; configure Restic to an independent destination; test app-consistent backup, integrity check and isolated restore.
- **P6 — Tenant services:** deploy GitLab, Nextcloud, Collabora, OpenProject, Kimai and Haben evaluation as separately governed workloads after resource budgets and recovery tests pass.
- **P7 — Mini-HQ self-service:** provide approved project creation, namespace/resource requests, service catalogue, access approvals, deployment status, usage reports and revocation. Require explicit approval for quota increases, privileged exceptions, public exposure and storage expansion.

## 12. Acceptance criteria

The platform is not accepted until evidence demonstrates:

1. Rancher manages the cluster and tenant projects.
2. Fleet reconciles a reviewed Git change and reports drift/failure.
3. OIDC and MFA work; role claims map to expected Rancher/Kubernetes permissions.
4. Revoked users lose access within the documented SLA.
5. Project administrators cannot access another project's namespaces, secrets, volumes or logs.
6. Default-deny network policies block cross-tenant traffic.
7. Kyverno rejects privileged pods, unapproved images and missing resource requests.
8. Quotas and limits prevent allocation beyond project entitlements.
9. OpenCost allocation is consistent with measured resource use.
10. Structured logs are searchable by service/namespace/workload and contain no secrets/private payloads.
11. Kubernetes audit records required administrative actions without Secret bodies.
12. Alerts detect node pressure, unavailable workloads, failed backups and storage thresholds.
13. Restic restores a representative application and data to an isolated target.
14. Host-level recovery remains possible without Rancher or Keycloak.
15. Node reboot and documented cluster recovery succeed.
16. VPN-only boundaries are verified from VPN and non-VPN networks.

Every test status is `UNKNOWN`, `INCOMPLETE`, `PASS`, `FAIL` or `NOT_APPLICABLE`. Untested controls are never reported as passing.

## 13. Open decisions

1. Mini-HQ ↔ Keycloak protocol, claim schema and revocation SLA.
2. Fluent Bit versus Vector after testing parsing, redaction and resource overhead.
3. Independent retention periods for logs, audit, metrics and traces.
4. Per-project CPU, memory, storage and optional GPU entitlements and approval thresholds.
5. StorageClass backend and disk allocation after read-only inventory.
6. Whether/when to introduce a separate management cluster.
7. Whether OpenCost remains internal showback or feeds a later billing workflow.
8. RPO/RTO and independent backup/secrets-key recovery ownership.
9. Public edge isolation, available listener/IP capacity, WireGuard route set and public ingress/mail exceptions; VPN-only remains the default for application and administrative access.

## 14. Non-goals

- No host changes or software installation are performed by this document.
- No changes to existing Hetzner services or Headscale public client-control behavior.
- No disk initialization, partitioning, formatting, mounting or other modification without explicit approval; the planned 2-TB Nextcloud / remaining Ollama-model-container-backup allocation does not itself authorize disk operations.
- No claim of HA from a single-node cluster.
- No packet inspection or VPN connection-metadata collection.
- No unrestricted self-service cluster-admin access.
- No automatic user billing based solely on OpenCost estimates.
- No production accounting approval for Haben.
