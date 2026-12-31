# Ollama model inference on Marvlin Kubernetes

**Status:** proposed deployment design; not deployed or host-validated.  
**Workstream:** `infrastructure/marvlin-k3s-services`

## 1. Decision and scope

Ollama is a first-class, self-hosted inference service in the Marvlin K3s platform. It is not a separately managed host daemon in the target state. The Kubernetes deployment exposes an internal ClusterIP service to approved workloads and VPN-authorized clients through a deliberately controlled gateway.

Ollama provides model serving and model lifecycle operations. It does not become the identity, tenant, billing, approval or policy authority. Mini-HQ remains the authority for users, project membership, model entitlements, resource approvals and usage attribution.

Initial deployment is CPU-capable and conservative. GPU acceleration is optional and must not be assumed until the actual GPU, driver, device-plugin/runtime compatibility, supported Kubernetes integration and resource contention have been inventoried and tested on Marvlin.

## 2. Placement and network boundary

- Namespace: `ai-inference`.
- Workload: pinned Ollama container image, non-root where supported, explicit security context, resource requests/limits and persistent model volume.
- Service: internal `ClusterIP`, stable in-cluster DNS name (for example `ollama.ai-inference.svc.cluster.local`).
- Ingress: no direct public exposure. Do not expose Ollama's native API directly to the internet or to the general VPN network.
- Access path: approved Mini-HQ AI gateway/provider adapter authenticates callers, checks project/model entitlement and forwards only permitted inference requests to Ollama.
- NetworkPolicy: default deny; allow ingress only from the gateway and approved operator/maintenance paths; allow only documented egress needed for model acquisition and platform dependencies.
- Administration: model pull/delete and runtime administration are separate from inference permissions. Do not give tenant workloads access to the Ollama admin API.

The native Ollama API does not provide the complete multi-tenant authorization and quota boundary required here. Network reachability alone is not authorization. Do not treat a shared API key in client applications as an adequate substitute for a gateway.

## 3. Mini-HQ integration contract

Mini-HQ is the control plane; Ollama is an execution backend.

The integration must provide:
- provider registration and health/capability discovery;
- explicit model catalogue entries, including exact Ollama model tag/digest where available, quantization/context configuration and declared resource profile;
- project-scoped allowlists and approval state for models;
- authenticated request routing through the gateway;
- attribution to the Mini-HQ actor, project, task and provider request ID without logging prompts or completions by default;
- request concurrency, token/context and timeout limits;
- cancellation and bounded streaming behavior;
- per-project usage accounting and fair-share controls;
- auditable model pull/delete and configuration changes;
- provider health, readiness and capacity state;
- fail-closed behavior when identity, project entitlement, model approval or resource allocation is UNKNOWN.

Do not assume Ollama itself enforces tenant isolation. The gateway must enforce authorization before dispatch, and Kubernetes NetworkPolicy/RBAC must prevent bypassing it.

### Data handling and privacy

Prompts, completions, embeddings and uploaded source content may contain confidential data. Do not send them to Loki, Kubernetes events, metrics labels, traces, audit logs or general operational telemetry. Operational logs should contain metadata only (request ID, project pseudonymous identifier, model identifier, duration, token counts where reliably available, outcome and resource metrics). Any content retention, evaluation dataset or prompt logging requires a separate explicit product/privacy decision and controls.

## 4. Model storage and lifecycle

- Use a dedicated PVC/StorageClass for model blobs, backed by the portion of the 4-TB disk allocated to the non-Nextcloud workloads. The first 2 TB are reserved exclusively for Nextcloud; Ollama must never consume that allocation.
- The remaining disk capacity is also intended to accommodate container storage and backups. Define separate filesystem/volume boundaries and explicit capacity budgets for each after read-only disk inventory; do not let model growth silently consume container or backup headroom.
- Set the initial model PVC quota and filesystem capacity alerts only after the disk's device/filesystem/mount state and platform overhead have been measured. The allocation plan does not authorize mounting, partitioning, formatting or initializing the disk.
- Model pulls are controlled administrative operations, not automatic startup side effects on every pod restart.
- Pin exact model tags/digests and retain a model inventory with source, license, checksum/digest, quantization, size, context settings, approval status and acquisition timestamp.
- Verify model license and usage restrictions before making a model available to projects.
- Do not silently replace a model tag with a newer version; upgrades are reviewed Git changes with rollback evidence.
- Schedule model downloads to avoid competing with user workloads; support resumable acquisition where the chosen storage/runtime path permits.
- Keep model cache persistent across pod recreation. Back up model metadata/configuration and only back up large model blobs when the recovery objective justifies it; document whether blobs can be re-acquired and preserve their exact identity.
- Do not put model blobs in Git or container images.

## 5. Resource governance and scheduling

Ollama can consume substantial RAM, CPU, disk bandwidth and potentially GPU memory. Treat inference as a governed shared resource.

