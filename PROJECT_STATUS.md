---
name: simpleapp (Learning-Log)
tagline: Training log for learning production ops
status: paused
summary: Learning project — a trivial personal training log (FastAPI + Postgres) used to practice the production layers around it: data, security, observability, packaging and deploy.
next: Write first pytest tests (against a throwaway Postgres), the prerequisite for a CI test step
blocked_by:
updated: 2026-12-03
---
<!--
Maintained by Claude Code, read by cc-projects.
status: idea | active | paused | blocked | done | abandoned
Git state is computed by cc-projects. Don't write it here.
-->

# simpleapp (Learning-Log)

## Current state
Phases 1–5 done (app, JSON API, SQLAlchemy/Postgres/Alembic, session auth + OWASP basics, JSON logs + OTel traces/metrics + health/readiness).
Phase 6 in progress: Dockerfile, docker-compose (app + Postgres + migrate + Elastic/Kibana/APM Server + Grafana/Tempo/Loki/Prometheus via one OTel Collector), and `k8s/` manifests tested on `kind` are all done.
A provisioned Grafana "simpleapp Overview" dashboard exists; 7 of 8 panels verified via API, the Tempo traces panel is unverified (Grafana TraceQL limitation).
Paused 2026-12-02 with Phase 6 nearly done: only the CI pipeline is left. Phase 7 (hardening) not started. Detailed phase notes live in `CLAUDE.md`.

## Next steps
- [ ] Automated tests: none exist yet (`tests/` only holds the manual `smoke_tests.md`); add pytest (new dependency) so CI has something to run
- [ ] CI pipeline (no `.github/workflows/` yet) — closes Phase 6
- [ ] Phase 6 commit + phase-completion note in `CLAUDE.md`
- [ ] Phase 7: 12-factor review, rate limiting on `/login`, graceful shutdown, reverse proxy + TLS; load test to be written by a separate agent working black-box against the running stack

## Open questions
- CI runner: GitHub-hosted Actions (recommended, the realistic setup), `act` for local runs, or a self-hosted runner? Not decided
- Does the Grafana Tempo traces panel actually render in the browser UI? (couldn't verify by automation)
- k8s has no equivalent of compose's `service_completed_successfully` for the migrate Job — Helm hook, Argo sync wave, or CI step ordering? (guess: CI ordering, once CI exists)
- Should CI also build/push an image to a registry? (`k8s/` currently relies on `kind load docker-image` + `imagePullPolicy: Never`)

## Decisions
- 2026-12-03: Load test will be built by a separate agent with no code access, treating the running stack as a black box; no load-test code or extra users added here, because part of the exercise is seeing what an agent discovers on its own (credentials, cookie session, login cost); no handoff brief given
- 2026-12-02: Paused the project before starting CI, because the user chose to pause (no reason given)
- 2026-09-07: Fan telemetry out to Grafana stack alongside Elastic purely in Collector config, because backend choice should be a Collector concern, not app code
- 2026-09-07: Use a dedicated Elastic APM Server instead of the exporter's `mapping: mode: otel`, because that mode broke metrics with ES 8.15.3
- 2026-09-07: Ship logs via OTel logging bridge (OTLP) alongside stdout JSON, because it reuses installed packages and keeps native dev unchanged
- 2026-09-07: Scope `k8s/` to app + Postgres only, because the observability stack was already proven in compose; the step is about the deploy pattern
- 2026-09-07: Use OTLP HTTP/protobuf exporter, not gRPC, because it avoids a `grpcio` native dependency
- 2026-09-07: Force delta temporality for histograms, because the Collector's elasticsearch exporter dropped cumulative histograms
- 2026-09-07: Run migrations as a separate one-off `migrate` compose service, because schema changes should be explicit, not folded into app startup
- 2026-09-07: Single-stage Dockerfile, non-root user, because `psycopg2-binary` needs no compiler and non-root is a cheap security win
- 2026-09-04: Defer Elastic export from Phase 5 to Phase 6, because native Elasticsearch install is heavy and nearly free once compose exists
- 2026-09-04: Console OTel exporters + SimpleSpanProcessor in native dev, because fast local feedback matters more than overhead here
- 2026-09-04: Stdlib-only JSON log formatter, because `logging` + `extra={}` already covers it without a dependency
- 2026-08-28: Single-user session-cookie auth with stdlib scrypt, because this is one person's log; multi-user authz is out of scope
- 2026-08-28: Alembic owns schema creation (no `create_all()` at boot), because migrations should be the single source of schema truth
- 2026-08-28: Swap SQLite → Postgres 14 installed natively, because the point is learning the swap before Docker
- 2026-08-28: Vanilla JS fetch client over JSON API, because the frontend should be a plain API consumer
