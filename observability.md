# Observability

## Instrument requests

- Accept or generate one correlation ID at the request edge, echo it, and keep it in logs and traces.
```ts
app.use((req, res, next) => {
  res.locals.correlationId = req.header("x-correlation-id") ?? randomUUID();
  res.setHeader("x-correlation-id", res.locals.correlationId);
  next();
});
```
- Emit structured Pino events with trace and span IDs instead of formatted log lines.
```ts
const span = trace.getActiveSpan()?.spanContext();
logger.info({ correlationId: res.locals.correlationId, traceId: span?.traceId, orderId }, "order placed");
```
- Count a business event only after the write commits, and keep high-cardinality values out of metric labels.
```ts
await prisma.$transaction(async (tx) => {
  await tx.order.create({ data: order });
});
ordersCreated.inc({ status: "paid" });
```

## Set SLOs and alerts

- Define availability from server errors only, exclude health probes, and alert on error-budget burn over a window rather than single errors.
```promql
sum(rate(http_requests_total{route!="/healthz",status=~"5.."}[5m]))
/
sum(rate(http_requests_total{route!="/healthz"}[5m]))
```
- Set SLO targets the host can meet; track the `1 - target` error budget, slow risky changes when it runs out, and treat an SLA as a legal promise rather than an internal target.
- Use an external synthetic check for sleep, DNS, and TLS failures before a request reaches the app; keep probe frequency below the idle-sleep threshold.
- Keep dashboards, alerts, and routing in version control; route by stable labels, include a runbook link and first checks in every alert, and separate no-data from query errors.

## Measure performance

- Report client-observed percentiles, not averages; server timing or averages hide queueing, network, and tail latency.
```ts
const started = performance.now();
await request(app).get("/orders").set("Authorization", `Bearer ${token}`);
console.log({ elapsedMs: performance.now() - started });
```
- In CI, run load and benchmark gates with fixed load, deterministic seeding, and explicit thresholds.
```bash
npx vitest bench --run
```
- Warm a sleeping target before measuring, confirm traffic is flowing before trusting counters or traces, and verify the full endpoint before claiming a microbenchmark win.

## Route telemetry

- Keep signals separate: the app emits OTLP once, and the collector routes traces and metrics to their backends.
```yaml
receivers:
  otlp:
    protocols: { grpc: {}, http: {} }
exporters:
  otlphttp/traces: { endpoint: https://traces.example.com }
  prometheus: { endpoint: 0.0.0.0:9464 }
service:
  pipelines:
    traces: { receivers: [otlp], exporters: [otlphttp/traces] }
    metrics: { receivers: [otlp], exporters: [prometheus] }
```
- Check that every signal has a pipeline; a missing pipeline drops that signal silently, and an ephemeral self-hosted stack is for debugging, not retention.
