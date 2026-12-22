# Delivery

## Build and publish artifacts

- Trigger CI on pull requests to main and pushes to main, not every branch push.
```text
on pull_request targeting main, or push to main:
  run CI
```
- Pin third-party actions to full commit SHAs; give the workflow read-only default permissions and grant package write only to the publish job.
```text
ci workflow:
  default permissions = read-only
  pin every third-party action to full commit SHA
  publish job: grant package write only there
```
- Run tests in a job that gates build and push: a failing test must prevent the artifact from existing.
```text
publish job:
  needs test job
  if tests pass and ref = main: build and push artifact
  if tests fail: never publish
```
- Tag artifacts with the commit SHA or digest, not mutable `latest`, and deploy by that immutable identity.
```text
tag image = commit_sha; record digest
deploy by digest
never deploy tag "latest"
```
- Treat the registry as the handoff: CI writes, deployment reads, no laptop in the path.
```text
artifact flow:
  ci → registry
  deployment ← registry
  no laptop step
```
- Require checks and branch protection to make CI a merge gate; close admin bypass as more writers arrive.
```text
protect main:
  require checks and review before merge
  restrict admin bypass
```
- Base dependency and build cache keys on manifests; a cache miss costs time, never correctness. Never cache secrets or trust cached contents as access control.
```text
cache key = hash(manifest + lockfile)
on cache miss: rebuild
never cache secrets; never trust cache for access control
```

## Deploy and configure

- Read config from the environment at runtime, not from files baked into the image.
```text
on process start:
  load config from environment
  validate required values; fail startup if invalid
```
- Serialize startup migrations across instances with a database advisory lock, and release it before returning the connection to the pool.
```text
on startup migration:
  acquire database advisory lock
  run migrations
  release lock before connection returns to pool
```
- Gate traffic on readiness checks; health checks decide routing, not full application correctness.
```text
on GET /readyz:
  check dependencies required to serve traffic
  return 200 if ready, 503 otherwise
```
- Include cold starts, idle sleep, and scale-to-zero when claiming latency or throughput; they are part of the host contract.
```text
capacity claim must include:
  cold start + idle sleep + scale-to-zero
```
- Record hosting decisions with workload, constraints, chosen and rejected options, cost, and refused promises; never claim SLA, availability, latency, HA, or compliance you have not demonstrated.
```text
hosting decision record:
  workload, constraints, chosen option, rejected options, cost
  refuse promises not demonstrated
```
- Know which free-tier limit fails first (time, compute, storage or egress, resource count), whether exhaustion suspends service or starts billing, and whether idle sleep applies.
```text
before free-tier deployment:
  identify first limit to fail
  identify suspend vs bill on exhaustion
  check idle sleep and scale-to-zero behavior
```

## Release and retire

- Roll back by redeploying a previously built artifact by tag or digest; never rebuild old source.
```text
on rollback(target):
  redeploy existing artifact by tag or digest
  never rebuild old source
```
- Set the app shutdown timeout shorter than the host kill delay, or the host kills in-flight requests before graceful drain finishes.
```text
on SIGTERM:
  set shutdown timeout < host kill delay
  drain in-flight requests
  close server, disconnect dependencies, exit
```
- Announce retirement with `Deprecation` and `Sunset` headers before removal; they warn clients but do not enforce the cutoff. Keep them off health-check paths.
```text
for retiring endpoint:
  add Deprecation and Sunset headers
  warn clients; headers do not enforce cutoff
  omit on health-check paths
```
- Keep promotion approval and runtime exposure separate: gates control deployment, feature flags control visibility.
```text
deploy: approval gate controls promotion
runtime: feature flag controls exposure
```
- Use distinct secrets per environment; one shared repository secret defeats the environment gate.
```text
each environment: distinct secret
never reuse one repository secret across environments
```
- A feature flag needs a kill switch that overrides percentage rollouts, sticky hash-based cohorts, and the flag name in the hash so flags do not correlate.
```text
flag_state(name, user):
  if kill_switch(name) = off: return disabled
  cohort ← hash(name + user_id) mod 100
  return cohort < rollout_percentage
```
- A deployment gate limits blast radius; it does not prove correctness, so keep tests and a rollback path.
```text
deployment gate ≠ correctness proof
keep tests and tested rollback path
```
