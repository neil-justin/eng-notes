# Infrastructure

## Set up cloud access

- Never store long-lived cloud keys in CI; exchange a short-lived OIDC token for role credentials on each run.
```yaml
permissions: { id-token: write, contents: read }
steps:
  - uses: aws-actions/configure-aws-credentials@0123456789abcdef0123456789abcdef01234567
    with: { role-to-assume: arn:aws:iam::<account-id>:role/gha-deploy, aws-region: us-east-1 }
```
- Pin the trust policy to the issuer, audience, and exact repo, branch, or environment subject; a loose subject lets unrelated repos assume the role.
```json
{ "Effect": "Allow", "Principal": { "Federated": "arn:aws:iam::<account-id>:oidc-provider/token.actions.githubusercontent.com" }, "Action": "sts:AssumeRoleWithWebIdentity",
  "Condition": { "StringEquals": {
    "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
    "token.actions.githubusercontent.com:sub": "repo:<owner>/<repo>:ref:refs/heads/main" } } }
```
- Remember that the trust policy only permits role assumption; the permission policy bounds what the role can do. Scope resource ARNs and use `*` only where required.
```json
{
  "Effect": "Allow", "Action": ["s3:GetObject"],
  "Resource": "arn:aws:s3:::<bucket>/<prefix>/*"
}
```
- Give the execution role only image pull, log write, and secret read; the application itself gets no cloud permissions.
- Set budgets and alarms before spend, with verified recipients and billing-export data rather than estimates.

## Run workloads

- Reference security groups, not CIDRs, between load balancer, app, and database; only ingress reaches the app port, and the database stays private.
```hcl
resource "aws_security_group_rule" "app_from_lb" {
  type = "ingress"
  security_group_id = aws_security_group.app.id
  source_security_group_id = aws_security_group.lb.id
}
```
- When an L7 load balancer returns `503`, check target health before chasing timeouts; no healthy targets produce `503`.
```bash
aws elbv2 describe-target-health --target-group-arn <target-group-arn>
```
- A task in `RUNNING` may still be unhealthy or receiving no traffic; check health and `stoppedReason` before redeploying.
```bash
aws ecs describe-tasks --cluster <cluster> --tasks <task-arn> --query 'tasks[].{status:lastStatus,reason:stoppedReason}'
```
- Keep durable state in a managed database with backups and retention; zero backup retention is for disposable labs only.
- Generate database credentials into a secret store and inject the connection string at runtime; never bake it into images, templates, outputs, or logs.
- Serialize startup migrations across replicas with an advisory lock or coordinator; test a rolling deploy for migration races, and remember it does not protect other task races.
- Keep per-caller budgets and other mutable state in shared storage; process memory lets every replica grant the full allowance and resets on deploy.
- Accept `X-Forwarded-For` and `X-Forwarded-Proto` only from configured proxy addresses or CIDRs; enable forwarded-header handling only when that trust list is non-empty, since empty framework defaults trust every peer.
- Keep a shared edge cache TTL within the origin's invalidatable fresh window and omit `stale-while-revalidate` at the edge; version-key invalidation never reaches the edge, so a longer entry hides writes.
```http
Cache-Control: public, max-age=5, stale-while-revalidate=55
CDN-Cache-Control: public, max-age=5
```
- Compress only public cacheable GET/HEAD responses and send `Vary: Accept-Encoding` so shared caches keep encoded variants apart; leave authenticated and no-store responses uncompressed.

## Manage infrastructure as code

- Use shared remote state with locking for CI and multiple appliers; never commit local state because it may contain secrets.
```hcl
terraform {
  backend "s3" {
    use_lockfile = true
  }
}
```
- Run format, init, validate, and plan in CI; exit code `2` means drift, and apply outside CI to limit blast radius.
```bash
terraform fmt -check -recursive
terraform init -lockfile=readonly && terraform validate
terraform plan -detailed-exitcode  # exit 2 = drift; apply outside CI
```
- Pin CLI and provider versions and commit the lockfile; use a read-only lockfile in CI.
```bash
terraform providers lock -platform=linux_amd64 -platform=darwin_arm64
```
- Ignore fields owned by another process, such as secret environment variables or the deployment image tag, or drift never converges.
```hcl
lifecycle {
  ignore_changes = [task_definition]
}
```
- Fork pull requests without secrets must skip jobs that need live credentials.
```yaml
if: github.event_name == 'push' || github.event.pull_request.head.repo.full_name == github.repository
```
- Import existing resources instead of recreating them; import or remove manually created resources before IaC takes ownership, and clean up artifacts created outside the stack.
```bash
terraform import aws_s3_bucket.logs <bucket-name>
```
