# Security

## Authenticate and authorize requests

- On every record route, enforce ownership as well as authentication and role; query through the current user instead of checking a role and trusting an ID.
```text
on route(order_id):
  require authenticated user with role
  order ← query where id = order_id and owner_id = current_user.id
  if order missing: return 404
```
- Use one generic `401` for login failure; return `403` for a wrong role and `404` for another owner's resource.
```text
login failure → 401 generic message
wrong role → 403
another owner's resource → 404
```
- Key rate limits and budgets to the authenticated subject, not to spoofable request headers.
```text
rate_limit key = authenticated user id
budget key = authenticated user id
never key identity on a request header
```
- Keep stateless token lifetimes short and rotate the signing key to revoke all tokens; fail startup when the signing key is missing instead of falling back to a default.
```text
on startup: require signing key; missing → fail
issue token: short expiry
rotate signing key: all tokens signed with old key become invalid
```
- Send bearer tokens over HTTPS only and never log them; hash passwords with a salted slow KDF and verify in constant time.
```text
transport: HTTPS only; never log bearer token
store password: salted slow KDF hash
verify: constant-time compare
```
- Bearer auth does not need CSRF protection; add CSRF checks if auth moves to cookies.
```text
if auth uses cookies:
  unsafe method requires CSRF token matching session
if auth uses bearer token: no CSRF check needed
```

## Harden HTTP responses

- Set baseline headers on every response, including errors: `X-Content-Type-Options: nosniff`, HSTS, frame deny, strict CSP, `Referrer-Policy: no-referrer`, minimal Permissions-Policy; add `Cache-Control: no-store` on credential responses.
```text
every response, including errors, sets:
  X-Content-Type-Options: nosniff, X-Frame-Options: DENY
  Referrer-Policy: no-referrer
  HSTS, strict CSP, minimal Permissions-Policy
credential responses add Cache-Control: no-store
```
- Set HSTS explicitly at the TLS terminator or deployment layer; framework HSTS checks the request scheme and never fires behind a proxy.
```text
at TLS terminator or deployment layer:
  add Strict-Transport-Security header always
never rely on framework HSTS behind a proxy
```
- Allowlist hosts before any server-side fetch of a user-supplied URL to prevent SSRF.
```text
on fetch_url(url):
  parse URL; reject non-https
  if hostname not in ALLOWED_HOSTS: return 400
```

## Secure the supply chain

- Pin third-party CI actions to full commit SHAs and images to digests; keep a readable version comment beside each pin.
```text
ci action: pin full commit SHA; add version comment
container image: pin digest; add version tag comment
```
- Use least-privilege CI jobs with run-scoped tokens: default read, package write only on the publish job, and never publish images from pull requests or forks. Set `persist-credentials: false` on checkout.
```text
ci workflow: default permissions read
publish job only: permissions packages write
never publish from pull_request or fork
checkout: persist_credentials = false
```
- Run checks by stage: pre-commit secrets and format, SAST, dependency and image CVE scans, DAST. Local hooks are bypassable with `--no-verify`; branch-protected CI is the authority.
```text
pre-commit: secret scan + format
ci stages: SAST → dependency/image CVE scan → DAST
branch-protected CI is authority; local hooks are bypassable
```
- Scan the built image and fail before push on fixable HIGH or CRITICAL CVEs; sign image digests, not tags, with keyless OIDC. Provenance proves origin, not correctness.
```text
after build, before push:
  scan image; fail on fixable HIGH or CRITICAL CVE
  sign image digest with keyless OIDC, not tag
provenance proves origin, not correctness
```
- Run DAST from the OpenAPI spec for each role, and keep auth schemes and required headers in that spec. DAST still cannot validate business logic or ownership.
```text
for each role:
  run DAST against API using OpenAPI spec and role credentials
DAST cannot validate business logic or ownership
```

## Limit credentials and data access

- Enforce least privilege in the credential: a role without `INSERT` or `DELETE` cannot execute a bad write. Fail or alert loudly when a restricted credential is missing; never fall back to a privileged one.
```text
if restricted credential missing: fail or alert loudly
never fall back to privileged credential
enforce privileges in database role, not app logic alone
```
- Use separate migration and runtime logins; the runtime login gets read-only access, with write privileges and defaults for future tables revoked.
```text
migration login: schema changes only
runtime login: SELECT only
revoke INSERT, UPDATE, DELETE from runtime
future tables: revoked write by default
```
- A read-only grant can still `SELECT` every table; use narrower grants or row-level security for isolation.
```text
for tenant isolation:
  use narrower grants or row-level security bound to current user tenant
read-only grant can still SELECT every table
```
- Rotate secrets by replacing the source value, redeploying consumers, and proving the new works while the old fails; overlap credentials or use a key ring for zero downtime.
```text
rotate secret:
  add new value alongside old (key ring or overlap)
  redeploy consumers; verify new value works
  revoke old value; verify it fails
```

## Audit and retain data

- Collect and keep personal data only for a specified purpose and retention period; data you do not store cannot leak or be compelled.
```text
before collecting personal data:
  require specified purpose and retention period
  drop data once purpose ends
```
- Write audit rows atomically with the change, recording who did what to which resource and when; logs are for debugging, not audit.
```text
on sensitive change:
  atomically:
    update resource
    insert audit row(actor, action, resource, when)
never use logs as audit trail
```
- Keep audit rows to identifiers and context; log IDs rather than names or emails, and never copy passwords, tokens, or sensitive free text.
```text
audit row fields: actor_id, action, resource_id, context_ids, timestamp
never store names, emails, passwords, tokens, or sensitive free text
```
- Block `UPDATE` and `DELETE` on audit tables with a database trigger; use external append-only storage when you need tamper evidence against database owners.
```text
on update or delete of audit_log:
  database trigger raises error
tamper evidence against database owners → external append-only storage
```
- Purge PII from delivery payloads once processed, but keep pending and dead-letter rows.
```text
after delivery processed:
  set payload = null where processed_at is not null
never purge pending or dead-letter payloads
```
- Guard scheduled purges with an advisory lock and record each purge in the audit log in the same transaction, even when zero rows match.
```text
on scheduled purge:
  atomically:
    acquire advisory lock
    delete eligible rows
    insert audit row(actor=purge_job, count) even if count = 0
```
- Give retained audit rows their own purge and export policy; a purge is not a backup.
```text
audit retention policy: separate purge and export rules
purge is not a backup
```
