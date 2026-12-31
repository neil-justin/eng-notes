# Observability and monitoring notes

## Observability

- Observability: how well you can work out what a system is doing internally from its external outputs.
- Monitoring tracks known conditions you decided in advance to watch. Observability covers questions you did not predict.
- Telemetry comes from three signal types: metrics, logs, and traces.

## Signals

- Metrics: numbers sampled over time. Cheap to store and query, good for trends and alerts.
- Logs: text records of discrete events. Rich detail, higher storage cost and noisier to search.
- Traces: records of one request's path through services, built from spans.

## Monitoring

- Monitoring watches known conditions and alerts on them. Observability helps diagnose failures that were not anticipated.
- Alert on symptoms users feel (error rate, latency) rather than on every possible cause (CPU high).
