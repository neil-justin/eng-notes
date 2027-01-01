# Observability / Monitoring notes

## Signals

- Three telemetry signals: metrics, logs, traces.
- Metrics: numbers over time. Cheap to store and query, good for alerts and dashboards.
- Logs: timestamped records of individual events. Detailed, expensive to store and search at high volume.
- Traces: path of one request through services, made of spans.
