# ZF-10 Basic architecture setup
Status: Draft

## 1. Problem and outcome
The repo (`zfs-eCommerce-app`, product "Wink Clothing") contains only a README. Developers need a runnable foundation: six FastAPI service skeletons with a shared library, a React frontend skeleton, and a Docker Compose stack behind an Nginx gateway with Redis. Done means `docker compose up` brings the whole stack up healthy, `/api/v1/<svc>/ping` answers through the gateway, the frontend loads, and backend and frontend test suites pass. (Service `/health/*` endpoints are internal only; the gateway exposes `/healthz`.)

## 2. Scope
In scope
- Backend: `packages/wink_common` plus skeletons for auth, catalog, cart, order, inventory, payment services, each with health endpoints, per-service SQLite (WAL) engine/session setup and an Alembic baseline.
- Frontend: React + TypeScript (strict) + Tailwind + TanStack Query + TanStack Table skeleton, Atomic Design folders, Vitest tests.
- Orchestration: Dockerfiles (non-root, multi-stage), `docker-compose.yml`, Nginx gateway, Redis, `.env.example`, Makefile, README run instructions.

Out of scope
- Business models, tables, endpoints or UI beyond health/ping/hello (no auth logic, RBAC, catalog CRUD, checkout).
- GitHub Actions CI/CD, AWS, Terraform, ECS, TLS/HSTS/WAF (local gateway is plain HTTP on localhost).
- notification-worker, review-service, Redis Streams/events, JWT/security helpers, load tests.
- Production compose file, backups, observability stack, local hot-reload override.

## 3. Requirements
Backend
- R1: The repo must be a monorepo with `packages/wink_common/` and `services/{auth,catalog,cart,order,inventory,payment}-service/`, each service an independently installable Python 3.12 package using the layered layout (`main.py`, `core/`, `api/v1/routers/`, `schemas/`, `services/`, `repositories/`, `models/`, `tests/`).
- R2: Each service must expose `GET /health/live` (200 when process is up) and `GET /health/ready` (200 when its SQLite DB answers `SELECT 1` and Redis answers `PING`; 503 otherwise).
- R3: Each service must expose its API under `/api/v1/` and provide one placeholder route `GET /api/v1/<name>/ping` returning `{"service": "<name>-service", "status": "ok"}` (names: auth, catalog, cart, orders, inventory, payments).
- R4: `wink_common` must provide an async SQLite engine factory that applies WAL, `synchronous=NORMAL`, `foreign_keys=ON`, `busy_timeout=5000` on every connection, plus a session factory and a declarative base.
- R5: `wink_common` must provide settings helpers (env-driven `BaseServiceSettings`: service name, database URL, Redis URL, log level), structured JSON logging with a per-request `X-Request-ID` context, and RFC 9457 problem-detail error handlers.
- R6: Each service must own a separate SQLite file (path from env, default under `/data/<service>.db` in containers) and no service may import another service's code.
- R7: Each service must contain an Alembic setup (`alembic.ini`, `migrations/env.py` with `render_as_batch=True`, async-compatible) with an empty baseline revision, and `alembic upgrade head` must succeed against a fresh DB. Migrations must not run automatically on app startup.
- R8: Backend quality tooling must be configured at the workspace root `pyproject.toml` (ruff, mypy strict, pytest) and run via `make lint` and `make test`.

Frontend
- R9: `frontend/` must be a pnpm project (Vite + React + TypeScript with `strict: true`) using Tailwind CSS, TanStack Query (provider configured) and TanStack Table (one typed example table component).
- R10: The frontend must use Atomic Design folders (`atoms/`, `molecules/`, `organisms/`, `templates/`, `pages/`) and render a Home page that shows the gateway's aggregate API status by calling `/api/v1/<svc>/ping` via TanStack Query through a single typed API client whose base URL comes from `VITE_API_BASE_URL` (default `/api/v1`).
- R11: `pnpm test` (Vitest + Testing Library), `pnpm typecheck`, `pnpm lint` and `pnpm build` must pass; public interfaces must not use `any`.

Orchestration
- R12: A single `docker compose up --build` from the repo root must start `gateway`, `frontend`, six services and `redis`, all with healthchecks, and services must wait for healthy dependencies (`depends_on: condition: service_healthy`).
- R13: Only the gateway may publish a host port (`127.0.0.1:8080`); services, frontend and Redis must be reachable only on internal Compose networks (separate `edge` and `app` networks; Redis and services not on `edge`).
- R14: The Nginx gateway must route `/api/v1/auth/*`, `/catalog/*`, `/cart/*`, `/orders/*`, `/inventory/*`, `/payments/*` to the matching service, `/` to the frontend, and `/healthz` to itself; it must return 404 for `/docs`, `/redoc`, `/openapi.json` and `/health/ready` from outside, set `server_tokens off`, security headers, a request-size limit (1m), per-IP rate limiting returning 429, and forward `X-Request-ID`, `X-Forwarded-For`, `X-Forwarded-Proto`.
- R15: Every image must use multi-stage builds, pinned base versions, a non-root user, an exec-form `CMD`, a `HEALTHCHECK`, and a `.dockerignore` excluding `.env*`, `.git`, `node_modules`, `.venv`, `tests`, `*.db`, `*.pem`, `*.key`. One parameterised `docker/backend.Dockerfile` (build arg `SERVICE_DIR`) builds all services.
- R16: Configuration must be 12-factor: `.env.example` lists all variables with placeholder values only, `.env` is gitignored, Compose reads config from env, and no secret appears in any image layer or committed file. Redis must require a password. SQLite data must live in a named volume per service.
- R17: The README must document prerequisites, `make`/compose commands, the service/route table and how to run tests and migrations.

