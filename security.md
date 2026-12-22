# Security

## Authn, authz, ownership

- Check ownership as well as authentication and role before acting on a record.
- Use a generic `401` for login failure; return `403` for a wrong role and `404` for another owner's resource.
- Key rate limits and budgets to the authenticated subject, not to spoofable request headers.
- Keep stateless token lifetimes short and rotate the signing key to revoke all tokens; fail startup when the signing key is missing instead of falling back to a default.
- Send bearer tokens over HTTPS only and never log them; hash passwords with a salted slow KDF and verify in constant time.
- Bearer auth does not need CSRF protection; add CSRF checks if auth moves to cookies.

## Web hardening

- Set baseline headers on every response, including errors: `X-Content-Type-Options: nosniff`, HSTS, frame deny, strict CSP, `Referrer-Policy: no-referrer`, minimal Permissions-Policy; add `Cache-Control: no-store` on credential responses.
- Set HSTS explicitly at the TLS terminator or deployment layer; framework HSTS checks the request scheme and never fires behind a proxy.
- Allowlist any server-side fetch of a user-supplied URL to prevent SSRF.

## Supply chain & CI gates

- Pin third-party CI actions to full commit SHAs and images to digests; keep a readable version comment beside each pin.
- Use least-privilege CI jobs with run-scoped tokens: default read, package write only on the publish job, never publish from PRs or forks. Set `persist-credentials: false` on checkout.
- Run checks by stage: pre-commit secrets and format, SAST, dependency and image CVE scans, DAST. Local hooks are bypassable with `--no-verify`; branch-protected CI is the authority.
- Scan the built image and fail before push on fixable HIGH or CRITICAL CVEs; sign image digests, not tags, with keyless OIDC. Provenance proves origin, not correctness.
- Run DAST from the OpenAPI spec for each role, and keep auth schemes and required headers in that spec. DAST still cannot validate business logic or ownership.

## Least privilege & secrets

- Enforce least privilege in the credential: a role without `INSERT` or `DELETE` cannot execute a bad write. Fail or alert loudly when a restricted credential is missing; never fall back to a privileged one.
- Use separate migration and runtime logins; the runtime login gets read-only access, with write privileges and defaults for future tables revoked.
- Remember that a read-only grant can still `SELECT` every table; use narrower grants or row-level security for isolation.
- Rotate secrets by replacing the source value, redeploying consumers, and proving the new works while the old fails; overlap credentials or use a key ring for zero downtime.

## Audit & retention

- Collect and keep personal data only for a specified purpose and retention period; data you do not store cannot leak or be compelled.
- Write audit rows atomically with the change, recording who did what to which resource and when; logs are for debugging, not audit.
- Keep audit rows to identifiers and context; log IDs rather than names or emails, and never copy passwords, tokens, or sensitive free text.
- Block `UPDATE` and `DELETE` on audit tables with a database trigger; use external append-only storage when you need tamper evidence against database owners.
- Purge PII from delivery payloads once processed, but keep pending and dead-letter rows.
- Guard scheduled purges with an advisory lock and record each purge in the audit log in the same transaction, even when zero rows match.
- Give retained audit rows their own purge and export policy; a purge is not a backup.
