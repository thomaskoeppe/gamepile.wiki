Both `web` and `worker` export OpenTelemetry **traces** and **structured logs** over OTLP.
Any compatible collector works — SigNoz, Grafana Alloy, Tempo + Loki, Jaeger, the
OpenTelemetry Collector.

**Observability is entirely optional.** Omit the OTLP variables and the services start
normally and log to stdout only.

---

## Quick setup

Set these on both services. With `docker-compose.yml`, put them in `.env`.

```env
# Base OTLP endpoint. The logs exporter appends /v1/logs automatically.
OTEL_EXPORTER_OTLP_ENDPOINT=https://ingest.us2.signoz.cloud/

# Auth headers — comma-separated key=value pairs
OTEL_EXPORTER_OTLP_HEADERS=signoz-ingestion-key=your-ingestion-key

# Wire protocol — http/protobuf works with every major collector
OTEL_EXPORTER_OTLP_TRACES_PROTOCOL=http/protobuf
```

Optional:

```env
# Override the traces endpoint if your collector uses a different path
OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=https://ingest.us2.signoz.cloud/v1/traces

# OTel SDK's own log verbosity
OTEL_LOG_LEVEL=info

# Verbose OTel output from the Next.js instrumentation layer
NEXT_OTEL_VERBOSE=0
```

Worker-only:

```env
OTEL_SERVICE_NAME=gamepile-worker
WORKER_LOG_TO_STDOUT=true
```

> **Watch the worker's default.** `OTEL_EXPORTER_OTLP_ENDPOINT` defaults to
> `http://localhost:4318` in the worker but is unset in web. If you configure only web, the
> worker will keep trying a local collector.

---

## What is exported

| Signal          | Web                                    | Worker                                    |
| --------------- | -------------------------------------- | ----------------------------------------- |
| Traces          | Next.js instrumentation + manual spans | Auto-instrumented Node + manual job spans |
| Structured logs | Application logger → OTLP              | Application logger → OTLP                 |
| Browser logs    | Forwarded via `POST /api/logs`         | —                                         |

Logs go to **stdout** on both services regardless of whether OTLP export is configured.
`WORKER_LOG_TO_STDOUT=false` turns that off for the worker if you only want OTLP.

### Notable spans

- Every HTTP request through the Next.js instrumentation.
- Every job execution in the worker, wrapped explicitly with a status set from the outcome.
- Auto-instrumented outbound HTTP (Steam API), PostgreSQL and Redis calls in the worker.

---

## Structured logging

One logger implementation in `@gamepile/shared`, used by both runtimes.

```ts
const log = logger.child("server.actions.collections:createCollection");

log.debug("Resolving membership", { collectionId });
log.info("Collection created", { userId, collectionId });
log.warn("Collection limit reached", { userId, limit });
log.error("Failed to create collection", error, { userId });
```

**Namespace convention:** `<layer>.<module>:<operation>` — for example
`api.routes.auth:callback`, `worker.jobs:completion`, `server.middleware:proxy`. Child
loggers inherit and merge their parent's base context, so a request id attached once flows
through everything below it.

`console.log` and `console.error` are forbidden project-wide: console output bypasses the
OTLP exporter and drops all structured context.

### Sinks

Log records fan out through composable **sinks** (`packages/shared/src/log-sinks.ts`):

| Sink   | Enabled by                              | Output                                    |
| ------ | --------------------------------------- | ----------------------------------------- |
| stdout | always (worker: `WORKER_LOG_TO_STDOUT`) | Console, sanitized                        |
| OTLP   | `OTEL_EXPORTER_OTLP_ENDPOINT` set       | Your collector                            |
| file   | `LOG_FILE_ENABLED=true`                 | Rotating files via `rotating-file-stream` |

Sinks are composed, and **a failing sink never takes down the caller** — a failure is
reported once and the remaining sinks still receive the record. Logging must not be able to
break a request.

### File logging

Off by default. Useful when you want local retention without a collector.

