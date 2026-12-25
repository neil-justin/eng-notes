# Architecture

## Size before choosing components

- Start with daily active users, actions per user, read:write ratio, payload or row size, retention, and a latency target.
- Turn daily actions into average QPS, then plan peak at about three times average.
- Derive storage growth, connection count, and bandwidth from those numbers.
- Match reads to caching and writes to queueing or batching.
- Match storage growth to partitioning or archiving, and fan-out latency to precomputation or parallelism.
- Sharding and extra services come last.
- An added queue, cache, or service with no number behind it is decoration.
- Prefer cache-aside reads when reads dominate.
- Write-time fan-out multiplies writes by follower count; use it only when the numbers force it.
- Decide requirements, numbers, data model, API shape, hot paths, and failures in that order.
- Record each choice as number, component, rejected simpler alternative, and reason.

## Choose service boundaries

- Start with a modular monolith; extract a service only for release coupling, a scaling hotspot, or a team boundary.
- Split by data ownership, not code size.
- Give each service its own tables.
- Replace cross-service transactions with an outbox or saga plus events.
- Avoid synchronous service chains and shared database schemas that recreate a distributed monolith.

## Enforce boundaries in tests

- Encode layer direction, injected-clock use, and personal-data log fields as source-scan tests that fail the pull request.

## Serve through load balancers

- Use L4 for arbitrary TCP; use L7 for routing by path, host, or headers, TLS termination, or cookies.
- Run identical stateless instances and move sessions, rate limits, and uploads to shared stores.
- Use sticky sessions only for connection affinity; expect node loss to drop them.
