# Security

## Authenticate and authorize requests

- On every record route, enforce ownership as well as authentication and role; query through the current user instead of checking a role and trusting an ID.
```ts
const order = await prisma.order.findFirst({ where: { id: orderId, customerId: req.user.id } });
if (!order) return res.sendStatus(404);
```
- Use one generic `401` for login failure.
- Return `403` for a wrong role and `404` for another owner's resource.
```ts
if (!user || !(await argon2.verify(user.passwordHash, password))) return res.sendStatus(401);
if (!user.roles.includes("admin")) return res.sendStatus(403);
```
- Key rate limits and budgets to the authenticated subject, not to spoofable request headers.
```ts
app.use("/api", rateLimit({ windowMs: 60_000, limit: 120, keyGenerator: (req) => req.user.id }));
```
- Enforce per-subject business quotas in the primary database under one transaction-scoped lock keyed to the subject; process memory and optional caches can diverge or reset, and a general HTTP limiter only caps total traffic.
```sql
BEGIN;
SELECT pg_advisory_xact_lock(hashtext('quota:' || $1));
SELECT count(*) FROM usage_events WHERE subject_id = $1 AND occurred_at > now() - interval '1 hour';
INSERT INTO usage_events (id, subject_id, occurred_at) VALUES (gen_random_uuid(), $1, now());
COMMIT;
```
- Recheck count and ownership limits on every write path that can enter the limited state, including updates and moves; checking only creates leaves the update path as a bypass.
- For a priority hold on scarce resources, require entitlement to predate the release and gate or rate-limit self-enrolment.
- If anyone can join the priority group before release, the hold is bypassable.
- Keep stateless token lifetimes short and rotate the signing key to revoke all tokens.
- Fail startup when the signing key is missing instead of falling back to a default.
```ts
if (!process.env.JWT_SECRET) throw new Error("JWT_SECRET is required");
const token = jwt.sign({ sub: user.id }, process.env.JWT_SECRET, { expiresIn: "15m" });
```
- For immediate per-user revocation without server sessions, put a token version in the token and compare it with the stored user version during validation.
```sql
SELECT token_version FROM users WHERE id = $1;
```
- Bump the version to invalidate every token for that user.
- Rate-limit login attempts per normalized account identifier before password verification, shared across instances, and return `429` with `Retry-After`; counting all attempts avoids leaking whether the account exists.
- Send bearer tokens over HTTPS only and never log them.
- Hash passwords with a salted slow KDF and verify in constant time.
```ts
const passwordHash = await argon2.hash(password, { type: argon2.argon2id });
```
- Bearer auth does not need CSRF protection.
- Add CSRF checks if auth moves to cookies.
```ts
if (!["GET", "HEAD", "OPTIONS"].includes(req.method) && req.header("x-csrf-token") !== req.session.csrfToken)
  return res.sendStatus(403);
```
- For a browser-only app that needs immediate logout, keep session data on the server and send an opaque ID in an `HttpOnly`, `Secure`, `SameSite=Lax` cookie.
```ts
res.cookie("sid", sessionId, { httpOnly: true, secure: true, sameSite: "lax" });
```
- For multiple services or mobile clients, issue short-lived signed access tokens and store refresh tokens server-side; rotate them on use and delete them on logout.
- Treat a JWT payload as readable: keep secrets and sensitive data out of claims, and verify signature, an explicit algorithm allowlist, issuer, audience, and expiry.
```ts
const claims = jwt.verify(token, publicKey, { algorithms: ["RS256"], issuer: "https://auth.example.com", audience: "api.example.com" });
```
- Use OAuth2 authorization code with PKCE for user-facing apps and client credentials for service-to-service calls.
- Never ship a client secret in a browser or mobile app.
- Validate `state` and exact redirect URIs.

## Keep tokens out of URLs

- Send tokens only in headers or cookies; URLs leak into logs, browser history, and referrer headers.

## Harden HTTP responses

