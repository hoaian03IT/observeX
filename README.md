# ObserveX

A lightweight observability platform for collecting, storing, searching, and alerting on telemetry from multiple projects and environments.

**Status:** Phase 0 (planning). The folders below are placeholders; there is no application code yet.

See the [project overview](observability_monitoring_project_overview.md) for the vision, full roadmap, and engineering concerns.

## Architecture

```text
Monitored apps / servers
          |
OpenTelemetry SDK / Collector
          |
   apps/ingestion
          |
    Redis Streams
          |
     apps/worker
          |
Loki / Prometheus / Tempo
          |
       apps/api ------ PostgreSQL (platform metadata)
          |
       apps/web
```

- **Management plane:** users, organizations, projects, environments, services, API keys, and alert rules.
- **Data plane:** telemetry collection, ingestion, processing, storage, and querying.

## Repository structure

```text
observeX/
├── apps/
│   ├── web/
│   ├── api/
│   ├── ingestion/
│   └── worker/
├── packages/
│   ├── contracts/
│   ├── database/
│   └── config/
├── infra/
│   ├── docker/
│   ├── otel-collector/
│   ├── loki/
│   ├── prometheus/
│   └── tempo/
├── tests/
│   └── load/
└── docs/
    ├── requirements/
    ├── architecture/
    ├── database/
    ├── contracts/
    └── adr/
```

### `apps/`: deployable services

| Folder | Technology | Responsibility |
|---|---|---|
| `web` | Next.js | Dashboard: project management, log explorer, metrics, alerts |
| `api` | NestJS | Authentication, platform metadata, and telemetry queries |
| `ingestion` | NestJS | Validates API keys, accepts telemetry, and writes it to Redis Streams |
| `worker` | NestJS | Consumes streams, writes to telemetry storage, evaluates alerts, and sends notifications |

### `packages/`: shared code

| Folder | Responsibility |
|---|---|
| `contracts` | Telemetry schemas and API types shared by the apps |
| `database` | PostgreSQL schema, migrations, and client |
| `config` | Shared lint, TypeScript, and environment configuration |

### `infra/`: local infrastructure

| Folder | Responsibility |
|---|---|
| `docker` | Docker Compose files for the local environment |
| `otel-collector` | OpenTelemetry Collector configuration |
| `loki` | Log storage configuration |
| `prometheus` | Metrics storage configuration |
| `tempo` | Trace storage configuration |

These backends run from their official images, so their source code is not kept here.

### `tests/`: cross-service tests

| Folder | Responsibility |
|---|---|
| `load` | Grafana k6 load tests |

Unit and integration tests belong with the app or package they cover.

### `docs/`: planning and design

| Folder | Contents |
|---|---|
| `requirements` | Product requirements and MVP scope |
| `architecture` | C4, component, and sequence diagrams |
| `database` | Entity relationship diagram for platform metadata |
| `contracts` | Written telemetry schema and API specifications |
| `adr` | Architecture Decision Records |

## Conventions

- Apps may import from `packages/`. Apps must not import from each other, and packages must not import from apps.
- Shared telemetry types are defined once, in `packages/contracts`.
- PostgreSQL stores platform metadata only. Logs, metrics, and traces go to their dedicated backends.
- Each `.gitkeep` file keeps an empty folder in version control. Delete it once the folder has real content.

## MVP scope

- User authentication
- Project and service registration
- API key management
- Node.js logging SDK or OpenTelemetry integration
- Log ingestion endpoint with asynchronous processing
- Loki storage, log search, and filtering
- Basic error-rate metrics
- Basic alert rules and email notifications

## Open decisions

Record each outcome in `docs/adr/`.

1. **Instrumentation:** build a custom Node.js SDK, or a thin wrapper around OpenTelemetry.
2. **Metrics ingestion:** how workers push metrics to Prometheus, which scrapes by default.
3. **Tenant isolation:** how to separate tenants in metrics, since Prometheus has no built-in multi-tenancy.
4. **MVP alerting:** which parts of the metrics and alerting phases move forward into the MVP.
