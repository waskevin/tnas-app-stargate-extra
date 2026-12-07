# stargate for TerraMaster TOS

Offline-prepared dual-architecture materials for `linux/amd64` and `linux/arm64`.

- Upstream: https://github.com/louismanson/stargate
- Image: `docker.io/louismanson/stargate@sha256:f236bc2d67d698f1a75cb05060fc393500c36b20013ab4bce06ad535a906408a`
- Container port: 4015
- Prepared package: `1.0.1` (security-hardened Compose, dual architecture)
- Base x86_64/ARM evidence is retained in `publish/stargate-x86-runtime-evidence-20261204.json` and `publish/stargate-arm-runtime-evidence-20261204.json`.
- Post-hardening ARM regression is pending because the NAS could not reach Docker Hub.
- Submission status: offline_only_not_submitted
- App IDs: `stargate-extra-tnas`, `stargate-extra-tnas-arm64`
- Package version: `1.0.2`
