# Delivery

## Build and publish artifacts

- Run tests in a job that gates build and push.
```yaml
jobs:
  publish:
    needs: test
    if: github.ref == 'refs/heads/main'
```
- Tag artifacts with the commit SHA or digest, not mutable `latest`; deploy by that immutable identity.
```bash
docker pull ghcr.io/acme/api@sha256:<digest>
```
- Treat the registry as the handoff: CI writes, deployment reads, no laptop in the path.
- Pin third-party actions to full commit SHAs and give workflows read-only default permissions.
```yaml
- uses: actions/checkout@0123456789abcdef0123456789abcdef01234567
permissions: { contents: read }
```
- Grant package write only to the publish job; never publish from pull requests or forks.
```yaml
jobs:
  publish:
    permissions: { packages: write }
```
- Require checks and branch protection to make CI a merge gate; close admin bypass as writers arrive.
- Base dependency and build cache keys on manifests; a cache miss costs time, never correctness.
- Never cache secrets or treat cached contents as access control.
- Scope workflow path filters to the files that own the job.
```yaml
on:
  push:
    branches: [main]
    paths: ["config/app.json", "config/provision.py"]
```

## Run scheduled checks

- Keep slow e2e, drift, soak/spike, and mutation runs in one scheduled workflow with a manual trigger.
- Keep pull-request CI to change-triggered gates and one short load profile.
- Avoid duplicating scans across schedules; schedule off-minute UTC, expecting delay at the top of the hour.
```yaml
on:
  schedule: [{ cron: "23 1 * * *" }]
  workflow_dispatch:
```

## Deploy and configure

- Read config from the environment at runtime, not files baked into the image.
```ts
const Env = z.object({ DATABASE_URL: z.string().url(), PORT: z.coerce.number().int().default(3000) });
export const env = Env.parse(process.env);
```
- Serialize startup migrations across instances with a database advisory lock.
```ts
await prisma.$transaction(async (tx) => {
  await tx.$executeRaw`SELECT pg_advisory_xact_lock(hashtext('migrations'))`;
  await tx.$executeRawUnsafe(migrationSql);
});
```
- Lower a DNS record's TTL one old TTL before cutover, then verify the new answer before raising it.
- Keep liveness dependency-free; a database outage must not restart a healthy process.
```ts
app.get("/healthz", (_req, res) => res.sendStatus(200));
```
- Gate traffic and external probes on readiness, returning `503` when a required dependency cannot work.
- Fail readiness only for required dependencies; report optional caches as degraded.
```ts
app.get("/readyz", async (_req, res) => {
  try { await prisma.$queryRaw`SELECT 1`; res.sendStatus(200); }
  catch { res.sendStatus(503); }
});
```
- Report each dependency's probe timeout, breaker state, and pool saturation; pool saturation is degraded readiness.
- Include cold starts, idle sleep, and scale-to-zero in latency and throughput claims.
- Record hosting decisions with workload, constraints, options, cost, and refused promises.
- Never claim SLA, availability, latency, HA, or compliance you have not demonstrated.
- Know which free-tier limit fails first and whether exhaustion suspends service or starts billing.
- Apply config from main through a protected, serialized environment with an initial reviewer.
- UI edits are overwritten on the next apply; rollback by reverting the commit through the same workflow.
```yaml
environment: config-apply
concurrency: { group: config-apply, cancel-in-progress: false }
```

## Release and retire

- Roll back by redeploying a previously built artifact; never rebuild old source.
- Capture the currently served version before deploying; abort if readiness reports no rollback target.
- After deploying, wait for readiness to report the new version and run a smoke check.
- On smoke failure, redeploy the previous tag, wait for that version, and still fail the job.
- Rehearse rollback on a non-production environment with the same workflow; never run the drill on production.
- Set the app shutdown timeout shorter than the host kill delay.
```ts
process.on("SIGTERM", () => {
  server.close(async () => { await prisma.$disconnect(); process.exit(0); });
  setTimeout(() => process.exit(1), SHUTDOWN_TIMEOUT_MS).unref();
});
```
- Announce retirement with `Deprecation` and `Sunset` headers before removal; they warn but do not enforce, and stay off health checks.
```http
Deprecation: true
Sunset: Wed, 31 Dec 2026 23:59:59 GMT
```
- Keep deployment gates and feature flags separate; gates control deployment, flags control visibility.
- Use distinct secrets per environment.
- A feature flag needs a kill switch that overrides rollouts.
- Use sticky hash-based cohorts with the flag name in the hash.
- Give each flag an expiry date, treat expired or malformed dates as off, and fail CI when missing.
```ts
const killed = await unleash.isEnabled("new-checkout.kill", { userId: req.user.id });
const enabled = !killed && await unleash.isEnabled("new-checkout", { userId: req.user.id });
if (!unleash.isSynchronized()) return res.status(503).json({ code: "flags_unavailable" });
```
- A deployment gate limits blast radius; it does not prove correctness, so keep tests and a rollback path.
