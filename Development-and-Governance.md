# Development and governance

## Contribution flow

1. Create or choose an issue using the repository's structured issue forms.
2. Branch from `main` in this private repository (`feat/...`, `fix/...`, `docs/...`).
3. Keep the change focused; add tests and update docs for behavior or policy changes.
4. Open a pull request using the template and link the issue (`Closes #N`) when relevant.
5. Wait for required CI checks and CODEOWNER approval; resolve review conversations.
6. Squash-merge through GitHub. Never push directly to `main`.

## Protected branch

`main` requires a pull request, one approval including CODEOWNER review, passing Go/SPA/container checks, and resolved conversations. Force-pushes and branch deletion are disabled. Repository governance is documented at [`docs/governance.md`](https://github.com/AndersonTavares0/LearnVault/blob/main/docs/governance.md).

## Safety rules

- Never commit credentials, user data, real course media, database files, or generated output.
- Automated tests use temporary paths and synthetic fixtures, never `/mnt/cursos`.
- Preserve read-only access to the physical library.
- Security issues must be reported privately through GitHub Security Advisories.
- Clean-room product research must not reproduce proprietary implementation or visual identity.