## 4. Acceptance criteria
- AC1 (R1): Given a clean checkout, when `pip install -e packages/wink_common -e services/<s>` is run for each service, then installation succeeds and `import <s>_service` works (`auth_service`, `catalog_service`, `cart_service`, `order_service`, `inventory_service`, `payment_service`).
- AC2 (R2): Given a service app with a working temp SQLite and fakeredis, when `/health/live` and `/health/ready` are called, then both return 200; given the DB or Redis is unavailable, `/health/ready` returns 503 with a problem-detail body and `/health/live` still returns 200.
- AC3 (R3): Given the running app, when `GET /api/v1/<name>/ping` is called, then the response is 200 with the exact JSON in R3.
- AC4 (R4): Given an engine from the factory on a file DB, when `PRAGMA journal_mode`, `foreign_keys`, `busy_timeout` and `synchronous` are queried on a new connection, then they return `wal`, 1, 5000 and 1 (NORMAL).
- AC5 (R5): Given a request with `X-Request-ID: abc`, then the response echoes `abc` and a JSON log line contains `request_id: "abc"`; given an unhandled route error or 404, the body is `application/problem+json` with `type`, `title`, `status`.
- AC6 (R6): Given the Compose stack, when volumes are listed, then there are six distinct per-service data volumes; a scan of `services/*/src` shows no cross-service imports (checked by a test or lint rule).
- AC7 (R7): Given an empty DB path, when `alembic upgrade head` runs in each service, then exit code is 0 and `alembic_version` exists; starting the app never creates `alembic_version` by itself.
- AC8 (R8): Given the repo root, when `make lint` and `make test` run, then both exit 0; ruff and `mypy --strict` are included.
- AC9 (R9): Given `frontend/`, then `tsconfig.json` has `strict: true`, `package.json` has tailwindcss, `@tanstack/react-query` and `@tanstack/react-table`; `pnpm-lock.yaml` is committed.
- AC10 (R10): Given mocked fetch returning 200 for all pings, when Home renders, then each of the six services shows "ok"; when one returns 500, that service shows an error state and others still show "ok". Source folders match the five Atomic Design names. The client uses `VITE_API_BASE_URL`, defaulting to `/api/v1`.
- AC11 (R11): When `pnpm test && pnpm typecheck && pnpm lint && pnpm build` run in `frontend/`, then all exit 0.
- AC12 (R12): Given Docker is available, when `docker compose up -d --build` runs, then within 120s `docker compose ps` shows all nine containers `healthy`.
- AC13 (R13): When `docker compose config` is inspected, then only `gateway` has `ports`, bound to `127.0.0.1:8080`, and `redis`/services are not attached to `edge`; `curl localhost:6379` fails.
- AC14 (R14): Given the stack is up, then `curl localhost:8080/api/v1/<name>/ping` returns 200 for each of six services, `/` returns the frontend HTML, `/healthz` returns 200, `/docs`, `/redoc`, `/openapi.json`, `/health/ready` return 404, the `Server` header has no nginx version, and more than the configured burst of rapid requests on `/api/v1/auth/` yields 429. A static `nginx -t` on the config passes.
- AC15 (R15): When `docker inspect`/`docker history` is run per image, then `User` is non-root, `Healthcheck` is set, no `.env` content exists in layers; hadolint (or manual review if unavailable) reports no errors; `.dockerignore` contains required patterns.
- AC16 (R16): Given `.env.example`, then every `${VAR}` in `docker-compose.yml` is defined there with a placeholder; `git check-ignore .env` succeeds; Compose fails with a clear message when the Redis password variable is unset; Redis rejects unauthenticated `PING` inside the network.
- AC17 (R17): README contains the sections listed in R17 and the commands in it work as written (reviewer follows them once).

