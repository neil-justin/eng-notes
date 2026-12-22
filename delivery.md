# Delivery

## Build and publish artifacts

- Trigger CI on pull requests to main and pushes to main, not every branch push.
```yaml
on:
  pull_request:
  push:
    branches: [main]
```
- Pin third-party actions to full commit SHAs; give the workflow read-only default permissions and grant package write only to the publish job.
- Run tests in a job that gates build and push: a failing test must prevent the artifact from existing.
```yaml
jobs:
  publish:
    needs: test
    if: github.ref == 'refs/heads/main'
    permissions:
      contents: read
      packages: write
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@0123456789abcdef0123456789abcdef01234567
      - run: docker login ghcr.io -u "$GITHUB_ACTOR" -p "${{ github.token }}"
      - run: docker build -t ghcr.io/acme/api:$GITHUB_SHA . && docker push ghcr.io/acme/api:$GITHUB_SHA
```
- Tag artifacts with the commit SHA or digest, not mutable `latest`, and deploy by that immutable identity.
```bash
docker pull ghcr.io/acme/api@sha256:<digest>
```
- Treat the registry as the handoff: CI writes, deployment reads, no laptop in the path.
- Require checks and branch protection to make CI a merge gate; close admin bypass as more writers arrive.
- Base dependency and build cache keys on manifests; a cache miss costs time, never correctness. Never cache secrets or trust cached contents as access control.

## Deploy and configure

- Read config from the environment at runtime, not from files baked into the image.
```ts
const Env = z.object({
  DATABASE_URL: z.string().url(),
  PORT: z.coerce.number().int().default(3000),
  LOG_LEVEL: z.enum(["debug", "info", "error"]).default("info"),
});
export const env = Env.parse(process.env);
```
- Serialize startup migrations across instances with a database advisory lock, and release it before returning the connection to the pool.
```ts
await prisma.$transaction(async (tx) => {
  await tx.$executeRaw`SELECT pg_advisory_xact_lock(hashtext('migrations'))`;
  await tx.$executeRawUnsafe(migrationSql);
});
```
- Gate traffic on readiness checks; health checks decide routing, not full application correctness.
```ts
app.get("/readyz", async (_req, res) => {
  await prisma.$queryRaw`SELECT 1`;
  res.sendStatus(200);
});
```
- Include cold starts, idle sleep, and scale-to-zero when claiming latency or throughput; they are part of the host contract.
- Record hosting decisions with workload, constraints, chosen and rejected options, cost, and refused promises; never claim SLA, availability, latency, HA, or compliance you have not demonstrated.
- Know which free-tier limit fails first (time, compute, storage or egress, resource count), whether exhaustion suspends service or starts billing, and whether idle sleep applies.

## Release and retire

- Roll back by redeploying a previously built artifact by tag or digest; never rebuild old source.
- Set the app shutdown timeout shorter than the host kill delay, or the host kills in-flight requests before graceful drain finishes.
```ts
process.on("SIGTERM", () => {
  server.close(async () => {
    await prisma.$disconnect();
    process.exit(0);
  });
});
```
- Announce retirement with `Deprecation` and `Sunset` headers before removal; they warn clients but do not enforce the cutoff. Keep them off health-check paths.
```http
Sunset: Wed, 31 Dec 2026 23:59:59 GMT
Link: <https://api.example.com/v2/docs>; rel="deprecation"
```
- Keep promotion approval and runtime exposure separate: gates control deployment, feature flags control visibility.
- Use distinct secrets per environment; one shared repository secret defeats the environment gate.
- A feature flag needs a kill switch that overrides percentage rollouts, sticky hash-based cohorts, and the flag name in the hash so flags do not correlate.
```ts
const enabled = await unleash.isEnabled("new-checkout", { userId: req.user.id });
if (!unleash.isSynchronized()) return res.status(503).json({ code: "flags_unavailable" });
```
- A deployment gate limits blast radius; it does not prove correctness, so keep tests and a rollback path.
