# Getting started

## Requirements

- Go 1.25 or newer
- Node.js 24 or newer and npm
- Docker only if you choose the optional Compose workflow

## Native development

From the repository root:

```sh
npm ci
npm run check
npm run build
go test ./...
go run ./cmd/learnvault
```

The frontend source is in `web/src`; the SvelteKit build is embedded from `cmd/learnvault/web/build` into the Go executable. Docker is not needed for normal development.

## Safe local configuration

Copy `deploy/compose/.env.example` only if you intend to use Compose, and configure writable application data/cache directories plus a test library. The bundled `testdata/library` is synthetic and contains no real course content.

Never point tests or local experiments at `/mnt/cursos`. Keep credentials out of source control. See [repository security policy](https://github.com/AndersonTavares0/LearnVault/blob/main/SECURITY.md) and [contribution guide](https://github.com/AndersonTavares0/LearnVault/blob/main/CONTRIBUTING.md).