- Set baseline headers on every response, including errors: `X-Content-Type-Options: nosniff`, HSTS, frame deny, strict CSP, `Referrer-Policy: no-referrer`, minimal Permissions-Policy; add `Cache-Control: no-store` on credential and other non-public responses.
```http
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Referrer-Policy: no-referrer
Cache-Control: no-store
Content-Security-Policy: default-src 'self'; frame-ancestors 'none'
Strict-Transport-Security: max-age=63072000; includeSubDomains
```
- Set HSTS explicitly at the TLS terminator or deployment layer.
```nginx
add_header Strict-Transport-Security "max-age=63072000; includeSubDomains" always;
```
- Framework HSTS checks the request scheme and never fires behind a proxy.
- Allowlist hosts before any server-side fetch of a user-supplied URL to prevent SSRF.
```ts
const allowedHosts = new Set(["api.partner.example", "cdn.partner.example"]);
const target = z.string().url().parse(req.query.url);
if (!allowedHosts.has(new URL(target).hostname)) return res.sendStatus(400);
```

## Protect traffic in transit

- Keep certificate verification enabled for outbound HTTPS calls; add the internal CA to the trusted roots instead of disabling verification.
```bash
NODE_EXTRA_CA_CERTS=/etc/ssl/certs/internal-ca.pem node dist/main.js
```
- Terminate TLS at the proxy or load balancer, and treat the hop to the app as its own trust boundary.
- Re-encrypt or isolate that hop when its network is untrusted.

## Secure the supply chain

- Pin third-party CI actions to full commit SHAs and images to digests; keep a readable version comment beside each pin.
- Use least-privilege CI jobs with run-scoped tokens: default read, package write only on the publish job, and never publish images from pull requests or forks.
```yaml
permissions: { contents: read }
jobs:
  publish:
    if: github.event_name == 'push'
    permissions: { packages: write }
```
- Set `persist-credentials: false` on checkout.
- Run checks by stage: pre-commit secrets and format, SAST, dependency and image CVE scans, DAST.
```bash
gitleaks detect --no-git && eslint . --max-warnings=0
semgrep scan --config auto --error .
trivy fs --exit-code 1 --severity HIGH,CRITICAL .
```
- Local hooks are bypassable with `--no-verify`.
- Branch-protected CI is the authority.
- Scan the built image and fail before push on fixable HIGH or CRITICAL CVEs.
```bash
syft ghcr.io/acme/api:${GITHUB_SHA} -o spdx-json > sbom.spdx.json
trivy image --exit-code 1 --severity HIGH,CRITICAL ghcr.io/acme/api:${GITHUB_SHA}
```
- Sign image digests, not tags, with keyless OIDC.
```bash
cosign sign --yes ghcr.io/acme/api@${IMAGE_DIGEST}
```
- Provenance proves origin, not correctness.
- Run DAST from the OpenAPI spec for each role, and keep auth schemes and required headers in that spec.
```bash
schemathesis run https://api.example.com/openapi.json --header "Authorization: Bearer $TOKEN"
```
- DAST still cannot validate business logic or ownership.

## Limit credentials and data access

- Enforce least privilege in the credential: a role without `INSERT` or `DELETE` cannot execute a bad write.
- Fail or alert loudly when a restricted credential is missing.
- Never fall back to a privileged one.
- Use separate migration and runtime logins; the runtime login gets read-only access, with write privileges and defaults for future tables revoked.
```sql
REVOKE INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public FROM app_runtime;
ALTER DEFAULT PRIVILEGES IN SCHEMA public REVOKE INSERT, UPDATE, DELETE ON TABLES FROM app_runtime;
```
- A read-only grant can still `SELECT` every table.
- Use narrower grants or row-level security for isolation.
```sql
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;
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
- Block `UPDATE` and `DELETE` on audit tables with a database trigger.
```sql
CREATE TRIGGER audit_no_update BEFORE UPDATE OR DELETE ON audit_log
FOR EACH ROW EXECUTE FUNCTION raise_audit_immutable();
```
- Use external append-only storage for tamper evidence against database owners.
- Purge PII from delivery payloads once processed, but keep pending and dead-letter rows.
```sql
UPDATE delivery_outbox SET payload = NULL WHERE processed_at IS NOT NULL;
```
- Guard scheduled purges with an advisory lock and record each purge in the audit log in the same transaction, even when zero rows match.
```sql
BEGIN;
SELECT pg_advisory_xact_lock(hashtext('retention-purge'));
WITH deleted AS (DELETE FROM delivery_outbox WHERE processed_at < $1 RETURNING 1) INSERT INTO audit_log (actor, action, row_count) SELECT 'purge_job', 'purge', count(*) FROM deleted;
COMMIT;
```
- Give retained audit rows their own purge and export policy; a purge is not a backup.
