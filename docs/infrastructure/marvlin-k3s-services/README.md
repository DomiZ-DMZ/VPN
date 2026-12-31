# Marvlin K3s: self-hosted collaboration, development and business services

- Status: proposed architecture; not yet deployed or validated
- Host: **Marvlin** (spelling confirmed by project owner)
- Platform: K3s, single-node initial deployment; future expansion is a separate design decision
- Workstream: `infrastructure/marvlin-k3s-services`
- Scope: self-hosted services for VPN participants and approved projects
- Decision rule: do not infer host capacity, disk layout, public exposure, DNS names, or production readiness before inventory and acceptance tests

## 1. Goals

Provide a maintainable service platform on Marvlin for:

1. private file collaboration and document editing;
2. Git hosting and CI/CD;
3. encrypted, independently recoverable backups;
4. project planning and knowledge management;
5. self-hosted time tracking;
6. a self-hosted accounting/ERP candidate with German requirements assessed before production use.

Services are reachable only through the VPN by default. Administrative interfaces are private. Remote administration uses an authenticated SSH tunnel. Do not expose service control planes or databases directly to the public internet.

Mini-HQ remains the intended authority for user identity, group/project membership, roles, approvals and resource allocation. Do not assume every third-party service can safely delegate all authorization to Mini-HQ: each integration requires a documented protocol, threat review and acceptance test.

## 2. Target service catalogue

| Capability | Selected service | Deployment approach | Notes |
|---|---|---|---|
| Kubernetes | K3s | Host installation / system service | Initial single node; assess HA only when additional reliable nodes exist |
| Git, issues, merge requests, CI/CD | GitLab Self-Managed | Official Helm chart or supported installation path, selected after sizing | Resource intensive; runners should be isolated from the control plane and use restricted execution |
| File collaboration | Nextcloud | Helm/Kubernetes deployment | PostgreSQL, Redis, durable file storage; Collabora integration |
| Office editing | Collabora Online | Separate deployment | Restrict WOPI access to authorized Nextcloud origin |
| Backup | Restic | Scheduled Kubernetes Jobs or host-managed jobs | Backup application-consistent exports and persistent data to an independent destination |
| Project management | OpenProject | Supported container/Kubernetes deployment | Link work packages to GitLab work; avoid duplicating Mini-HQ membership authority |
| Time tracking | Kimai | Self-hosted application deployment | Preferred self-hosted Clockodo alternative; customer/project/activity tracking and API |
| Accounting / ERP candidate | Haben | Isolated evaluation deployment first | Beta/maturity and German accounting compliance must be independently accepted before production |
| Monitoring | Prometheus + Grafana | Kubernetes monitoring stack | Metrics only; do not collect VPN traffic or connection metadata |
| Logs | Loki (optional) | Separate namespace | Minimize and define retention; exclude secrets and sensitive message/file content |
| Secrets | OpenBao or Kubernetes-integrated secret management | Separate protected deployment / external secret root | Bootstrap and recovery must not depend solely on the cluster being recovered |

### Explicit Clockodo decision

Clockodo is a hosted SaaS product, not a self-hosted service. It is therefore **not** part of the self-hosted deployment baseline. Kimai is the preferred self-hosted time-tracking service. If Clockodo is later selected for its mobile workflow, document it as an external SaaS dependency and integrate only through its supported API, with explicit data-processing and credential controls.

### Accounting decision gate

Haben is an evaluation candidate, not an approved production accounting system. Before production use, verify current release maturity, supported upgrade/migration path, audit trail, immutable history requirements, German chart of accounts and VAT handling, GoBD suitability, DATEV export, ELSTER workflows, XRechnung/ZUGFeRD creation and receipt, bank reconciliation, retention, and accountant acceptance. Do not claim legal or GoBD compliance based solely on a feature list.

Keep existing Lexware Office records intact during evaluation. No destructive migration, account cancellation or production cutover is authorized by this architecture document.

## 3. Kubernetes layout

Proposed namespaces:

- `kube-system`: K3s-managed components only
- `platform-ingress`: private ingress and certificate automation
- `platform-observability`: monitoring and dashboards
- `platform-secrets`: secrets integration, if deployed
- `gitlab`: GitLab application components
- `gitlab-runners`: isolated runner controllers and jobs
- `nextcloud`: Nextcloud application
- `collabora`: office editing
- `openproject`: project management
- `kimai`: time tracking
- `haben-evaluation`: isolated accounting evaluation
- `backup-system`: backup controllers and jobs

