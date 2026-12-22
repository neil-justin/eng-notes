# Infrastructure

## Set up cloud access

- Never store long-lived cloud keys in CI; exchange a short-lived OIDC token for role credentials on each run.
```text
on ci run:
  request short-lived OIDC token
  exchange token for role credentials
  never store long-lived cloud keys
```
- Pin the trust policy to the issuer, audience, and exact repo, branch, or environment subject; a loose subject lets unrelated repos assume the role.
```text
trust policy:
  require issuer = CI OIDC issuer
  require audience = sts.amazonaws.com
  require subject = exact repo + branch or environment
```
- Remember that the trust policy only permits role assumption; the permission policy bounds what the role can do. Scope resource ARNs and use `*` only where required.
```text
permission policy:
  allow only required actions on exact resource ARNs
  use * only where unavoidable
```
- Give the execution role only image pull, log write, and secret read; the application itself gets no cloud permissions.
```text
execution role: allow image pull, log write, secret read only
app runtime: no cloud permissions
```
- Set budgets and alarms before spend, with verified recipients and billing-export data rather than estimates.
```text
before spend:
  set budget and alarms with verified recipients
  base amounts on billing export, not estimates
```

## Run workloads

- Reference security groups, not CIDRs, between load balancer, app, and database; only ingress reaches the app port, and the database stays private.
```text
network rules:
  LB → app: allow app port, reference app security group
  app → DB: allow DB port, reference DB security group
  DB: no public ingress
```
- When an L7 load balancer returns `503`, check target health before chasing timeouts; no healthy targets produce `503`.
```text
on L7 load balancer 503:
  check target health before timeouts
  if no healthy targets: fix health or registration
```
- A task in `RUNNING` may still be unhealthy or receiving no traffic; check health and `stoppedReason` before redeploying.
```text
on unhealthy task in RUNNING:
  check target health and stoppedReason
  then decide whether to redeploy
```
- Keep durable state in a managed database with backups and retention; zero backup retention is for disposable labs only.
```text
durable state → managed database with backups + retention
zero backup retention only for disposable labs
```
- Generate database credentials into a secret store and inject the connection string at runtime; never bake it into images, templates, outputs, or logs.
```text
on database provision:
  generate credentials into secret store
  inject connection string at runtime
  never write to image, template, output, or log
```
- Serialize startup migrations across replicas with an advisory lock or coordinator; test a rolling deploy for migration races, and remember it does not protect other task races.
```text
on startup migration:
  acquire advisory lock or coordinator lease
  run migrations; release
test rolling deploy for migration races
does not protect non-migration task races
```

## Manage infrastructure as code

- Use shared remote state with locking for CI and multiple appliers; never commit local state because it may contain secrets.
```text
terraform state:
  shared remote backend with locking
  never commit local state; it may contain secrets
```
- Run format, init, validate, and plan in CI; exit code `2` means drift, and apply outside CI to limit blast radius.
```text
ci infra check:
  format check, init with read-only lockfile, validate, plan
  plan exit code 2 means drift
apply outside CI to limit blast radius
```
- Pin CLI and provider versions and commit the lockfile; use a read-only lockfile in CI.
```text
pin CLI and provider versions
commit generated lockfile
CI uses lockfile read-only
```
- Ignore fields owned by another process, such as secret environment variables or the deployment image tag, or drift never converges.
```text
managed resource:
  if another process owns a field (secret values, deploy image tag): ignore_changes
```
- Fork pull requests without secrets must skip jobs that need live credentials.
```text
job needs live credentials:
  run only for push or same-repo PR
  skip fork PRs without secrets
```
- Import existing resources instead of recreating them; import or remove manually created resources before IaC takes ownership, and clean up artifacts created outside the stack.
```text
existing resource:
  bring into state, or remove before IaC owns it
  never recreate over it
clean up artifacts created outside stack
```
