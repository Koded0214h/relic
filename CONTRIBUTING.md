# Contributing to Relic

Thanks for your interest. Relic is early and experimental, so small, focused changes are easiest to review.

## Before you start

- Check [existing issues](../../issues). For anything larger than a bug fix, open an issue first so we can agree on the approach.
- Relic's core promise is **bit-for-bit restore**. Any change touching codecs or storage must keep verify-before-write intact and come with tests.

## Setup

See [docs/getting-started.md](docs/getting-started.md).

## Checks to run before opening a PR

```bash
# backend
cd backend && go vet ./... && go test ./... -race

# frontend
cd frontend && npm run lint && npm run build

# mobile
cd mobile && npx tsc --noEmit
```

CI runs the same checks.

## Pull requests

- Branch from `main`; keep one logical change per PR.
- Describe what changed and why; link the issue.
- Add or update tests and docs where relevant.
- By contributing you agree your work is licensed under the [MIT License](LICENSE).

## Conduct

Everyone is expected to follow the [Code of Conduct](CODE_OF_CONDUCT.md).