Use namespace-scoped service accounts and least-privilege RBAC. Set resource requests and limits only after Marvlin inventory and representative load tests. Apply network policies with default-deny ingress/egress where the selected CNI and K3s configuration support and enforce them. Explicitly allow only required application-to-database, application-to-cache, backup and ingress flows.

Do not put every service in one namespace or give application pods cluster-admin privileges. Pin image versions; define an update and rollback procedure. Store deployment configuration in version control, but never commit credentials, private keys, tokens or unencrypted secret manifests.

## 4. Storage and data boundaries

The initial cluster is not assumed to provide distributed or highly available storage. Persistent storage design is a blocking prerequisite for production deployment.

Inventory and classify:

- GitLab repositories, uploads, artifacts, registry data and PostgreSQL data;
- Nextcloud user files, app configuration, database and Redis state;
- Collabora configuration and transient state;
- OpenProject attachments, database and configuration;
- Kimai database, configuration and exports;
- Haben evaluation database, attachments and audit/export data;
- Kubernetes manifests, Helm values and cluster configuration.

Use separate persistent volumes or clearly separated datasets per service and data class. Prefer storage with documented filesystem semantics, reliable fsync behavior, monitoring and recovery. Do not treat a local-path volume on the same disk as a backup. Do not assume PVC snapshots are application-consistent.

No data directory, disk, filesystem or existing backup destination may be reformatted, cleared, overwritten or repurposed without a separately approved change and verified inventory.

## 5. Backup and recovery policy

Restic is mandatory, but a Restic repository alone does not make an application backup consistent.

For each service:

1. create a documented application-consistent export or quiesced backup procedure;
2. include the database and associated file/object data from a consistent recovery point;
3. back up configuration and deployment definitions, excluding secrets or encrypting them under a separately controlled process;
4. run Restic with repository encryption and credentials supplied from a protected secret source;
5. send backups to a destination independent of Marvlin's host, disks and cluster;
6. record snapshot ID, source, timestamp, repository, command result and checksums/manifest in operational evidence;
7. verify repository integrity on a schedule;
8. perform restore tests into an isolated namespace or recovery host before declaring a service recoverable.

Define retention only after capacity, legal retention and recovery objectives are agreed. Never prune the only known-good copy. Restic repository passwords and recovery keys must have an independently secured recovery process. A lost key means backups may be unrecoverable.

Minimum acceptance evidence: successful backup, successful integrity check, isolated restore, application-level validation, and documented measured recovery time. Kubernetes PV snapshots may supplement but must not replace Restic backups.

## 6. Network and security model

- VPN-only access is the default for all user-facing services.
- No direct public exposure of Kubernetes API, databases, Redis, GitLab admin endpoints, backup endpoints or monitoring.
- Administrative access uses SSH through an authenticated tunnel.
- TLS is required between clients and ingress; define internal TLS requirements for sensitive service-to-service traffic.
- Use separate DNS names and ingress routes per service, resolved only for authorized VPN clients.
- Apply default-deny network policy and explicit service allowlists.
- GitLab runners execute untrusted project code: isolate runners, use ephemeral workers where practical, prohibit privileged mode by default, restrict network egress, and never mount host/container-runtime control sockets into general jobs.
- Keep secrets out of Git, logs, command-line arguments and container images.
- Enable MFA where supported; document break-glass access and audit it.
- Do not collect or retain VPN traffic or connection metadata for monitoring. Keep only necessary administrative lifecycle audit events.
- This service platform must not weaken the VPN project's group isolation or private communication guarantees.

## 7. Integration boundaries

- **Mini-HQ ↔ services:** Mini-HQ is the control-plane authority. Provisioning/deprovisioning and role mapping must be explicit, auditable and fail closed. Unknown identity or authorization state means deny.
- **OpenProject ↔ GitLab:** link work packages and GitLab issues/merge requests; avoid uncontrolled bidirectional synchronization loops.
- **Nextcloud ↔ Collabora:** configure WOPI allowlists and trusted origins; do not expose Collabora's admin interface.
- **Kimai ↔ Haben:** build a small adapter only after both APIs and data models are verified. Import approved time entries into invoice drafts; require human review before issuing invoices or posting accounting entries. Use idempotency keys and retain source-entry references to prevent duplicate billing.
- **Restic ↔ all services:** backup jobs use read-only application exports where possible and narrowly scoped access to backup sources.

