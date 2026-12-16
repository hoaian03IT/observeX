# ADR-0002: Tenant isolation

- **Status:** Accepted
- **Date:** 2026-12-16

## Context

One ObserveX installation serves many organizations. An organization must never read another organization's telemetry. PostgreSQL metadata is isolated by `organization_id` in queries. Telemetry backends need their own isolation:

- Loki supports multi-tenancy natively through the `X-Scope-OrgID` header, when `auth_enabled: true`.
- Prometheus has no built-in multi-tenancy.

Loki trusts the `X-Scope-OrgID` header completely, so it must never come from a client.

## Options considered (logs)

### A. One Loki tenant per organization

- Isolation is enforced by Loki. A missing filter in our query code cannot return another tenant's data.
- Cross-tenant queries are disabled by default.
- Requires `auth_enabled: true` and a custom Loki config in `infra/loki/`.

### B. One shared Loki tenant, with `org_id` as a label

- Simpler configuration.
- Isolation depends on every query adding the `org_id` filter, so a single missed filter leaks data.
- A per-organization label adds label cardinality, which Loki handles poorly at scale.

## Decision

- **Logs:** use **one Loki tenant per organization (option A)**. The tenant ID is the organization's ID. `project`, `environment`, and `service` are Loki labels.
- **Tenant ID source:** `apps/ingestion` derives it from the validated API key, and `apps/api` derives it from the authenticated session. Clients never send `X-Scope-OrgID`. Only these two backends set it on requests to Loki.
- **MVP error-rate metrics:** compute them from logs with LogQL, so they inherit Loki's isolation.
- **Infrastructure metrics (Prometheus):** decision deferred to phase 4. A new ADR will cover it.

## Consequences

- Loki runs with `auth_enabled: true` and a config under `infra/loki/`. Local tools such as `curl` must send `X-Scope-OrgID` explicitly.
- Every API key maps to exactly one organization, so the key lookup yields the tenant ID.
- Per-tenant limits (rate, retention, streams) can be configured in Loki later.
- The ingestion path carries the tenant ID through Redis Streams so `worker` writes to the correct tenant.
- Prometheus metrics have no isolation story until the phase 4 ADR is accepted. Nothing in the MVP stores data there.
