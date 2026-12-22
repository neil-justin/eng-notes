# Observability

## Instrument requests

- At the request edge, validate any incoming correlation ID or generate one, echo it to the caller, and add it to log and trace context before logging.
- Emit structured JSON events with trace and span IDs and stable field names, not formatted sentences.
```json
{"time":"2026-12-23T01:15:00Z","level":"info","message":"order placed","correlationId":"req_01J...","traceId":"4bf92f...","spanId":"00f067...","orderId":"ord_123"}
```
- Increment business counters only after the write commits.
- Auto-instrument HTTP, database, and runtime; register an exporter only when its endpoint is configured.
- Drop user identifiers from logs until redaction and sampling exist; keep high-cardinality values out of metric labels.

## Set SLOs and alerts

- Set SLO targets the host can meet, track the `1 - target` error budget by burn rate, and slow risky changes when it runs out; treat an SLA as a legal promise rather than an internal target.
- Count only server failures toward availability and only successful requests under threshold toward latency; exclude health probes.
- When the app cannot see failures before requests arrive, add an external synthetic check for sleep, DNS, and TLS; keep probe frequency low enough not to keep idle services awake.
- Keep dashboards, alerts, and routing in version control; route by stable labels, leave the default route alone, and include a runbook link and first checks in every alert.
- Alert on burn rate over a duration, not single errors; route no-data and query errors separately.

## Measure performance

- Before measuring, pick the tool for the question: SLO target, full-path load test, single-method microbenchmark, or counters and traces for a failed gate.
- Report client-observed response-time percentiles, not averages; server timing or averages hide queueing, network, and tail latency.
- In CI load tests, fix load and seed, then fail the build on explicit latency and error thresholds.
- For a microbenchmark, run before and after on the same machine, warm a sleeping target first, and verify the full endpoint before claiming a win.
- Before trusting counters or sampled traces, confirm traffic is flowing; capture whether work is waiting or burning CPU.

## Route telemetry

- Have the app emit OTLP once; route traces and metrics to separate backends in the collector so the app stays vendor-neutral.
```yaml
receivers:
  otlp:
    protocols:
      grpc:
      http:

exporters:
  otlphttp/traces:
    endpoint: https://traces.example.com
  prometheus:
    endpoint: 0.0.0.0:9464

service:
  pipelines:
    traces:
      receivers: [otlp]
      exporters: [otlphttp/traces]
    metrics:
      receivers: [otlp]
      exporters: [prometheus]
```
- Check that every signal has a pipeline; a missing pipeline drops that signal silently.
- Use an ephemeral self-hosted stack only for learning or debugging; do not retain data there or expose an anonymous admin.
