# Observability / Monitoring notes

## Signals

- Three telemetry signals: metrics, logs, traces.
- Metrics: numbers over time, pre-aggregated when recorded. Cheap to store and query, good for alerts and dashboards.
- Alerting on metrics reads small aggregates (e.g. error count / total). Alerting on logs means scanning many individual events, which is slower and costlier.
- Logs: timestamped records of individual events. Detailed, expensive to store and search at high volume.
- Traces: path of one request through services, made of spans.
