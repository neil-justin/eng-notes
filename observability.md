# Observability / Monitoring notes

## Core concepts

- Observability: ability to work out a system's internal state from its external outputs.
- Monitoring: watching known conditions and alerting when they cross thresholds. Good for anticipated failures; observability helps answer questions you did not predict.
- Telemetry: the data a system emits for monitoring and debugging.

## Signals

- Three main telemetry signals: metrics, logs, traces.
- Metrics: numeric samples over time, pre-aggregated. Cheap to store and query, good for alerts, dashboards, and trends.
- Logs: timestamped records of discrete events. Detailed, expensive to store and search at high volume.
- Traces: path of one request across services, built from spans.
- Choose by question: metrics for "is error rate rising", logs for "what happened in this event", traces for "where did this request spend time".

## Metrics

- Counter: total that only increases, e.g. requests total. Query its rate or increase over a window; a restart resets it.
- Gauge: current value that goes up and down, e.g. memory in use, queue depth.
- Histogram: counts observations in buckets, e.g. request duration. Compute percentiles from the buckets.
- Cardinality: number of unique label combinations. Every new combination is a new time series, so labels like user ID or request ID explode storage and cost. Keep high-cardinality values in logs or traces.
- Aggregating averages of averages is wrong; compute from raw counts. Percentiles from separate instances cannot be combined by averaging.
- Metric names and labels should stay low and bounded: service, method, route, status code class.

## Monitoring and alerting

- SLI: a measured signal of service health, e.g. success rate, latency, throughput.
- SLO: target for an SLI over a window, e.g. 99.9% of requests succeed in 30 days.
- Error budget: allowed failure from the SLO (100% minus SLO). Spending it fast means pause risky changes and fix reliability.
- Alert on symptoms users feel, such as error rate or latency. Cause metrics like high CPU belong on dashboards.
- Every page should be urgent and actionable. Noisy non-actionable alerts cause alert fatigue, so responders start ignoring pages.
- Burn-rate alerts compare error budget spend over windows and catch both fast and slow failures.
- Dashboards start with SLIs and error budget, then drill into service and instance detail.

## Tracing

- Span: one timed operation, such as an HTTP call or DB query, with start time, duration, status, and attributes.
- Trace: a tree of spans for one request, linked by parent span ID.
- Context propagation: pass trace ID and span ID in request headers or message metadata so each service appends to the same trace.
- Sampling keeps a subset of traces to control cost. Head sampling decides at request start; tail sampling decides after the trace finishes, so errors and slow traces can be kept.
- A trace shows which hop is slow or failing; span attributes and events show details of that hop.

## Logs

- Structured logs use key-value fields, usually one JSON object per line, so tools can filter and group by field.
- Include trace ID and span ID in log lines to jump between traces and logs for the same request.
- Log levels: DEBUG is for development, INFO for normal events, WARN for recoverable issues, ERROR for failures needing attention.
- Never log secrets, tokens, passwords, or personal data; redact at the source.

## Debugging with telemetry

- Start from the symptom on an alert or dashboard, state a hypothesis, then query one signal to confirm or reject it before narrowing further.
- Metrics show when and how much; traces narrow to the service or hop; logs show the exact event and error.
- Exemplars attach a sample trace ID to a metric bucket, linking a latency spike to a real request.
- Control cost through log volume, trace sampling, metric cardinality, and retention. Keep detailed data for the signals that answer real questions.
