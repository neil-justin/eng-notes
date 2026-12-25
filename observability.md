# Observability

## Instrument requests

- At the request edge, validate any incoming correlation ID or generate one, echo it to the caller, and add it to log and trace context before logging.
```ts
app.use((req, res, next) => {
  res.locals.correlationId = req.header("x-correlation-id") ?? randomUUID();
  res.setHeader("x-correlation-id", res.locals.correlationId); next();
});
```
- Emit structured JSON events with trace and span IDs and stable field names, not formatted sentences.
```ts
const span = trace.getActiveSpan()?.spanContext();
logger.info({ correlationId: res.locals.correlationId, traceId: span?.traceId, orderId }, "order placed");
```
- Increment business counters only after the write commits.
```ts
await prisma.$transaction(async (tx) => { await tx.order.create({ data: order }); });
ordersCreated.inc({ status: "paid" });
```
- Auto-instrument HTTP, database, and runtime.
- Register an exporter only when its endpoint is configured.
```ts
if (process.env.OTEL_EXPORTER_OTLP_ENDPOINT) {
  const sdk = new NodeSDK({ traceExporter: new OTLPTraceExporter(), instrumentations: [getNodeAutoInstrumentations()] });
  sdk.start();
}
```
- Drop user identifiers from logs until redaction and sampling exist.
```ts
const logger = pino({ redact: ["req.headers.authorization", "user.email"] });
```
- Keep high-cardinality values out of metric labels.
- Add an integration test that exercises a request with distinctive personal values and fails if captured logs contain a name, email, password, or token.
- Assert one expected log line in that test so the log sink is proven.

## Set SLOs and alerts

- Set SLO targets the host can meet.
- Track the `1 - target` error budget by burn rate and slow risky changes when it runs out.
- Treat an SLA as a legal promise, not an internal target.
- Count only server failures toward availability.
```promql
sum(rate(http_requests_total{route!="/healthz",status=~"5.."}[5m]))
/ sum(rate(http_requests_total{route!="/healthz"}[5m]))
```
- Count only successful requests under threshold toward latency.
```promql
sum(rate(http_request_duration_seconds_bucket{route!="/healthz",le="0.5",status!~"5.."}[5m]))
/ sum(rate(http_request_duration_seconds_count{route!="/healthz"}[5m]))
```
- Exclude health probes from availability and latency.
- When the app cannot see failures before requests arrive, add an external synthetic check for sleep, DNS, and TLS.
```bash
curl -fsS --max-time 5 https://api.example.com/healthz >/dev/null
```
- Keep synthetic probe frequency low enough not to keep idle services awake.
- Keep dashboards, alerts, and routing in version control.
- Route alerts by stable labels and leave the default route alone.
```yaml
route:
  receiver: default
  routes: [{ matchers: [severity="critical"], receiver: pager }]
```
- Include a runbook link and first checks in every alert.
- Alert on burn rate over a duration, not single errors.
- Route query errors separately.
- Treat missing data as failure on external probes and worker gauges, not idle traffic.
```yaml
noDataState: Alerting
execErrState: Error
```
- Label a rule with an SLO only when that objective exists in the SLO source.
- Use an SLI label for probes and indicators without a target.
- Validate alert config in CI before apply: every runbook URL must resolve to a checked-in heading anchor, every rule's service must match a notification route, and every rule needs an expression and threshold.
- Keep one idempotent apply script as the only writer of dashboards, alerts, and routing.
- Prune rules removed from source only inside the folder that script manages; leave rules owned in other folders untouched.

## Measure performance

- Before measuring, pick the tool for the question: SLO target, full-path load test, single-method microbenchmark, or counters and traces for a failed gate.
- Report client-observed response-time percentiles, not averages; server timing or averages hide queueing, network, and tail latency.
```bash
k6 run --summary-trend-stats "p(95),p(99)" load-test.js
```
- In CI load tests, fix load and seed.
- Fail the build on explicit latency and error thresholds.
```js
export const options = { vus: 20, duration: "30s",
  thresholds: { http_req_failed: ["rate<0.01"], http_req_duration: ["p(95)<500"] } };
```
- For a microbenchmark, run before and after on the same machine.
- Warm a sleeping target before measuring it.
- Verify the full endpoint before claiming a benchmark win.
- Before trusting counters or sampled traces, confirm traffic is flowing.
```promql
sum(rate(http_requests_total[5m]))
```
- Capture whether work is waiting or burning CPU.

## Route telemetry

- Have the app emit OTLP once.
- Route traces and metrics to separate backends in the collector so the app stays vendor-neutral.
```yaml
receivers: { otlp: { protocols: { grpc: {}, http: {} } } }
exporters: { otlphttp/traces: { endpoint: https://traces.example.com }, prometheus: { endpoint: 0.0.0.0:9464 } }
service:
  pipelines: { traces: { receivers: [otlp], exporters: [otlphttp/traces] }, metrics: { receivers: [otlp], exporters: [prometheus] } }
```
- Check that every signal has a pipeline; a missing pipeline drops that signal silently.
- Use an ephemeral self-hosted stack only for learning or debugging.
- Do not retain data in that stack.
- Do not expose an anonymous admin on it.
