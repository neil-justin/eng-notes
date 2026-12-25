# Delivery

## Build and publish artifacts

- Trigger CI on pull requests to main and pushes to main, not every branch push.
```yaml
on:
  pull_request:
  push: { branches: [main] }
```
- Pin third-party actions to full commit SHAs.
```yaml
- uses: actions/checkout@0123456789abcdef0123456789abcdef01234567
```
- Give the workflow read-only default permissions.
```yaml
permissions: { contents: read }
```
- Grant package write only to the publish job.
```yaml
jobs:
  publish:
    permissions: { packages: write }
```
- Run tests in a job that gates build and push: a failing test must prevent the artifact from existing.
```yaml
jobs:
  publish:
    needs: test
    if: github.ref == 'refs/heads/main'
```
- Tag artifacts with the commit SHA or digest, not mutable `latest`, and deploy by that immutable identity.
```bash
docker pull ghcr.io/acme/api@sha256:<digest>
```
- Treat the registry as the handoff: CI writes, deployment reads, no laptop in the path.
- Scope workflow path filters to the exact files that own the job; a broad shared directory triggers unrelated applies when sibling docs or tools change.
```yaml
on:
  push:
    branches: [main]
    paths: ["config/app.json", "config/provision.py"]
```
- Require checks and branch protection to make CI a merge gate; close admin bypass as more writers arrive.
- Base dependency and build cache keys on manifests; a cache miss costs time, never correctness.
- Never cache secrets or trust cached contents as access control.

## Run scheduled checks

- Keep slower end-to-end journeys, drift scans, load soak or spike profiles, and mutation runs in one scheduled workflow with a manual trigger, uploading each long-run report as an artifact.
- Keep pull-request CI to change-triggered gates and one short load profile.
- Avoid duplicating the same scans on two schedules.
- Schedule periodic workflows at an off-minute UTC time, away from other scheduled jobs, and expect queue delay at the top of the hour.
```yaml
on:
  schedule: [{ cron: "23 1 * * *" }]
  workflow_dispatch:
```

## Deploy and configure

- Read config from the environment at runtime, not from files baked into the image.
```ts
const Env = z.object({ DATABASE_URL: z.string().url(), PORT: z.coerce.number().int().default(3000) });
export const env = Env.parse(process.env);
```
- Serialize startup migrations across instances with a database advisory lock, and release it before returning the connection to the pool.
```ts
await prisma.$transaction(async (tx) => {
  await tx.$executeRaw`SELECT pg_advisory_xact_lock(hashtext('migrations'))`;
  await tx.$executeRawUnsafe(migrationSql);
});
```
- Lower a DNS record's TTL at least one old TTL before a cutover, then verify the new answer before raising it; resolvers keep the old address until their cached TTL expires.
- Keep liveness dependency-free; a database outage must not restart a healthy process, so liveness covers only process and startup checks.
```ts
app.get("/healthz", (_req, res) => res.sendStatus(200));
```
- Gate traffic and external probes on readiness, returning explicit `503` when a required dependency cannot take work.
```ts
app.get("/readyz", async (_req, res) => {
  try { await prisma.$queryRaw`SELECT 1`; res.sendStatus(200); }
  catch { res.sendStatus(503); }
});
```
- Report each dependency separately with probe timeout, breaker state, and connection-pool saturation; pool saturation is degraded readiness before another call blocks.
- Fail readiness only for required dependencies; report optional caches as degraded so traffic keeps flowing while the cache is bypassed.
- Include cold starts, idle sleep, and scale-to-zero when claiming latency or throughput; they are part of the host contract.
- Record hosting decisions with workload, constraints, chosen and rejected options, cost, and refused promises.
- Never claim SLA, availability, latency, HA, or compliance you have not demonstrated.
- Know which free-tier limit fails first (time, compute, storage or egress, resource count), whether exhaustion suspends service or starts billing, and whether idle sleep applies.
- Apply config from main through a protected environment with its token in an environment secret, non-secret endpoints in variables, serialized runs, and an initial reviewer.
```yaml
environment: config-apply
concurrency: { group: config-apply, cancel-in-progress: false }
```
- Treat UI edits as overwritten on the next apply.
- Roll back config by reverting the commit and letting the same apply workflow rewrite the previous state.

## Release and retire

- Roll back by redeploying a previously built artifact by tag or digest; never rebuild old source.
- Capture the currently served version before deploying a new immutable tag; abort when readiness does not report one instead of deploying without a rollback target.
- After deploying a new immutable tag, wait for readiness to report it and run a smoke check; on failure redeploy the previous tag, wait for that version, and still fail the job.
- Give the rollback workflow an explicit environment input, verify the target tag exists, and wait for readiness to report the rolled-back version.
- Rehearse rollback on a non-production environment with the same workflow: deploy an earlier immutable tag, verify readiness and smoke, restore the prior tag, and record the tag pairs; never run the drill against production.
- Set the app shutdown timeout shorter than the host kill delay, or the host kills in-flight requests before graceful drain finishes.
```ts
process.on("SIGTERM", () => {
  server.close(async () => { await prisma.$disconnect(); process.exit(0); });
  setTimeout(() => process.exit(1), SHUTDOWN_TIMEOUT_MS).unref();
});
```
- Announce retirement with `Deprecation` and `Sunset` headers before removal; they warn clients but do not enforce the cutoff. Keep them off health-check paths.
```http
Deprecation: true
Sunset: Wed, 31 Dec 2026 23:59:59 GMT
```
- Keep promotion approval and runtime exposure separate: gates control deployment, feature flags control visibility.
- Use distinct secrets per environment; one shared repository secret defeats the environment gate.
- Keep non-secret environment endpoints in environment variables and deploy hooks in environment secrets; fail the job when either is unset rather than skipping smoke or rollback.
- A feature flag needs a kill switch that overrides percentage rollouts.
```ts
const killed = await unleash.isEnabled("new-checkout.kill", { userId: req.user.id });
const enabled = !killed && await unleash.isEnabled("new-checkout", { userId: req.user.id });
if (!unleash.isSynchronized()) return res.status(503).json({ code: "flags_unavailable" });
```
- Use sticky hash-based cohorts with the flag name in the hash so flags do not correlate.
- Give each feature flag an expiry date; treat an expired or malformed date as off at runtime.
- Fail CI when a configured flag is past expiry or missing the date.
- A deployment gate limits blast radius; it does not prove correctness, so keep tests and a rollback path.
