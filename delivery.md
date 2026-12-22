# Delivery

## CI/CD artifacts

- Build and push the image only after all test jobs pass; a failing test stops the artifact from existing.
- Tag artifacts with the commit SHA or digest, not mutable `latest`, and deploy by that immutable identity.
- Treat the registry as the handoff: CI writes, deployment reads, no laptop in the path.
- Trigger CI on pull requests to main and pushes to main; require checks and branch protection as the merge gate, and close admin bypass as more writers arrive.
- Base dependency and build cache keys on manifests; a cache miss costs time, never correctness. Never cache secrets or trust cached contents as access control.

## Deploy & config

- Read config from the environment at runtime, not from files baked into the image.
- Serialize startup migrations across instances with a database advisory lock, and release it before returning the connection to the pool.
- Gate traffic on readiness checks; health checks decide routing, not full application correctness.
- Include cold starts, idle sleep, and scale-to-zero when claiming latency or throughput; they are part of the host contract.
- Record hosting decisions: workload, constraints, chosen and rejected options, cost, refused promises; never claim SLA, availability, latency, HA, or compliance you have not demonstrated.
- Know which free-tier limit fails first (time, compute, storage or egress, resource count), whether exhaustion suspends service or starts billing, and whether idle sleep applies.

## Releases

- Roll back by redeploying a previously built artifact by tag or digest; never rebuild old source.
- Set the app shutdown timeout shorter than the host kill delay, or the host kills in-flight requests before graceful drain finishes.
- Announce retirement with `Deprecation` and `Sunset` headers before removal; they warn clients but do not enforce the cutoff. Keep them off health-check paths.
- Keep promotion approval and runtime exposure separate: gates control deployment, feature flags control visibility.
- Use distinct secrets per environment; one shared repository secret defeats the environment gate.
- A feature flag needs a kill switch that overrides percentage rollouts, sticky hash-based cohorts, and the flag name in the hash so flags do not correlate.
- A deployment gate limits blast radius; it does not prove correctness, so keep tests and a rollback path.
