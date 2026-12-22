# Security

## Authn, authz, ownership

- Authentication is who; authorization is role; ownership is may act on record. Role check never replaces ownership check.
- Missing ownership check leaves IDOR even when every route requires authentication.
- Return `401` for authentication failure, `403` for wrong role, `404` for another owner's resource.
- Login failures use the same generic `401` for unknown account and wrong password.
- Key rate limits and budgets to the authenticated subject, not spoofable request headers.
- Stateless signed tokens cannot be revoked before expiry; short lifetime limits exposure, rotating the signing key invalidates all.
- Missing signing key must fail startup; never fall back to a default.
- Bearer tokens are credentials: HTTPS only, never log.
- Hash passwords with a salted slow KDF and constant-time verify.
- CSRF is a cookie-session problem: browsers do not auto-attach `Authorization: Bearer`; if auth moves to cookies, add CSRF protection.

## Web hardening

- Security headers harden browser interpretation; they fix no server-side bug and do not replace authorization.
- Baseline headers on every response, including errors: `nosniff`, HSTS, frame deny, strict CSP, `no-referrer`, minimal Permissions-Policy; `Cache-Control: no-store` for credentials.
- Behind a TLS-terminating proxy the app sees plain HTTP, so framework HSTS gated on request scheme never fires; emit HSTS explicitly in deployment and skip it in local dev.
- HSTS protects only after the first HTTPS response and does not encrypt; CSP breaks pages loading their own scripts/styles, so scope exemptions narrowly.
- Any server fetch of a user-supplied URL needs an allowlist (SSRF).
- OWASP Top 10 is a routing map: each risk belongs to a different layer.

## Supply chain & CI gates

- Pin third-party CI actions to a full commit SHA; pin images to digests when ready; tags are movable pointers.
- Keep a readable version comment beside each SHA or digest so automated bumps stay reviewable.
- Least privilege per CI job: default read; package write only on the publishing job; never publish images from pull requests or forks.
- Prefer run-scoped tokens over stored personal access tokens or registry passwords; set `persist-credentials: false` on checkout.
- Pinned versions need automated bump PRs: cooldown for version bumps, skip for security updates; bot PRs still pass CI and review.
- Security checks are tripwires at distinct stages: pre-commit format/secrets, SAST code patterns, dependency/container CVE scans, DAST runtime HTTP. No single gate sees everything.
- Local hooks catch leaks and format before commit but are opt-in and bypassable (`--no-verify`); branch-protected CI checks are authoritative.
- Scan the built image and fail on fixable HIGH/CRITICAL CVEs before push.
- Sign image digests, not tags; keyless OIDC signing records workflow and exact bytes. Provenance proves origin, not bug-free.
- Point DAST at the OpenAPI spec and run it per role (anonymous, each authenticated role); it still cannot validate business logic or ownership.
- OpenAPI must declare auth schemes and required headers; undocumented or misdescribed routes are invisible to clients and scanners.

## Least privilege & secrets

- Least privilege lives in the credential, not code review: a role without `INSERT`/`DELETE` cannot execute a bad write.
- Separate the migration/writer login from the runtime read-only login; revoke write privileges explicitly, including default privileges for future tables.
- A read-only grant limits writes, not visibility: it can `SELECT` every table. Use narrower grants or row-level security for data isolation.
- A missing restricted credential must fail or alert loudly; never silently fall back to a privileged one.
- Secret rotation has four proofs: replace at source, redeploy the consumer, prove the new value works, prove the old value fails.
- Rotating a database password and rotating a token signing key have different blast radii; zero-downtime rotation needs overlapping credentials or a key ring.

## Audit & retention

- Audit is not logs: logs debug and expire; audit rows answer who did what to which resource, when, with correlation id, atomically with change.
- Keep audit rows lean: identifiers and context only. Never copy names, emails, passwords, tokens, or sensitive free-text fields.
- Enforce append-only at the database layer with a trigger blocking `UPDATE`/`DELETE`; owners can still drop or restore it. Use external append-only storage for tamper evidence.
- Log IDs instead of names or emails; keep PII in delivery payloads only while pending; purge processed payloads, never pending or dead-letter rows.
- Retention purge writes its own audit row (counts and cutoffs) in the same transaction, even when zero rows match.
- Guard scheduled purges with a database advisory lock; a purge is not a backup, and retained audit rows need their own purge/export policy.