## 5. Technical design
Layout (new files; nothing exists yet):
```
pyproject.toml  Makefile  .env.example  .gitignore  .dockerignore  docker-compose.yml  README.md
packages/wink_common/{pyproject.toml,src/wink_common/{config,db,redis,errors,logging,health}.py,tests/}
services/<name>-service/{pyproject.toml,alembic.ini,migrations/{env.py,versions/0001_baseline.py},src/<name>_service/{main.py,core/{settings,deps}.py,api/v1/routers/ping.py,...},tests/}
frontend/{package.json,pnpm-lock.yaml,vite.config.ts,tailwind config,tsconfig.json,src/{atoms,molecules,organisms,templates,pages,api,main.tsx},tests}
docker/{backend.Dockerfile,frontend.Dockerfile,nginx/{nginx.conf,conf.d/{gateway,frontend-spa}.conf,snippets/*}}
scripts/{smoke-test.sh,verify-env.sh}
```
- Services: `create_app()` factory in `main.py` with lifespan creating engine and Redis client, mounting `wink_common` handlers and request-ID middleware. Health routes live in `wink_common.health` (router factory taking readiness checks) and are mounted by each service. Uvicorn listens on 8000 with `--forwarded-allow-ips` set to the gateway, never `*`.
- Redis: `wink_common.redis` creates a pooled `redis.asyncio` client from `REDIS_URL`; tests use `fakeredis`.
- DB: `wink_common.db` implements `create_sqlite_async_engine` (aiosqlite) with PRAGMAs per connection, `async_sessionmaker`, `Base`. No tables beyond Alembic's version table.
- Alembic: per service `migrations/env.py` reads the service settings' DB URL, `render_as_batch=True`. Run via `make migrate` (loops services) and as an explicit one-shot `docker compose run --rm <svc> alembic upgrade head`; not on startup.
- Gateway: Nginx (`nginxinc/nginx-unprivileged`, pinned) with upstreams per service, `least_conn`, keepalive, `max_fails=3 fail_timeout=15s`, rate-limit zones (auth stricter), `limit_req_status 429`, blocked paths via `location = ... { return 404; }`, no CORS (same origin). Service `/health/*` is not routed; only `/healthz` on the gateway.
- Frontend image: pinned node builder using `corepack` pnpm with `--frozen-lockfile`; runtime `nginx-unprivileged` on 8080 with SPA fallback and `/healthz`.
- Compose: networks `edge` (gateway, frontend) and `app` (gateway, services, redis, `internal: true`). Containers `read_only` where feasible with tmpfs, `cap_drop: [ALL]`, `no-new-privileges`.
- Failure handling: readiness 503 on DB/Redis failure; gateway returns 502/503 when an upstream is down; Compose healthchecks keep the gateway waiting for services.

## 6. Risks and open points
- Companion standards files (frontend, backend, infra) were not supplied; conventions come from the provided overview/backend/infra context and judgement.
- Docker may be unavailable in the build environment: AC12-AC16 runtime checks then fall back to `docker compose config`, `nginx -t` (if available) and static review, recorded as skipped in evidence.
- Assumption: route prefixes `/api/v1/{auth,catalog,cart,orders,inventory,payments}` map to services `*-service` (orders -> `order-service`, payments -> `payment-service`).
- Assumption: local gateway uses plain HTTP; TLS/HSTS deferred to the AWS phase.
- Assumption: `.github/skills` stays untouched and is excluded from Docker contexts.
- Python tests run with `pytest` via `make test`; frontend tests via `pnpm test`.
- Wording fix vs ticket: the gateway does not route service `/health/*`; gateway-level checks use `/api/v1/<svc>/ping` and `/healthz`.

## 7. Traceability
| R | AC | Planned check |
| --- | --- | --- |
| R1 | AC1 | `make install` / pip install step; per-service import smoke test |
| R2 | AC2 | `packages/wink_common/tests/test_health.py`, service `tests/integration/test_health.py` |
| R3 | AC3 | service `tests/unit/test_ping.py` |
| R4 | AC4 | `packages/wink_common/tests/test_db.py` |
| R5 | AC5 | `packages/wink_common/tests/test_logging.py`, `test_errors.py` |
| R6 | AC6 | `tests/test_isolation.py` (root), `docker compose config` |
| R7 | AC7 | service `tests/integration/test_migrations.py` |
| R8 | AC8 | `make lint`, `make test` |
| R9 | AC9 | `frontend/tests/config.test.ts` / manual file check |
| R10 | AC10 | `frontend/src/pages/Home.test.tsx` |
| R11 | AC11 | `pnpm test/typecheck/lint/build` |
| R12 | AC12 | manual: `docker compose up -d --build`, `docker compose ps` |
| R13 | AC13 | `docker compose config`; manual curl |
| R14 | AC14 | `scripts/smoke-test.sh` against running stack; `nginx -t` |
| R15 | AC15 | `docker inspect`, hadolint, review |
| R16 | AC16 | `scripts/verify-env.sh`; `git check-ignore`; compose config |
| R17 | AC17 | manual README walkthrough |

## 8. Tasks
- backend: Backend shared lib and six service skeletons (paths: packages/, services/, pyproject.toml, Makefile) — R1-R8
- frontend: React frontend skeleton (paths: frontend/) — R9-R11
- orchestration: Docker, Compose, Nginx gateway, env and docs (paths: docker/, docker-compose.yml, .env.example, .gitignore, .dockerignore, scripts/, README.md) — R12-R17

Shared files: `Makefile` and root `pyproject.toml` belong to `backend`; `.env.example`, `.gitignore`, `.dockerignore`, `README.md` belong to `orchestration`. Contract between tasks: services listen on 8000 and expose paths in R2/R3; frontend serves on 8080 with `/healthz`; Python package and env var names follow R1/R6 (`DATABASE_URL`, `REDIS_URL`, `LOG_LEVEL`, `SERVICE_NAME`).
