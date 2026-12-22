# Observability

## Telemetry

- Use one correlation ID across logs, metrics, and traces; validate incoming IDs, generate missing ones, echo them to callers, and log them from the start of the request.
- Emit structured JSON events with trace and span IDs, not formatted sentences.
- Count business events only after the write commits.
- Auto-instrument HTTP, database, and runtime; register an exporter only when its endpoint is configured.
- Keep user identifiers out of logs until redaction and sampling exist; keep high-cardinality values out of metric labels.

## SLIs, SLOs, alerting

- Set SLOs the host can meet; track the `1 - target` error budget by burn rate and slow risky changes when it runs out. Treat an SLA as a legal promise, not an internal target.
- Count only server failures toward availability and only successful requests under threshold toward latency; exclude health probes.
- Use an external synthetic check for sleep, DNS, and TLS failures that never reach the app; frequent probes can keep an idle service awake.
- Keep dashboards, alerts, and routing in version control; route by stable labels, leave the default route alone, and put a runbook link and first checks in every alert.
- Alert on burn rate over a duration, not single errors; treat no-data and query errors separately.

## Performance

- Match the tool to the question: SLO target, load test full path, microbenchmark one method, or counters and traces to explain a failed gate.
- Report response-time percentiles, not averages; averages hide tail latency, and a fan-out call inherits the slow tail of every dependency.
- Measure response time at the client, including queueing and network, not only server processing time.
- CI load tests use fixed load, deterministic seeding, and explicit latency and error thresholds that fail the build.
- Run microbenchmarks before and after on the same machine, and warm a sleeping target first; a fast isolated method does not prove the endpoint is fast.
- Check that traffic is flowing before trusting counters or sampled traces; capture whether work is waiting or burning CPU.

## OTLP collector

- Have the app emit OTLP once; the collector routes traces and metrics to separate backends and keeps the app vendor-neutral.
- A collector config is receivers, exporters, and pipelines; a missing pipeline drops that signal silently.
- Use a self-hosted ephemeral stack for learning or debugging, not retention, and never expose an anonymous admin.
