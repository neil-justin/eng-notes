# Delivery

## Build and publish artifacts

- Trigger CI on pull requests to main and pushes to main, not every branch push.
- Pin third-party actions to full commit SHAs; give the workflow read-only default permissions and grant package write only to the publish job.
- Run tests in a job that gates build and push: a failing test must prevent the artifact from existing.
```yaml
on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@0123456789abcdef0123456789abcdef01234567
      - run: npm ci
      - run: npm test

  publish:
    needs: test
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    permissions:
      contents: read
      packages: write
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@0123456789abcdef0123456789abcdef01234567
      - run: |
          echo "${{ github.token }}" | docker login ghcr.io -u "${{ github.actor }}" --password-stdin
          docker build -t "ghcr.io/acme/api:${GITHUB_SHA}" .
          docker push "ghcr.io/acme/api:${GITHUB_SHA}"
```
- Tag artifacts with the commit SHA or digest, not mutable `latest`, and deploy by that immutable identity.
- Treat the registry as the handoff: CI writes, deployment reads, no laptop in the path.
- Require checks and branch protection to make CI a merge gate; close admin bypass as more writers arrive.
- Base dependency and build cache keys on manifests; a cache miss costs time, never correctness. Never cache secrets or trust cached contents as access control.

## Deploy and configure

- Read config from the environment at runtime, not from files baked into the image.
- Serialize startup migrations across instances with a database advisory lock, and release it before returning the connection to the pool.
- Gate traffic on readiness checks; health checks decide routing, not full application correctness.
- Include cold starts, idle sleep, and scale-to-zero when claiming latency or throughput; they are part of the host contract.
- Record hosting decisions with workload, constraints, chosen and rejected options, cost, and refused promises; never claim SLA, availability, latency, HA, or compliance you have not demonstrated.
- Know which free-tier limit fails first (time, compute, storage or egress, resource count), whether exhaustion suspends service or starts billing, and whether idle sleep applies.

## Release and retire

- Roll back by redeploying a previously built artifact by tag or digest; never rebuild old source.
- Set the app shutdown timeout shorter than the host kill delay, or the host kills in-flight requests before graceful drain finishes.
- Announce retirement with `Deprecation` and `Sunset` headers before removal; they warn clients but do not enforce the cutoff. Keep them off health-check paths.
- Keep promotion approval and runtime exposure separate: gates control deployment, feature flags control visibility.
- Use distinct secrets per environment; one shared repository secret defeats the environment gate.
- A feature flag needs a kill switch that overrides percentage rollouts, sticky hash-based cohorts, and the flag name in the hash so flags do not correlate.
- A deployment gate limits blast radius; it does not prove correctness, so keep tests and a rollback path.
