# Delivery

## CI/CD artifacts

- Build and push the image only after all test jobs pass; a red test stops the artifact from existing.
- Tag artifacts with commit SHA or digest, not mutable `latest`; deploy by the exact immutable identity.
- Treat the registry as the handoff: CI writes, deployment reads, no laptop in the path.
- Trigger CI on pull requests to main and pushes to main, not every intermediate branch push.
- Required checks plus branch protection make CI a merge gate; green without protection is only a signal.
- An admin bypass is a deliberate hole; close it when more writers appear.
- Cache dependencies and build layers keyed on manifests; a cache miss is slower, never wrong.
- Caches are shared and are not access control; never cache secrets or trust cached contents.

## Deploy & config

- Config comes from environment at runtime, not files baked into the image.
- Startup migrations across instances need a database advisory lock; release it explicitly before returning a pooled connection.
- Readiness gates traffic; health checks gate routing, not full app correctness.
- Cold starts, idle sleep, and scale-to-zero are host contract; count them in latency and throughput claims.
- Record hosting decisions: workload, constraints, chosen and rejected options, current and next-tier cost, and promises refused.
- Free-tier limits fail by time, compute, storage/egress, or resource count; know whether exhaustion suspends service or bills, and check idle sleep.
- Never claim SLA, availability, latency, HA, or compliance not demonstrated.

## Releases

- Rollback redeploys a previously built immutable artifact by tag or digest; never rebuild old source.
- Route traffic to a new instance only after its readiness check passes.
- Graceful drain needs app shutdown timeout shorter than host kill delay; equal or longer kills in-flight responses.
- Announce retirement with `Deprecation` and `Sunset` headers well before removal; headers are notice, not enforcement; keep health probes clean.
- Generate versions and changelogs from commits, but deploy by immutable artifact identity, not the version name.
- Deployed is not visible: approval gates control promotion, feature flags control runtime behavior.
- Environment-scoped secrets must be distinct per environment; one shared repository secret defeats the gate.
- A feature flag needs a kill switch overriding percentage, sticky hash-based cohorts, and the flag name in the hash to decorrelate flags.
- A gate limits blast radius, not correctness; still needs tests and a rollback path.
