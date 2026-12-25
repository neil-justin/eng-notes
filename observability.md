# Observability

## Instrument requests

- Validate or generate a correlation ID at the request edge, echo it, and add it to log and trace context before logging.
```ts
app.use((req, res, next) => {
  res.locals.correlationId = req.header("x-correlation-id") ?? randomUUID();
  res.setHeader("x-correlation-id", res.locals.correlationId); next();
});
```
- Emit structured JSON with trace and span IDs and stable field names, not formatted sentences.
```ts
const span = trace.getActiveSpan()?.spanContext();
logger.info({ correlationId: res.locals.correlationId, traceId: span?.traceId, orderId }, "order placed");
```
- Auto-instrument HTTP, database, and runtime.
- Register an exporter only when its endpoint is configured.
```ts
if (process.env.OTEL_EXPORTER_OTLP_ENDPOINT) {
  const sdk = new NodeSDK({ traceExporter: new OTLPTraceExporter(), instrumentations: [getNodeAutoInstrumentations()] });
  sdk.start();
}
```
- Increment business counters only after the write commits.
```ts
await prisma.$transaction(async (tx) => { await tx.order.create({ data: order }); });
ordersCreated.inc({ status: "paid" });
```
- Drop user identifiers from logs until redaction and sampling exist.
```ts
const logger = pino({ redact: ["req.headers.authorization", "user.email"] });
```
- Keep high-cardinality values out of metric labels.
- Add an integration test with distinctive personal values that fails if logs contain a name, email, password, or token.
- Assert one expected log line so the log sink is proven.

## Set SLOs and alerts

- Set SLO targets the host can meet; track the `1 - target` error budget by burn rate.
- Slow risky changes when the error budget runs out.
- Treat an SLA as a legal promise, not an internal target.
- Count only server failures toward availability, and only successful requests under threshold toward latency; exclude health probes.
```promql
sum(rate(http_requests_total{route!="/healthz",status=~"5.."}[5m]))
/ sum(rate(http_requests_total{route!="/healthz"}[5m]))
```
```promql
sum(rate(http_request_duration_seconds_bucket{route!="/healthz",le="0.5",status!~"5.."}[5m]))
/ sum(rate(http_request_duration_seconds_count{route!="/healthz"}[5m]))
```
- Add an external synthetic check when the app cannot see failures before requests arrive.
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
- Alert on burn rate over a duration, not single errors, and route query errors separately.
- Treat missing data as failure on external probes and worker gauges, not idle traffic.
```yaml
noDataState: Alerting
execErrState: Error
```
- Label a rule with an SLO only when that objective exists in the SLO source; otherwise use an SLI label.
- Validate alert config in CI: runbook anchors resolve, services match routes, and rules have expressions and thresholds.
- Keep one idempotent apply script as the only writer of dashboards, alerts, and routing.

## Measure performance

- Pick the measurement tool for the question before measuring.
- Report client-observed response-time percentiles, not averages.
```bash
k6 run --summary-trend-stats "p(95),p(99)" load-test.js
```
- In CI load tests, fix load and seed, and fail on explicit latency and error thresholds.
```js
export const options = { vus: 20, duration: "30s",
  thresholds: { http_req_failed: ["rate<0.01"], http_req_duration: ["p(95)<500"] } };
```
- For microbenchmarks, run before and after on the same machine.
- Warm a sleeping target and verify the full endpoint before claiming a win.
- Confirm traffic is flowing before trusting counters or sampled traces.
```promql
sum(rate(http_requests_total[5m]))
```
- Capture whether work is waiting or burning CPU.

## Route telemetry

- Have the app emit OTLP once; route traces and metrics in the collector to keep it vendor-neutral.
```yaml
receivers: { otlp: { protocols: { grpc: {}, http: {} } } }
exporters: { otlphttp/traces: { endpoint: https://traces.example.com }, prometheus: { endpoint: 0.0.0.0:9464 } }
service:
  pipelines: { traces: { receivers: [otlp], exporters: [otlphttp/traces] }, metrics: { receivers: [otlp], exporters: [prometheus] } }
```
- Check that every signal has a pipeline; a missing pipeline drops the signal silently.
- Use an ephemeral self-hosted stack only for learning or debugging, with no retained data or anonymous admin.
