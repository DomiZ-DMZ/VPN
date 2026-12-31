# Infrastructure documentation

Infrastructure workstreams are developed on thematic branches. Do not commit directly to `main`.

## Marvlin K3s service platform

- [Self-hosted service catalogue and deployment plan](marvlin-k3s-services/README.md)
- [Managed Kubernetes platform: Rancher, IAM, GitOps, observability and resource governance](marvlin-k3s-services/managed-platform.md)
- [Ollama self-hosted AI inference service and Mini-HQ integration](marvlin-k3s-services/ollama-inference.md)
- [Public edge connectivity: isolated Hetzner gateway, WireGuard and external email](marvlin-k3s-services/public-edge-connectivity.md)

The managed-platform design is a target architecture, not evidence that the host has been inspected or any service has been deployed. Existing host and storage constraints remain in force.
