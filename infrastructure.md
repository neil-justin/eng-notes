# Infrastructure

## Cloud identity

- Never store long-lived cloud keys in CI; exchange a short-lived OIDC token for role credentials on each run.
- Pin the trust policy to the issuer, audience, and exact repo, branch, or environment subject; a loose subject lets unrelated repos assume the role.
- The trust policy only permits role assumption; the permission policy bounds what the role can do. Scope resource ARNs and use `*` only where required.
- Give the execution role only image pull, log write, and secret read; the application itself gets no cloud permissions.
- Set budgets and alarms before spend, with verified recipients and billing-export data rather than estimates.

## Network & compute

- Reference security groups, not CIDRs, between load balancer, app, and database; only ingress reaches the app port, and the database stays private.
- An L7 load balancer with no healthy targets returns `503`; check target health before chasing timeouts.
- A task in `RUNNING` may still be unhealthy or receiving no traffic; check health and `stoppedReason` before redeploying.
- Keep durable state in a managed database with backups and retention; zero backup retention is for disposable labs only.
- Generate database credentials into a secret store and inject the connection string at runtime; never bake it into images, templates, outputs, or logs.
- Serialize startup migrations across replicas with an advisory lock or coordinator; it does not protect other task races.

## Infrastructure as code

- Use shared remote state with locking for CI and multiple appliers; never commit local state because it may contain secrets.
- Run format, init, validate, and plan in CI; exit code `2` means drift, and apply outside CI to limit blast radius.
- Pin CLI and provider versions and commit the lockfile; use a read-only lockfile in CI.
- Ignore fields owned by another process, such as secret environment variables or the deployment image tag, or drift never converges.
- Fork pull requests without secrets must skip jobs that need live credentials.
- Import existing resources instead of recreating them; import or remove manually created resources before IaC takes ownership, and clean up artifacts created outside the stack.
