# Praxis

Monorepo of backend services, distributed systems prototypes, and developer tooling projects.

## Projects

| Directory | Project | Stack | Tests | Description |
| :--- | :--- | :--- | :--- | :--- |
| [`campus-sensor-engine/`](./campus-sensor-engine) | Campus Sensor Engine | FastAPI, Async SQLAlchemy, Redis, Locust | 13 test files | IoT telemetry ingestion and sliding-window alert rule engine with Redis cooldown locks. |
| [`the-last-seat/`](./the-last-seat) | TheLastSeat | FastAPI, PostgreSQL, Redis, React 19 | 9 test files | Concurrent ticket reservation engine using distributed locks and idempotency keys to prevent double-booking. |
| [`change-detector/`](./change-detector) | Change Detector | FastAPI, Playwright, React, TypeScript | 5 test files | Website change monitoring and visual/DOM regression detection service with automated alerting. |
| [`culprit/`](./culprit) | Culprit | Next.js, TypeScript, Node.js, Prisma | — | Incident attribution and release correlation dashboard mapping production outages to commits. |
| [`proxy-proof/`](./proxy-proof) | ProxyProof | FastAPI, Flutter, React, TypeScript | 9 test files | BLE proximity attendance verification platform (compiled Android APK excluded from git). |

## Usage

Each subdirectory is self-contained with its own `README.md`, dependency manifest, setup instructions, and container configuration (`Dockerfile` / `docker-compose.yml`) where applicable.
