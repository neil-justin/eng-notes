# Observability and monitoring

> **In short:** monitoring alerts on known conditions. Observability answers questions you did not predict, using metrics, logs, and traces.

## Core distinction

- **Monitoring:** predefined thresholds and known failure modes.
- **Observability:** infer internal state from external outputs.
- **Telemetry:** all emitted data. Signals: metrics, logs, traces.

## Signals

| Signal | What it is | Best for | Cost |
| --- | --- | --- | --- |
| Metrics | Numeric samples over time | Trends, dashboards, alerts | Low |
| Logs | Timestamped event records | Exact event details | High at volume |
| Traces | Request path across services, built from spans | Finding slow or failing hop | Medium |

## Metrics

- **Counter:** only increases. Query rate or increase; resets on restart.
- **Gauge:** current value, goes up and down. Example: memory in use.
- **Histogram:** observations in buckets. Percentiles come from buckets.
- **Cardinality:** unique label combinations. Each new combination is a new time series.
- High-cardinality labels such as user ID or request ID explode storage and cost. Keep them in logs or traces.
- Keep labels low and bounded: service, method, route, status code class.
- Never average percentiles or averages of averages. Compute from raw counts.

## Alerting

- **SLI:** measured health signal, such as success rate or latency.
- **SLO:** target for an SLI over a window, such as 99.9% over 30 days.
- **Error budget:** 100% minus SLO. Burn it fast and you pause risky changes.
- Alert on user-visible symptoms: error rate, latency. Put cause metrics such as high CPU on dashboards.
- Every page must be urgent and actionable. Noisy pages cause alert fatigue.
- Burn-rate alerts compare budget spend over windows and catch fast and slow failures.
- Dashboards start with SLIs and error budget, then drill into service and instance detail.

## Tracing

- **Span:** one timed operation with start, duration, status, and attributes.
- **Trace:** tree of spans for one request, linked by parent span ID.
- **Context propagation:** pass trace ID and span ID in headers or message metadata.
- Head sampling decides at request start. Tail sampling decides after the trace ends, so slow or failed traces can be kept.
- A trace shows the slow or failing hop. Span attributes and events show details of that hop.

## Logs

- **Structured logs:** one JSON object per line, key-value fields. Tools can filter and group by field.
- Include trace ID and span ID to jump between logs and traces.
- **Levels:** DEBUG development, INFO normal, WARN recoverable, ERROR needs attention.
- Never log secrets, tokens, passwords, or personal data. Redact at source.

## Debugging

- Start from the symptom. State a hypothesis. Query one signal to confirm or reject it, then narrow.
- Metrics show when and how much. Traces narrow the hop. Logs show the exact event.
- Exemplars link a metric bucket to a sample trace.
- Control cost with log volume, trace sampling, metric cardinality, and retention.
