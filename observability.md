# Observability

## Instrument requests

- At the request edge, validate any incoming correlation ID or generate one, echo it to the caller, and add it to log and trace context before logging.
```text
on request:
  correlation_id ← valid incoming correlation id or new id
  echo correlation_id in response header
  attach to log and trace context before logging
```
- Emit structured JSON events with trace and span IDs and stable field names, not formatted sentences.
```text
log event:
  fields = correlation_id, trace_id, span_id, stable event name
  emit JSON; never formatted sentence
```
- Increment business counters only after the write commits.
```text
on business write:
  commit transaction
  then increment counter
```
- Auto-instrument HTTP, database, and runtime; register an exporter only when its endpoint is configured.
```text
instrument HTTP, database, runtime automatically
if exporter endpoint configured: register exporter
else: do not register
```
- Drop user identifiers from logs until redaction and sampling exist; keep high-cardinality values out of metric labels.
```text
log fields:
  until redaction and sampling exist: drop user identifiers
metric labels:
  never include high-cardinality values
```

## Set SLOs and alerts

- Set SLO targets the host can meet, track the `1 - target` error budget by burn rate, and slow risky changes when it runs out; treat an SLA as a legal promise rather than an internal target.
```text
set SLO target ≤ demonstrated capability
error_budget = 1 - target
track burn rate; when budget exhausted: slow risky changes
treat SLA as legal promise, not internal target
```
- Count only server failures toward availability and only successful requests under threshold toward latency; exclude health probes.
```text
availability = server failures / valid requests
latency = successful requests under threshold / valid requests
exclude health probes from both
```
- When the app cannot see failures before requests arrive, add an external synthetic check for sleep, DNS, and TLS; keep probe frequency low enough not to keep idle services awake.
```text
external synthetic probe:
  check DNS, TLS, and sleep/wake path periodically
  keep frequency low enough not to keep idle service awake
```
- Keep dashboards, alerts, and routing in version control; route by stable labels, leave the default route alone, and include a runbook link and first checks in every alert.
```text
alert config in version control:
  route by stable labels
  never alter default route
  every alert includes runbook link and first checks
```
- Alert on burn rate over a duration, not single errors; route no-data and query errors separately.
```text
alert rule = burn rate over duration, not single error
route no-data and query errors separately
```

## Measure performance

- Before measuring, pick the tool for the question: SLO target, full-path load test, single-method microbenchmark, or counters and traces for a failed gate.
```text
pick measurement tool:
  SLO target → SLO metrics
  full path → load test
  single method → microbenchmark
  failed gate → counters and traces
```
- Report client-observed response-time percentiles, not averages; server timing or averages hide queueing, network, and tail latency.
```text
report client-observed response-time percentiles
never report only averages or server timing
```
- In CI load tests, fix load and seed, then fail the build on explicit latency and error thresholds.
```text
ci load test:
  fix load and seed
  fail build if latency or error rate exceeds threshold
```
- For a microbenchmark, run before and after on the same machine, warm a sleeping target first, and verify the full endpoint before claiming a win.
```text
microbenchmark:
  same machine, before and after
  warm sleeping target first
  verify full endpoint before claiming win
```
- Before trusting counters or sampled traces, confirm traffic is flowing; capture whether work is waiting or burning CPU.
```text
before trusting counters or traces:
  confirm traffic is flowing
  capture whether work is waiting or burning CPU
```

## Route telemetry

- Have the app emit OTLP once; route traces and metrics to separate backends in the collector so the app stays vendor-neutral.
```text
app → OTLP → collector
collector routes traces to trace backend and metrics to metric backend
app stays vendor-neutral
```
- Check that every signal has a pipeline; a missing pipeline drops that signal silently.
```text
for each signal: assert collector pipeline exists
missing pipeline drops that signal silently
```
- Use an ephemeral self-hosted stack only for learning or debugging; do not retain data there or expose an anonymous admin.
```text
self-hosted stack for learning or debugging only:
  ephemeral, no retained data
  never expose anonymous admin
```
