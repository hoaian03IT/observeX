# ADR-0001: Instrumentation approach

- **Status:** Accepted
- **Date:** 2026-12-16

## Context

Monitored applications need a way to send telemetry to ObserveX. The MVP covers logs only, but the roadmap adds metrics (phase 4) and traces (phase 5). The choice made now defines the ingestion contract in `apps/ingestion` and `packages/contracts`.

## Options considered

### A. Custom Node.js SDK

- Simple, tailored API and full control over the payload format.
- ObserveX owns and maintains the SDK, and only Node.js applications can use it.
- Metrics and traces would need new custom protocols later.

### B. OpenTelemetry (OTLP)

- Industry standard. Applications in any language can send data with existing SDKs or the OpenTelemetry Collector.
- The same protocol carries logs, metrics, and traces, so later phases add no new ingestion protocol.
- OTLP payloads are more complex to parse and validate, and the learning curve is steeper.

### C. Thin Node.js SDK wrapping OpenTelemetry

- Friendly API for Node users on top of OTLP.
- Two layers to design and maintain before the core pipeline is proven.

## Decision

Use **OpenTelemetry (option B)**. `apps/ingestion` accepts **OTLP/HTTP** logs (`POST /v1/logs`) encoded as **protobuf** (`Content-Type: application/x-protobuf`) and authenticates each request with an ObserveX API key.

Protobuf is chosen over OTLP/JSON because payloads are smaller and faster to encode and decode, which matters on a high-volume ingestion path. OTLP/JSON support may be added later as a debugging convenience.

A convenience SDK (option C) is deferred until the pipeline works end to end.

## Consequences

- Ingestion must parse OTLP log payloads and map them to an internal log record defined in `packages/contracts`.
- Applications can use the standard OpenTelemetry SDKs or the OpenTelemetry Collector, with no ObserveX-specific client required.
- Phases 4 and 5 extend the same endpoint family (`/v1/metrics`, `/v1/traces`) instead of introducing new protocols.
- The API key travels in a request header, with the exact header name to be set in the API contract.
- Ingestion needs protobuf decoding, using the official OTLP `.proto` definitions, with a body parser that accepts raw binary requests.
- Payloads are not human-readable, so manual testing with `curl` needs a protobuf-encoded body. Test helpers or an OpenTelemetry Collector are needed for local development.
- OTLP/JSON is out of the MVP. It may be added later if debugging needs justify it.
