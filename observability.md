# Observability

## Telemetry

- Logs say what happened; metrics say how often and how slow; traces say where time went. Join with one correlation id.
- Validate incoming correlation ids, generate one when absent, echo it to callers, and add it to log context before request logging.
- Emit structured JSON events, not formatted sentences; attach trace and span ids.
- Count business events only after the write commits; pre-commit counters overreport failed work.
- Auto-instrument HTTP, database, and runtime; register exporters only when an endpoint is configured.
- Keep patient or user identifiers out of logs until redaction and sampling exist; keep high-cardinality values out of metric labels.

## SLIs, SLOs, alerting

- SLI is a measured good/total ratio; SLO is its target over a rolling window; SLA is a legal promise with penalties.
- Availability counts server failures only; client errors are a working API; exclude health probes.
- A latency SLI counts successful requests under threshold and excludes errors, so fast failures cannot flatter it.
- Error budget is `1 - target`; burn rate is observed bad rate divided by allowed bad rate; exhausted budget means slow risky changes, fix or roll back.
- Set targets the host can actually meet; an impossible target makes every release a blocker.
- In-app metrics miss requests that never arrive; an external check is needed for sleep, DNS, and TLS failures.
- Keep dashboards, alerts, and routing in version control; apply idempotently.
- Alert on burn rate over a duration, not single errors; treat no-data and query error separately.
- Route by stable labels; leave the default route untouched; put a runbook link and first checks in every alert.
- An external synthetic check catches failures before requests reach the app; frequent probes can keep an idle service awake.

## Performance

- Match the tool to the question: SLO target, load test full path, microbenchmark one method, counters and traces explain a failed gate.
- CI load tests use fixed load, deterministic seeding, and explicit latency/error thresholds that fail the build.
- Run microbenchmarks before and after on the same machine; a fast isolated method does not prove the endpoint is fast.
- Counters and sampled traces are meaningless without traffic during capture; check whether work is waiting or burning CPU.
- Warm a sleeping target before measuring; cold start is a host property, and a CI runner is a regression check, not a capacity plan.

## OTLP collector

- App emits OTLP once; collector routes traces and metrics to separate backends, keeping the app vendor-neutral.
- Collector config is receivers + exporters + pipelines; a missing pipeline silently drops a signal.
- Preserve resource attributes as labels for queries; missing series can yield `NaN`.
- A self-hosted ephemeral stack is for learning or debugging, not retention; never expose anonymous admin.
