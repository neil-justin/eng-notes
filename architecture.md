# Architecture

## Choose service boundaries

- Start with a modular monolith and extract a service only for a concrete trigger: release coupling, a scaling hotspot, or a team boundary; keep boundaries by data ownership, not code size.
- When services are split, give each service its own tables and replace in-process transactions with an outbox or saga plus events; avoid synchronous service chains and shared database schemas that recreate a distributed monolith.
