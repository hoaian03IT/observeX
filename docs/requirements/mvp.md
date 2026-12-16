# MVP Requirements

**Status:** Draft, pending review

**Source:** [Project overview](../../observability_monitoring_project_overview.md), section 6

## 1. Goal

A developer can register a Node.js service, send its logs to ObserveX, search them, and receive an email when the service's error rate is too high.

The MVP proves the full pipeline from application to alert. It is not meant to cover every type of telemetry.

## 2. Users

| Role | Needs |
|---|---|
| Owner | Manage the organization, its members, projects, services, API keys, and alert rules |
| Member | Search logs, view error rates, and view alert rules and their state |

A user can belong to more than one organization.

## 3. Assumptions

These are proposals until an Architecture Decision Record (ADR) confirms them.

| Topic | Assumption |
|---|---|
| Instrumentation | A thin Node.js wrapper around OpenTelemetry, sending OTLP over HTTP |
| Error rate | Calculated from logs stored in Loki, so the MVP does not need Prometheus |
| Tenant isolation | One Loki tenant per organization, set by the server and never by the client |
| Alerting | Error-rate threshold rules with email notifications only |

## 4. Functional requirements

### 4.1 Authentication and organizations

- **AUTH-1:** A user can sign up, sign in, and sign out with an email address and password.
- **AUTH-2:** A user can reset a forgotten password by email.
- **AUTH-3:** Signing up creates an organization with that user as its owner.
- **AUTH-4:** An owner can invite members by email and remove them.
- **AUTH-5:** Every management and query request is checked against the user's organization and role.

### 4.2 Projects, environments, and services

- **PROJ-1:** An owner can create, rename, and delete projects.
- **PROJ-2:** A new project starts with `development`, `staging`, and `production` environments. An owner can add or remove environments.
- **PROJ-3:** An owner can register, rename, and delete services in a project.

### 4.3 API keys

- **KEY-1:** An owner can create an API key for one service in one environment.
- **KEY-2:** The full key is shown once, at creation. Only a hash and a short identifying prefix are stored.
- **KEY-3:** An owner can see each key's prefix, creation date, and last-used date.
- **KEY-4:** An owner can revoke a key. Ingestion rejects it within 60 seconds.

### 4.4 Log ingestion

- **ING-1:** The gateway accepts OTLP logs over HTTP, authenticated with an API key.
- **ING-2:** The organization, project, environment, and service come from the API key. Conflicting values in the payload are overwritten.
- **ING-3:** The gateway confirms a request only after the logs are written to Redis Streams.
- **ING-4:** Invalid keys, malformed payloads, oversized requests, and exceeded rate limits each return a distinct error status.
- **ING-5:** When the queue reaches its limit, the gateway returns a retryable error instead of silently dropping logs.

### 4.5 Node.js package

- **SDK-1:** A service can start sending logs with an API key, an endpoint, and one initialization call.
- **SDK-2:** Logs are batched and sent in the background. Failed sends are retried with increasing delays.
- **SDK-3:** A failure in the package or in ObserveX never crashes the host application.
- **SDK-4:** The in-memory buffer has a fixed limit. Logs dropped at that limit are counted and reported.
- **SDK-5:** Buffered logs are flushed on graceful shutdown.

### 4.6 Processing and storage

- **PROC-1:** Workers read batches from Redis Streams and write them to Loki.
- **PROC-2:** Delivery is at least once. A batch is acknowledged only after Loki accepts it.
- **PROC-3:** Batches left unacknowledged by a failed worker are picked up by another worker.
- **PROC-4:** Batches that keep failing move to a dead-letter stream for inspection.
- **PROC-5:** Only low-cardinality fields become Loki labels: project, environment, service, and severity. Values such as user IDs and request IDs do not.

### 4.7 Log search

- **LOG-1:** A user can filter logs by project, environment, service, severity, and time range.
- **LOG-2:** A user can search for text within log messages.
- **LOG-3:** Results are paginated, newest first.
- **LOG-4:** A user can open a log entry to see all of its attributes.
- **LOG-5:** A user can only see logs that belong to their organization.

### 4.8 Error rate

- **MET-1:** A user can view a service's error rate over a selected time range.
- **MET-2:** Error rate is the number of logs with severity `ERROR` or higher, divided by all logs, over the same period.
- **MET-3:** A period with no logs shows "no data", not 0%.

This measures log records, not failed requests. Request-based error rates arrive with the Metrics and APM phase.

### 4.9 Alerts

- **ALT-1:** An owner can create, edit, disable, and delete error-rate rules for a service in an environment.
- **ALT-2:** A rule has a threshold, an evaluation window, a minimum log count, and one or more email recipients.
- **ALT-3:** Enabled rules are evaluated every minute.
- **ALT-4:** An email is sent when a rule starts firing and when it recovers. No repeat emails are sent in between.
- **ALT-5:** A rule with too few logs in its window reports "no data" and keeps its current firing state.
- **ALT-6:** A user can see each rule's current state and when it last changed.

## 5. Non-functional targets

These numbers are initial proposals. Confirm or revise them after the first load test.

| Area | Target |
|---|---|
| Sustained ingestion | 1,000 log records per second on one local deployment |
| Gateway response time | p95 below 200 ms |
| Time until a log is searchable | p95 below 10 seconds |
| Log search response time | p95 below 2 seconds for a 24-hour range |
| Maximum request size | 1 MB |
| Log retention | 7 days |

### Security

- Passwords are stored with a password-hashing algorithm such as Argon2id.
- API keys and passwords never appear in ObserveX's own logs.
- Deployments outside local development use TLS.
- Automated tests check that one organization cannot read or write another's data.

### Reliability

- Restarting a worker does not lose acknowledged logs.
- If Loki is unavailable, logs stay queued until it recovers or the queue limit is reached.
- Redis persistence is enabled. The persistence ADR must state how much data a Redis crash can lose.
- Each service exposes health checks and reports queue depth, failures, and processing delay.

## 6. Out of scope

- Infrastructure and application performance metrics
- Distributed tracing and log/trace correlation
- Incident management and AI analysis
- Notification channels other than email
- Anomaly detection
- SDKs for languages other than Node.js
- Single sign-on, billing, and custom roles
- Live log tailing, saved searches, and custom dashboards
- Per-project retention settings
- Kubernetes and multi-region deployment

## 7. Acceptance criteria

The MVP is complete when all of these pass on a fresh Docker Compose environment:

1. A new user signs up, creates a project and service, and generates an API key.
2. A sample Node.js application sends logs that appear in search within 10 seconds.
3. Filters and text search return the matching logs.
4. A user in a second organization cannot access those logs.
5. A revoked API key is rejected within 60 seconds.
6. Raising the sample application's error rate sends one firing email. Returning to normal sends one recovery email.
7. Stopping and restarting a worker during ingestion loses no acknowledged logs.
8. A k6 test meets the ingestion targets in section 5.

## 8. Open questions

1. Will the MVP be used only by its developers, or by outside users as well? Outside users raise the bar for security, data deletion, and hosting.
2. Is seven days of retention enough?
3. Which email provider will be used outside local development?
4. Should deleting a project remove its stored logs immediately, or let them expire?
