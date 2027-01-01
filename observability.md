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

## Alerting

- **SLI:** measured health signal, such as success rate or latency.
- **SLO:** target for an SLI over a window, such as 99.9% over 30 days.
- **Error budget:** 100% minus SLO. Burn it fast and you pause risky changes.
- Alert on user-visible symptoms: error rate, latency. Put cause metrics such as high CPU on dashboards.

## Tracing

- **Span:** one timed operation with start, duration, status, and attributes.
- **Trace:** tree of spans for one request, linked by parent span ID.
- **Context propagation:** pass trace ID and span ID in headers or message metadata.
- A trace shows the slow or failing hop. Span attributes and events show details of that hop.

## Logs

- **Structured logs:** one JSON object per line, key-value fields. Tools can filter and group by field.
- Include trace ID and span ID to jump between logs and traces.
- **Levels:** DEBUG development, INFO normal, WARN recoverable, ERROR needs attention.
- Never log secrets, tokens, passwords, or personal data. Redact at source.
