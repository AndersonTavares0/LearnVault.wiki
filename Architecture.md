# Architecture

LearnVault is a single portable service. The native Go executable is the source of truth; Docker Compose and rootless Podman/Quadlet are optional deployment adapters.

```text
Browser
  | HTTP / authenticated media (Range)
  v
Go service + embedded SvelteKit SPA
  |-- SQLite: accounts, catalog metadata, personal study state
  |-- cache: disposable derived files
  `-- external course library: read-only
```

## Repository boundaries

- `cmd/learnvault/`: executable entry point and embedded SPA output
- `internal/`: backend packages not exposed as public Go libraries
- `web/src/`: SvelteKit frontend source
- `deploy/`: optional container and platform packaging definitions
- `testdata/`: synthetic fixtures only

The catalog scan reads filesystem metadata and does not mutate the library. Persistent application data, disposable cache, and external course media are separate. Admin actions should be explicit; avoid hidden startup work.

Canonical detail: [architecture document](https://github.com/AndersonTavares0/LearnVault/blob/main/docs/architecture.md).
