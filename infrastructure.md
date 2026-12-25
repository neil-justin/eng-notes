# Infrastructure

## Set up cloud access

- Never store long-lived cloud keys in CI.
- Exchange a short-lived OIDC token for role credentials on each run.
```yaml
permissions: { id-token: write, contents: read }
steps:
  - uses: aws-actions/configure-aws-credentials@0123456789abcdef0123456789abcdef01234567
    with: { role-to-assume: arn:aws:iam::<account-id>:role/gha-deploy, aws-region: us-east-1 }
```
- Pin the trust policy to the issuer, audience, and exact repo, branch, or environment subject.
```json
{ "Effect": "Allow", "Principal": { "Federated": "arn:aws:iam::<account-id>:oidc-provider/token.actions.githubusercontent.com" }, "Action": "sts:AssumeRoleWithWebIdentity",
  "Condition": { "StringEquals": {
    "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
    "token.actions.githubusercontent.com:sub": "repo:<owner>/<repo>:ref:refs/heads/main" } } }
```
- A loose subject lets unrelated repos assume the role.
- The trust policy permits only role assumption.
- The permission policy bounds what the role can do.
- Scope resource ARNs and use `*` only where required.
```json
{
  "Effect": "Allow", "Action": ["s3:GetObject"],
  "Resource": "arn:aws:s3:::<bucket>/<prefix>/*"
}
```
- Give the execution role only image pull, log write, and secret read.
- The application itself gets no cloud permissions.
- Set budgets and alarms before spend, with verified recipients and billing-export data rather than estimates.

## Run workloads

- Reference security groups, not CIDRs, between load balancer, app, and database.
```hcl
resource "aws_security_group_rule" "app_from_lb" {
  type = "ingress"
  security_group_id = aws_security_group.app.id
  source_security_group_id = aws_security_group.lb.id
}
```
- Only ingress reaches the app port.
- The database stays private.
- When an L7 load balancer returns `503`, check target health before chasing timeouts.
```bash
aws elbv2 describe-target-health --target-group-arn <target-group-arn>
```
- No healthy targets produce `503`.
- A task in `RUNNING` may still be unhealthy or receiving no traffic.
- Check health and `stoppedReason` before redeploying.
```bash
aws ecs describe-tasks --cluster <cluster> --tasks <task-arn> --query 'tasks[].{status:lastStatus,reason:stoppedReason}'
```
- Keep durable state in a managed database with backups and retention.
- Zero backup retention is for disposable labs only.
- Generate database credentials into a secret store and inject the connection string at runtime.
- Never bake the connection string into images, templates, outputs, or logs.
- Serialize startup migrations across replicas with an advisory lock or coordinator.
- Test a rolling deploy for migration races.
- The migration lock does not protect other task races.
- Keep per-caller budgets and other mutable state in shared storage.
- Process memory lets every replica grant the full allowance and resets on deploy.
- Accept `X-Forwarded-For` and `X-Forwarded-Proto` only from configured proxy addresses or CIDRs.
- Enable forwarded-header handling only when that trust list is non-empty, since empty framework defaults trust every peer.
- Keep a shared edge cache TTL within the origin's invalidatable fresh window.
```http
Cache-Control: public, max-age=5, stale-while-revalidate=55
CDN-Cache-Control: public, max-age=5
```
- Omit `stale-while-revalidate` at the edge.
- Version-key invalidation never reaches the edge, so a longer entry hides writes.
- Compress only public cacheable GET/HEAD responses.
- Send `Vary: Accept-Encoding` so shared caches keep encoded variants apart.
- Leave authenticated and no-store responses uncompressed.

## Manage infrastructure as code

- Use shared remote state with locking for CI and multiple appliers.
```hcl
terraform {
  backend "s3" {
    use_lockfile = true
  }
}
```
- Never commit local state because it may contain secrets.
- Run format, init, validate, and plan in CI.
```bash
terraform fmt -check -recursive
terraform init -lockfile=readonly && terraform validate
terraform plan -detailed-exitcode  # exit 2 = drift; apply outside CI
```
- Exit code `2` means drift.
- Apply outside CI to limit blast radius.
- Pin CLI and provider versions and commit the lockfile.
```bash
terraform providers lock -platform=linux_amd64 -platform=darwin_arm64
```
- Use a read-only lockfile in CI.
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
- Import existing resources instead of recreating them.
```bash
terraform import aws_s3_bucket.logs <bucket-name>
```
- Import or remove manually created resources before IaC takes ownership.
- Clean up artifacts created outside the stack.
