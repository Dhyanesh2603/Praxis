# Praxis

> Applied backend, distributed systems, and developer tooling collection.

| Folder | Project | Stack | Tests | Summary |
| :--- | :--- | :--- | :--- | :--- |
| [`campus-sensor-engine/`](./campus-sensor-engine) | **Campus Sensor Engine** | FastAPI, Async SQLAlchemy, Redis, Locust | 13 test files | High-throughput IoT telemetry ingestion & sliding-window alert rule engine with Redis cooldown locks (GDG Wildcard entry). |
| [`the-last-seat/`](./the-last-seat) | **TheLastSeat** | FastAPI, PostgreSQL, Redis, React 19 | 9 test files | High-concurrency ticket reservation engine with distributed locks and idempotency keys preventing double-bookings. |
| [`change-detector/`](./change-detector) | **Change Detector** | FastAPI, Playwright, React, TypeScript | 5 test files | Website change monitoring and visual/DOM regression detection platform with automated alerting. |
| [`culprit/`](./culprit) | **Culprit** | Next.js, TypeScript, Node.js, Prisma | — | Incident attribution and release correlation dashboard linking production outages to offending commits. |
| [`proxy-proof/`](./proxy-proof) | **ProxyProof** | FastAPI, Flutter, React, TypeScript | 9 test files | Anti-proxy BLE proximity attendance verification platform *(compiled Android APK excluded from git)*. |

Each project subdirectory contains its own `README.md`, setup instructions, and (where applicable) `docker-compose.yml` or `Dockerfile`.
