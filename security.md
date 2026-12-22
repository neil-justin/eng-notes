# Security

## Authorize every record access

- Scope the query to the authenticated owner; return `404` for another owner's record.
```ts
const order = await prisma.order.findFirst({ where: { id: orderId, customerId: req.user.id } });
if (!order) return res.sendStatus(404);
res.json(order);
```
- Use one generic `401` for login failure and `403` only for a role denial.
```ts
if (!user || !(await argon2.verify(user.passwordHash, password))) return res.sendStatus(401);
if (!user.roles.includes("admin")) return res.sendStatus(403);
```
- Keep stateless token lifetimes short and rotate the signing key to revoke all tokens; fail startup when the key is missing.
```ts
const token = jwt.sign({ sub: user.id }, process.env.JWT_SECRET!, { expiresIn: "15m" });
```
- Bearer auth does not need CSRF; add CSRF checks if auth moves to cookies.

## Harden HTTP responses

- Set baseline security headers with Helmet, and set HSTS at the TLS terminator when a proxy terminates TLS.
```ts
app.use(helmet({
  contentSecurityPolicy: { directives: { "default-src": ["'self'"], "frame-ancestors": ["'none'"] } },
  hsts: { maxAge: 63072000, includeSubDomains: true },
  referrerPolicy: { policy: "no-referrer" },
}));
```
- Send bearer tokens and credential responses with `Cache-Control: no-store`; never log either.
```ts
res.setHeader("Cache-Control", "no-store");
res.json({ accessToken });
```
- Allowlist hosts before any server-side fetch of a user-supplied URL.
```ts
const allowedHosts = new Set(["api.partner.example", "cdn.partner.example"]);
const target = z.string().url().parse(req.query.url);
if (!allowedHosts.has(new URL(target).hostname)) return res.sendStatus(400);
```

## Scan before publishing

- Run lint, typecheck, tests, and a high-severity dependency audit in CI before any image build.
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
- Generate an SBOM and fail on fixable high or critical image vulnerabilities before push; sign the digest, not the tag.
```bash
syft ghcr.io/acme/api:${GITHUB_SHA} -o spdx-json > sbom.spdx.json
trivy image --exit-code 1 --severity HIGH,CRITICAL ghcr.io/acme/api:${GITHUB_SHA}
cosign sign --yes ghcr.io/acme/api@${IMAGE_DIGEST}
```

## Limit access and keep audit

- Enforce ownership in the database as well as the route, so the runtime login cannot read around its scope.
```sql
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;
CREATE POLICY orders_owner ON orders
  USING (owner_id = current_setting('app.user_id')::uuid)
  WITH CHECK (owner_id = current_setting('app.user_id')::uuid);
```
- Write the audit row in the same Prisma transaction as the change, with IDs and context only; never copy secrets or free-text PII.
```ts
await prisma.$transaction(async (tx) => {
  await tx.order.update({ where: { id: orderId }, data: { status: "refunded" } });
  await tx.auditLog.create({ data: { actorId, action: "order.refunded", resourceId: orderId } });
});
```
- Keep only data with a stated purpose and retention period; purge processed delivery payloads while keeping pending and dead-letter rows.
