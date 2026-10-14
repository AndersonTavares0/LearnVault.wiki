# Operations

Operations documentation describes optional deployment adapters. The application itself remains a portable Go executable; do not make Docker a hidden runtime requirement.

## Optional container deployment

- Compose definition: [`deploy/compose/compose.yaml`](https://github.com/AndersonTavares0/LearnVault/blob/main/deploy/compose/compose.yaml)
- Container build: [`deploy/container/Containerfile`](https://github.com/AndersonTavares0/LearnVault/blob/main/deploy/container/Containerfile)
- Rootless Podman unit: [`deploy/quadlet/learnvault.container`](https://github.com/AndersonTavares0/LearnVault/blob/main/deploy/quadlet/learnvault.container)

Keep durable `/data`, disposable `/cache`, and external `/library` separate. Mount the library read-only. Use synthetic fixtures for verification, and never run setup or write probes against real course storage.

## Backups and recovery

Back up non-regenerable application data (SQLite, configuration, and manually uploaded assets) consistently. Cache and derived media are disposable. A recovery procedure should include a restore test; deployment-specific destination and retention are maintained with homelab operations.

## Security

Do not paste secrets, private addresses, or personal course details into wiki pages or public reports. Follow the repository's [SECURITY.md](https://github.com/AndersonTavares0/LearnVault/blob/main/SECURITY.md).