## 8. Deployment sequence and gates

### M0 — Marvlin inventory (blocking)

Collect hostname confirmation, OS/version, CPU, RAM, disks and mount points, filesystem/SMART health, network interfaces and routes, VPN connectivity, DNS, available ports, current workloads, existing data and backup destinations. Read-only inspection first. No installation or disk changes.

### M1 — K3s foundation

Approve Kubernetes version/channel, installation method, CNI/network policy enforcement, ingress, DNS, certificate strategy, storage class, resource budget, firewall rules, cluster backup and recovery. Validate node readiness, RBAC, default-deny network policy and private-only reachability.

### M2 — Restic first

Configure independent repository and key recovery. Test a representative data backup, integrity check and isolated restore. Do not proceed to production stateful services until this gate passes.

### M3 — Shared platform dependencies

Deploy monitoring, secrets handling, ingress, PostgreSQL/Redis as required by application support matrices, persistent volumes and backup jobs. Verify database restore independently.

### M4 — Nextcloud and Collabora

Deploy Nextcloud, configure storage and database, then Collabora with WOPI restrictions. Acceptance: VPN-only access, user/project permission tests, document editing, upload/download, backup and full restore.

### M5 — GitLab and runners

Deploy GitLab after resource sizing. Add isolated runners only after executor threat model and egress restrictions are tested. Acceptance: repository push/pull, merge request, pipeline, artifact/registry handling, backup and restore.

### M6 — OpenProject and Kimai

Deploy and test role mapping, project/customer separation, API access, reporting and backups. Verify GitLab linking and time-entry export.

### M7 — Haben evaluation

Deploy in isolated evaluation namespace with synthetic data. Test German accounting requirements and migration/export scenarios with a qualified accountant. No production bookkeeping or Lexware cutover until explicit acceptance.

### M8 — Mini-HQ integration and service catalogue

Implement approved provisioning, access requests, service discovery, resource accounting and revocation. Test fail-closed behavior, audit evidence and offboarding.

## 9. Acceptance criteria

A service is not production-ready until all applicable checks pass:

- deployment is reproducible from version-controlled configuration;
- image versions are pinned and update/rollback instructions exist;
- VPN-only reachability and public exposure checks pass;
- authentication, MFA and authorization boundaries are tested;
- cross-project and cross-group access attempts are denied;
- secrets are not present in repository, image, logs or evidence;
- resource requests/limits and capacity headroom are measured;
- persistent data inventory is complete;
- Restic backup, integrity check and isolated restore pass;
- application-level recovery validation passes;
- monitoring alerts and operational runbook exist;
- upgrade and rollback have been tested;
- security review and owner acceptance are recorded.

Status values must be explicit: `UNKNOWN`, `INCOMPLETE`, `PASS`, `FAIL`, or `NOT_APPLICABLE`. Never represent an untested property as passing.

## 10. Open decisions / issues to resolve

1. Confirm Marvlin hardware, operating system, disk layout and current workload.
2. Select persistent storage backend and independent backup destination.
3. Select private ingress, DNS and certificate approach.
4. Set service resource budgets after inventory and load testing.
5. Decide GitLab edition and runner executor/isolation model.
6. Verify current supported deployment methods and maintenance status for each chart/image.
7. Verify Haben maturity and German accounting suitability.
8. Define backup retention, RPO/RTO and key escrow/recovery policy.
9. Define Mini-HQ service provisioning and authorization integration contract.
10. Decide whether this is one K3s node initially or a multi-node cluster; do not assume participant machines are reliable control-plane or storage members.

## 11. Non-goals

- No production deployment is performed by this document.
- No assumption that Marvlin is the previously mentioned Marvin host.
- No automatic migration from Lexware Office.
- No Clockodo self-hosting: Clockodo is SaaS; Kimai is the self-hosted baseline.
- No public exposure of services by default.
- No claim of high availability from a single-node K3s installation.
- No replacement of Mini-HQ's identity, group authorization or approval authority.
