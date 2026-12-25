# Architecture

## Size before choosing components

- Start with daily active users, daily actions per user, read:write ratio, average payload or row size, retention, and a latency target.
- Divide daily actions by 86,400 for average QPS.
- Plan around three times average for peak.
- Multiply write QPS by row size for storage growth.
- Include the replication factor in that growth.
- Budget database connections as instance count times pool size.
- Compare network throughput with the host link capacity.
- Map the largest number to its standard fix: read QPS to caching, write QPS to queueing or batching, storage growth to partitioning or archiving, fan-out latency to precomputation or parallelism.
- Sharding and extra services come last.
- Decide requirements, numbers, data model, API shape, hot paths, and failure handling in that order.
- Write each choice as number, component, rejected simpler alternative, and reason.
- An added queue, cache, or service with no number behind it is decoration.
- Prefer pull-on-read with cache-aside when reads dominate.
- Write-time fan-out multiplies writes by follower count, so use it only when the numbers force it.

## Choose service boundaries

- Start with a modular monolith and extract a service only for a concrete trigger: release coupling, a scaling hotspot, or a team boundary.
- Keep boundaries by data ownership, not code size.
- When services are split, give each service its own tables.
- Replace in-process transactions with an outbox or saga plus events.
- Avoid synchronous service chains and shared database schemas that recreate a distributed monolith.

## Enforce boundaries in tests

- Encode layer direction as a unit test over source imports: inner layers cannot import outer layers or framework adapters.
- Forbid direct wall-clock reads outside the injected clock module.
- Fail the pull request with a source scan for such reads.
- Keep personal-data field names out of logger templates.
- Fail the pull request with a source scan when a personal-data field appears before it reaches production logs.

## Serve through load balancers

- Use an L4 load balancer for arbitrary TCP with minimal overhead.
- Use an L7 load balancer when routing by path, host, or headers, terminating TLS, or adding cookies.
- Run identical stateless app instances behind the balancer by moving sessions, rate limits, and uploads to shared stores.
- Use sticky sessions only for connection affinity.
- Expect node loss to drop sticky connections.
