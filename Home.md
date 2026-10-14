# LearnVault

Welcome to the LearnVault project wiki. This space is for navigable project guidance; source code and policy remain authoritative in the [main repository](https://github.com/AndersonTavares0/LearnVault).

## Start here

- [Getting started](Getting-Started) — prerequisites, local build, and safe test data
- [Architecture](Architecture) — application boundaries and data flow
- [Roadmap](Roadmap) — product direction and release targets
- [Development and governance](Development-and-Governance) — issues, branches, pull requests, and reviews
- [Operations](Operations) — optional container deployment and data safety

## Project principles

- The core is a portable Go executable with an embedded SvelteKit SPA; Docker and Podman are optional adapters.
- The physical course library is external and read-only. Never use real course data in tests or commit it.
- Product inspiration is clean-room: do not copy another product's code, assets, branding, text, or pixel-level layouts.
- Repository rules and current implementation status are maintained in the repository's `CONTRIBUTING.md`, `docs/`, and `ROADMAP.md`.
