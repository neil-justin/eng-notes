# Infrastructure

## Cloud identity

- Never store long-lived cloud keys in CI; exchange a short-lived OIDC token for role credentials per run.
- Trust policy pins issuer, audience, and exact repo/branch/environment subject; a loose subject lets unrelated repos assume the role.
- Trust grants assumption only; the permission policy bounds actions. Apply least privilege, scope resource ARNs, and use `*` only where required.
- Tag artifacts with commit SHA or digest; digests are immutable, tags are mutable.
- Set budgets and alarms before spend; verify notification recipients, or alerts arrive nowhere.
- An OIDC provider alone grants nothing; a role and policy must exist.
- The execution role lets the platform agent pull images, write logs, and read secrets; the app itself gets no cloud permissions.

## Network & compute

- Public subnet routes to an internet gateway; a private subnet has no direct internet route.
- Reference security groups, not CIDRs, between LB/app/DB; only ingress reaches app port; database stays non-public.
- An L7 load balancer removes unhealthy targets; no targets produces a load-balancer `503`, not a timeout.
- Health checks gate routing, not app correctness; one public entry point limits exposure.
- Task definition declares what runs: image, resources, ports, environment, logs. The service keeps desired count and attaches the load balancer.
- Task `RUNNING` does not mean healthy or receiving traffic; grace period covers startup; read `stoppedReason` before redeploying.
- Ephemeral compute only runs; durable state belongs in a managed database with backups and retention. Zero backup retention is disposable-lab only.
- Generate database credentials into a secret store and inject the connection string at runtime; never bake it into image, template, output, or logs.
- Startup migrations across replicas need an advisory lock or migration coordinator; this serializes schema changes, not every task race.
- Without NAT, outbound-only tasks need public IPs; a deliberate tradeoff, not a production default.

## Infrastructure as code

- Plan compares desired config, recorded state, and live provider APIs.
- Import adopts existing resources instead of creating duplicates.
- Shared remote state with locking is required for CI and multiple appliers; state may contain secrets, so never commit local state.
- CI runs format, init, validate, and plan; plan exit code `2` means drift; apply outside CI to limit blast radius.
- Pin CLI and provider versions and commit the lockfile; a read-only lockfile in CI forces deterministic provider resolution.
- Explicitly ignore fields owned by another process (secret env vars, deployment image tag) or drift never converges.
- Fork PRs without secrets must skip jobs needing live credentials.
- Nested stack outputs wire logical IDs to physical IDs; stacks depend through outputs and teardown deletes dependents first.
- Templates referencing child templates by URL must be packaged to artifact storage before deploy.
- Conditions allow optional components to be skipped until a prerequisite exists.
- Manually created resources must be removed or imported before IaC owns them; cleanup must handle generated artifacts outside stack deletion.
- CI template lint is a safe gate; policy and security scans may be advisory when known noncompliance is accepted.
- Record measured cost and decisions; budgets need verified recipients and billing-export data, not estimates.
