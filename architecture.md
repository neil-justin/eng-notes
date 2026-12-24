# Architecture

## Choose service boundaries

- Start with a modular monolith and extract a service only for a concrete trigger: release coupling, a scaling hotspot, or a team boundary; keep boundaries by data ownership, not code size.
- When services are split, give each service its own tables and replace in-process transactions with an outbox or saga plus events; avoid synchronous service chains and shared database schemas that recreate a distributed monolith.

## Serve through load balancers

- Use an L4 load balancer for arbitrary TCP with minimal overhead; use an L7 load balancer when routing by path, host, or headers, terminating TLS, or adding cookies.
- Run identical stateless app instances behind the balancer by moving sessions, rate limits, and uploads to shared stores; use sticky sessions only for connection affinity, and expect node loss to drop those connections.