- Begin with CPU-only limits and a small, explicitly approved model catalogue until capacity is measured.
- Require CPU/memory requests and limits; define pod priority and concurrency caps.
- Use project-level gateway quotas and rate limits. Kubernetes ResourceQuota controls aggregate pod resource requests/limits, but does not by itself provide per-project token accounting.
- Export infrastructure metrics (CPU, RSS, memory pressure, disk/PVC use, restarts, queue depth/concurrency where instrumented, latency and error rates) without prompt content.
- Define admission rules for maximum context length, concurrent requests, request size and execution timeout.
- Avoid overcommitting RAM based on nominal model parameter counts; validate actual resident memory under representative load.
- Use HPA only if a meaningful, validated metric and spare capacity exist. Replicas may duplicate model memory and worsen contention; do not autoscale Ollama blindly.
- Use a single controlled instance initially unless measured throughput and storage semantics justify replicas. Multiple replicas require an explicit model cache strategy and capacity budget.
- GPU scheduling, device allocation and isolation are a separate acceptance gate. Never advertise GPU capability until a real inference benchmark proves it.

## 6. Observability and operations

Integrate with the platform Prometheus/Grafana and Loki stack:
- readiness/liveness and restart state;
- CPU, memory, GPU (if enabled), PVC usage and disk I/O;
- request count, duration, outcome, concurrency and model identifier;
- model inventory and pull lifecycle events;
- gateway authorization denials and quota outcomes;
- deployment revision and image/model provenance.

Do not record prompt/completion bodies, secrets, private messages or source documents. Use pseudonymous project identifiers in operational telemetry and avoid high-cardinality labels such as request IDs on metrics. Keep audit events for administrative model lifecycle actions and entitlement changes, not inference content.

Define alert thresholds after baseline load tests. At minimum alert on unavailable service, repeated OOM/restarts, PVC pressure, failed model acquisition, sustained queue saturation and gateway/backend error spikes.

## 7. Security and supply chain

- Pin the Ollama image by immutable digest after verification; scan and update through reviewed Fleet changes.
- Run with least privilege; no privileged mode, hostPath or host networking.
- Do not mount the Docker/container runtime socket or host GPU device paths manually without an approved device integration.
- Restrict egress; model downloads should use controlled sources and recorded provenance.
- Protect PVC access and Kubernetes secrets; no credentials in manifests or logs.
- Apply Kyverno policies and Pod Security Admission consistently.
- Separate model administration from project inference roles.
- Keep Ollama API access private to the gateway and maintenance identity.

## 8. Deployment sequence and acceptance

**AI-0 — inventory:** confirm Marvlin CPU/RAM/disk headroom, current K3s allocatable resources, storage classes, network policy enforcement and GPU/driver facts (read-only). No installation or hardware changes.

**AI-1 — design contract:** specify Mini-HQ provider adapter, gateway authentication, project/model entitlements, usage attribution, quota semantics, cancellation, privacy and failure behavior.

**AI-2 — controlled deployment:** create namespace, quotas, NetworkPolicies, dedicated PVC, pinned Ollama deployment and ClusterIP service through Fleet. Keep API inaccessible except from the gateway and approved maintenance path.

**AI-3 — model onboarding:** approve one small model with license/provenance record; pull it through the controlled process; verify digest/tag and persistence across pod recreation.

**AI-4 — integration:** route an authenticated Mini-HQ request through the gateway; prove unauthorized project/model access is denied and direct Ollama bypass is blocked.

**AI-5 — operational acceptance:** measure CPU/RAM/disk, latency, throughput, concurrency, timeout/cancellation, restart recovery, model persistence, quotas, redaction and alerts. Run sustained-load and resource-pressure tests without starving platform services.

Acceptance statuses are `UNKNOWN`, `INCOMPLETE`, `PASS`, `FAIL` or `NOT_APPLICABLE`. No stage is accepted from a manifest review alone; retain runtime evidence tied to exact image/model and configuration revisions.

## 9. Open decisions

1. Which Mini-HQ gateway/provider adapter owns authentication and request routing.
2. Initial model allowlist, licenses, quantization, context limits and approval process.
3. CPU-only capacity budget and model PVC quota after measured cluster allocatable capacity.
4. Whether and how GPU acceleration is supported on Marvlin after hardware/driver validation.
5. Project usage accounting semantics (requests, tokens, compute time, or a combination).
6. Whether model blobs are backed up or re-acquired from verified sources during recovery.
7. Approved model acquisition registries and egress policy.
8. Whether embedding workloads share this Ollama deployment or receive a separately budgeted service.

## 10. Explicit non-goals

- No host inspection, installation, model download or Kubernetes change is performed by this document.
- No assumption that GPU acceleration is available.
- No direct public Ollama endpoint.
- No direct client bypass of Mini-HQ authorization.
- No prompt/completion content logging or default retention.
- No model license or quality endorsement without review.
