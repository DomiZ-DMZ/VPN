# VPN

Self-hosted WireGuard VPN with controlled client enrollment, group-based network segmentation, a privacy-preserving registration portal, and OpenPGP-protected system notifications.

## Repository structure

This repository is the source of truth for architecture, implementation, security requirements, tests, operations, and evidence.

## Development workflow

- Work in thematic branches; do not commit directly to `main`.
- Validate each work area and submit it through a pull request.
- Merge only reviewed and accepted work.
- Keep administrative interfaces private; remote administration is via an authenticated SSH tunnel.
- Default-deny network access between groups. A separate subnet is not, by itself, an isolation boundary.
- Do not collect or retain VPN traffic or connection metadata for monitoring. Keep only necessary administrative lifecycle audit events.
- All system email must be individually OpenPGP-encrypted and signed; no plaintext fallback.
- Do not collect or verify civil/legal identity. Verify only control of the submitted email delivery path and OpenPGP key.

## Initial status

This is the repository bootstrap commit. Architecture and implementation work belongs in dedicated branches.