```env
LOG_FILE_ENABLED=true
LOG_FILE_DIR=./logs          # must be writable by the container user (uid 1001)
LOG_FILE_MAX_SIZE=10M
LOG_FILE_INTERVAL=1d
LOG_FILE_MAX_FILES=14
LOG_FILE_COMPRESS=gzip
LOG_FILE_FORMAT=json         # newline-delimited JSON
```

`LOG_FILE_NAME` defaults to `<LOG_SERVICE>.log`, which keeps web and worker from writing
into the same file.

### Levels

`LOG_LEVEL` (`debug` | `info` | `warn` | `error`, default `info`) is applied **before**
export — records below the threshold are dropped rather than shipped and filtered.

---

## Browser logs

`lib/browser-logger.ts` batches client-side entries and POSTs them to `/api/logs`, which
forwards them through the server logger to your collector. Records carry
`log.source: "browser"`, so client errors sit next to server records in one place.

The endpoint enforces an origin check against `WEB_APP_URL` — a cross-origin POST is
rejected with `403`.

---

## Request correlation

The middleware generates an `x-request-id` UUID per request and attaches it to both the
forwarded request and the response. Route handlers and actions read it into their child
logger, so filtering on one id gives the whole request across log records and spans.

---

## Collector options

### SigNoz Cloud — quickest start

1. Sign up at [signoz.io/teams](https://signoz.io/teams).
2. Create a data source and copy the ingestion key.
3. Set the variables above with your region's ingest URL.

### Self-hosted SigNoz

GamePile ships no SigNoz setup of its own — follow the official guides
([Docker](https://signoz.io/docs/install/docker/),
[Kubernetes](https://signoz.io/docs/install/kubernetes/local/)) and point
`OTEL_EXPORTER_OTLP_ENDPOINT` at the collector's OTLP HTTP port (default `4318`).

### Any OTLP collector

Point `OTEL_EXPORTER_OTLP_ENDPOINT` at the HTTP OTLP receiver and drop
`OTEL_EXPORTER_OTLP_HEADERS` if no auth is needed. `http/protobuf` is the most broadly
supported protocol.

---

## Verifying

After setting the variables and restarting, look for:

```
OTel logger initialized { endpoint: "https://..." }
```

Then confirm records arrive in your collector. If nothing shows up:

1. Is the endpoint reachable **from inside the container**? (`docker compose exec web sh`)
2. Are the auth headers exactly right — no stray spaces or quotes?
3. Set `OTEL_LOG_LEVEL=debug` for SDK-level detail.
4. Remember the logs exporter appends `/v1/logs` to the base endpoint — do not include it
   yourself.

---

## What to watch in production

| Signal                            | Where                                  | Means                                          |
| --------------------------------- | -------------------------------------- | ---------------------------------------------- |
| Readiness failures                | `/api/health/ready` returning `503`    | PostgreSQL or Redis is unreachable             |
| Queue depth growing               | Worker status log, every 2 min         | The worker cannot keep up, or is stalled       |
| `SteamRateLimitError` spikes      | Worker logs                            | Lower the rate limit, or go `distributed`      |
| Jobs stuck `ACTIVE`               | `/admin/jobs`                          | A worker died; recovery reclaims after 30 min  |
| `PARTIALLY_COMPLETED` jobs        | `/admin/jobs`, `FailedChildJob`        | Per-item failures, usually delisted apps       |
| Slow query warnings               | Web/worker logs (`PRISMA_LOG_QUERIES`) | Queries over 500 ms                            |
| Rate-limit warnings               | Web logs                               | A client is hammering, or limits are too tight |
| "App settings … serving defaults" | Web logs, readiness body               | The settings store has not loaded              |
| Vault lockout warnings            | Web logs                               | Repeated failed vault unlocks                  |

---

## Related pages

- **[Configuration](Configuration#logging-variables-web--worker)** — every logging variable
- **[Deployment & Operations](Deployment-and-Operations#health-checks)** — probes
- **[Background Jobs](Background-Jobs#observability)** — worker-side signals
- **[Troubleshooting](Troubleshooting)** — reading these signals when something breaks