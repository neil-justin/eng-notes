# Delivery

## Gate and publish artifacts

- Trigger CI on PRs and main pushes; tests gate build and push, actions pin to full SHAs, and only the publish job gets package write.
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
- Deploy by the immutable commit SHA or digest; treat the registry as the handoff, keep branch protection as the merge gate, and close admin bypass for writers.
```bash
docker pull ghcr.io/acme/api@sha256:<digest>
```

## Deploy and configure

- Validate runtime environment with Zod; do not bake config into the image.
```ts
const Env = z.object({
  DATABASE_URL: z.string().url(),
  PORT: z.coerce.number().int().default(3000),
});
export const env = Env.parse(process.env);
```
- Gate traffic on a readiness check that proves dependencies are usable, not on process liveness alone.
```ts
app.get("/readyz", async (_req, res) => {
  await prisma.$queryRaw`SELECT 1`;
  res.sendStatus(200);
});
```
- Serialize startup migrations across instances with a database advisory lock and release it before returning the connection to the pool.
- Include cold starts, idle sleep, and scale-to-zero in latency claims; record hosting decisions and refused promises, check free-tier limits, and never claim SLA, HA, or compliance you have not demonstrated.

## Release and retire

- Roll back by redeploying a previous artifact; set the app shutdown timeout below the host kill delay; announce retirement with `Deprecation` and `Sunset` headers and keep them off health checks.
```http
Sunset: Wed, 31 Dec 2026 23:59:59 GMT
Link: <https://api.example.com/v2/docs>; rel="deprecation"
```
- Put promotion gates on deployment and runtime behavior on feature flags; use distinct secrets per environment, and give each flag a kill switch, sticky cohorts, and the flag name in the hash.
```ts
const enabled = await unleash.isEnabled("new-checkout", { userId: req.user.id });
if (!unleash.isSynchronized()) return res.status(503).json({ code: "flags_unavailable" });
```
