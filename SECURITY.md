# Security policy

Relic stores people's photo libraries, so we take integrity and privacy issues seriously.

## Supported versions

Relic is pre-release; only the latest `main` is supported.

## Reporting a vulnerability

Please **do not** open a public issue. Report privately through GitHub: **Security → Report a vulnerability** on this repository.

Include steps to reproduce, affected component (backend, frontend or mobile), and impact. We aim to acknowledge reports within a few days.

Issues of particular interest: authentication or session flaws, path traversal in upload/restore, any way to make a restore return bytes that differ from the original, and cross-user data access.

## Not a backup

Relic is a single copy in a single place. Keep independent backups of anything you care about.
