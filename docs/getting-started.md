# Getting started

## Prerequisites

- Go 1.26+
- Node.js 20+ and npm
- For the mobile app: Expo tooling plus Xcode (iOS Simulator) or Android Studio (emulator)

## Backend

```bash
cd backend
make run     # serves the API on http://localhost:8000
make test    # go test ./... -race
make build   # builds bin/relic
make bench   # runs the benchmark suite
```

Data (SQLite database and stored chunks) lives under `backend/data/`, which is git-ignored.
Back it up like any other data. Relic is **not** a backup tool.

## Frontend

```bash
cd frontend
npm install
npm run dev     # dev server with hot reload
npm run build   # type-check and production build into dist/
npm run lint
```

## Mobile

See [`mobile/README.md`](../mobile/README.md).

## API quick look

```bash
curl -s -X POST localhost:8000/api/shoots/<id>/archive   # {"job_id":"..."}
curl -s localhost:8000/api/jobs/<job_id>                 # job state
curl -N localhost:8000/api/jobs/<job_id>/events          # streamed progress
```

## Internal notes

Early planning documents from the project's first weeks are kept in [`docs/internal/`](internal) for context. They may be out of date.
