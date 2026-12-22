# Security

## Authenticate and authorize requests

- On every record route, enforce ownership as well as authentication and role; query through the current user instead of checking a role and trusting an ID.
```ts
const order = await prisma.order.findFirst({ where: { id: orderId, customerId: req.user.id } });
if (!order) return res.sendStatus(404);
res.json(order);
```
- Use one generic `401` for login failure; return `403` for a wrong role and `404` for another owner's resource.
```ts
if (!user || !(await argon2.verify(user.passwordHash, password))) return res.sendStatus(401);
if (!user.roles.includes("admin")) return res.sendStatus(403);
```
- Key rate limits and budgets to the authenticated subject, not to spoofable request headers.
```ts
app.use("/api", rateLimit({ windowMs: 60_000, limit: 120, keyGenerator: (req) => req.user.id }));
```
- Keep stateless token lifetimes short and rotate the signing key to revoke all tokens; fail startup when the signing key is missing instead of falling back to a default.
```ts
const token = jwt.sign({ sub: user.id }, process.env.JWT_SECRET!, { expiresIn: "15m" });
```
- Send bearer tokens over HTTPS only and never log them; hash passwords with a salted slow KDF and verify in constant time.
```ts
const passwordHash = await argon2.hash(password, { type: argon2.argon2id });
```
- Bearer auth does not need CSRF protection; add CSRF checks if auth moves to cookies.
```ts
const safeMethods = new Set(["GET", "HEAD", "OPTIONS"]);
if (!safeMethods.has(req.method) && req.header("x-csrf-token") !== req.session.csrfToken) return res.sendStatus(403);
```

## Harden HTTP responses

- Set baseline headers on every response, including errors: `X-Content-Type-Options: nosniff`, HSTS, frame deny, strict CSP, `Referrer-Policy: no-referrer`, minimal Permissions-Policy; add `Cache-Control: no-store` on credential responses.
```http
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Strict-Transport-Security: max-age=63072000; includeSubDomains
Referrer-Policy: no-referrer
Content-Security-Policy: default-src 'self'; frame-ancestors 'none'
Permissions-Policy: camera=(), microphone=(), geolocation=()
Cache-Control: no-store
```
- Set HSTS explicitly at the TLS terminator or deployment layer; framework HSTS checks the request scheme and never fires behind a proxy.
```nginx
add_header Strict-Transport-Security "max-age=63072000; includeSubDomains" always;
```
- Allowlist hosts before any server-side fetch of a user-supplied URL to prevent SSRF.
```ts
const allowedHosts = new Set(["api.partner.example", "cdn.partner.example"]);
const target = z.string().url().parse(req.query.url);
if (!allowedHosts.has(new URL(target).hostname)) return res.sendStatus(400);
```

## Secure the supply chain

- Pin third-party CI actions to full commit SHAs and images to digests; keep a readable version comment beside each pin.
- Use least-privilege CI jobs with run-scoped tokens: default read, package write only on the publish job, and never publish images from pull requests or forks. Set `persist-credentials: false` on checkout.
```yaml
permissions:
  contents: read
jobs:
  publish:
    permissions:
      packages: write
    steps:
      - uses: actions/checkout@0123456789abcdef0123456789abcdef01234567
        with: { persist-credentials: false }
```
- Run checks by stage: pre-commit secrets and format, SAST, dependency and image CVE scans, DAST. Local hooks are bypassable with `--no-verify`; branch-protected CI is the authority.
```json
{
  "scripts": {
    "lint": "eslint . --max-warnings=0",
    "typecheck": "tsc --noEmit",
    "test": "vitest run",
    "audit": "npm audit --audit-level=high"
  }
}
```
- Scan the built image and fail before push on fixable HIGH or CRITICAL CVEs; sign image digests, not tags, with keyless OIDC. Provenance proves origin, not correctness.
```bash
syft ghcr.io/acme/api:${GITHUB_SHA} -o spdx-json > sbom.spdx.json
trivy image --exit-code 1 --severity HIGH,CRITICAL ghcr.io/acme/api:${GITHUB_SHA}
cosign sign --yes ghcr.io/acme/api@${IMAGE_DIGEST}
```
- Run DAST from the OpenAPI spec for each role, and keep auth schemes and required headers in that spec. DAST still cannot validate business logic or ownership.
```bash
schemathesis run https://api.example.com/openapi.json --header "Authorization: Bearer $TOKEN"
```

## Limit credentials and data access

- Enforce least privilege in the credential: a role without `INSERT` or `DELETE` cannot execute a bad write. Fail or alert loudly when a restricted credential is missing; never fall back to a privileged one.
- Use separate migration and runtime logins; the runtime login gets read-only access, with write privileges and defaults for future tables revoked.
```sql
REVOKE INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public FROM app_runtime;
ALTER DEFAULT PRIVILEGES IN SCHEMA public REVOKE INSERT, UPDATE, DELETE ON TABLES FROM app_runtime;
```
- A read-only grant can still `SELECT` every table; use narrower grants or row-level security for isolation.
```sql
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;
ALTER TABLE orders FORCE ROW LEVEL SECURITY;
CREATE POLICY orders_owner ON orders
  USING (owner_id = current_setting('app.user_id')::uuid)
  WITH CHECK (owner_id = current_setting('app.user_id')::uuid);
```
- Rotate secrets by replacing the source value, redeploying consumers, and proving the new works while the old fails; overlap credentials or use a key ring for zero downtime.

## Audit and retain data

- Collect and keep personal data only for a specified purpose and retention period; data you do not store cannot leak or be compelled.
- Write audit rows atomically with the change, recording who did what to which resource and when; logs are for debugging, not audit.
```ts
await prisma.$transaction(async (tx) => {
  await tx.order.update({ where: { id: orderId }, data: { status: "refunded" } });
  await tx.auditLog.create({ data: { actorId, action: "order.refunded", resourceId: orderId } });
});
```
- Keep audit rows to identifiers and context; log IDs rather than names or emails, and never copy passwords, tokens, or sensitive free text.
- Block `UPDATE` and `DELETE` on audit tables with a database trigger; use external append-only storage when you need tamper evidence against database owners.
```sql
CREATE TRIGGER audit_no_update BEFORE UPDATE OR DELETE ON audit_log
FOR EACH ROW EXECUTE FUNCTION raise_audit_immutable();
```
- Purge PII from delivery payloads once processed, but keep pending and dead-letter rows.
```sql
UPDATE delivery_outbox SET payload = NULL WHERE processed_at IS NOT NULL;
```
- Guard scheduled purges with an advisory lock and record each purge in the audit log in the same transaction, even when zero rows match.
```sql
SELECT pg_advisory_lock(hashtext('audit-purge'));
```
- Give retained audit rows their own purge and export policy; a purge is not a backup.
