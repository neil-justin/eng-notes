# Infrastructure

## Set up cloud access

- Never store long-lived cloud keys in CI; exchange a short-lived OIDC token each run.
```yaml
permissions: { id-token: write, contents: read }
steps:
  - uses: aws-actions/configure-aws-credentials@0123456789abcdef0123456789abcdef01234567
    with: { role-to-assume: arn:aws:iam::<account-id>:role/gha-deploy, aws-region: us-east-1 }
```
- Pin the trust policy to issuer, audience, and exact repo, branch, or environment subject.
```json
{ "Effect": "Allow", "Principal": { "Federated": "arn:aws:iam::<account-id>:oidc-provider/token.actions.githubusercontent.com" }, "Action": "sts:AssumeRoleWithWebIdentity",
  "Condition": { "StringEquals": {
    "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
    "token.actions.githubusercontent.com:sub": "repo:<owner>/<repo>:ref:refs/heads/main" } } }
```
- Keep the trust policy assumption-only; bound role capabilities in the permission policy.
```json
{
  "Effect": "Allow", "Action": ["s3:GetObject"],
  "Resource": "arn:aws:s3:::<bucket>/<prefix>/*"
}
```
- Give the execution role only image pull, log write, and secret read; the app gets no cloud permissions.
- Set budgets and alarms before spend, with verified recipients and actual billing data.

## Run workloads

- Reference security groups, not CIDRs, between load balancer, app, and database.
```hcl
resource "aws_security_group_rule" "app_from_lb" {
  type = "ingress"
  security_group_id = aws_security_group.app.id
  source_security_group_id = aws_security_group.lb.id
}
```
- Keep the database private.
- When an L7 load balancer returns `503`, check target health before chasing timeouts.
```bash
aws elbv2 describe-target-health --target-group-arn <target-group-arn>
```
- A `RUNNING` task may still be unhealthy; check health and `stoppedReason` before redeploying.
```bash
aws ecs describe-tasks --cluster <cluster> --tasks <task-arn> --query 'tasks[].{status:lastStatus,reason:stoppedReason}'
```
- Keep durable state in a managed database with backups and retention; zero backup retention is for labs only.
- Generate database credentials into a secret store and inject the connection string at runtime.
- Never bake the connection string into images, templates, outputs, or logs.
- Serialize startup migrations across replicas with an advisory lock or coordinator.
- Test a rolling deploy for migration races; the lock does not protect other task races.
- Keep per-caller budgets and mutable state in shared storage; process memory resets on deploy.
- Accept forwarded headers only from configured proxy addresses or CIDRs.
- Enable forwarded-header handling only when that trust list is non-empty.
- Keep a shared edge cache TTL within the origin's invalidatable fresh window; omit `stale-while-revalidate` at the edge.
```http
Cache-Control: public, max-age=5, stale-while-revalidate=55
CDN-Cache-Control: public, max-age=5
```
- Compress only public cacheable GET/HEAD responses, with `Vary: Accept-Encoding`.
- Leave authenticated and no-store responses uncompressed.

## Manage infrastructure as code

- Use shared remote state with locking; never commit local state because it may contain secrets.
```hcl
terraform {
  backend "s3" {
    use_lockfile = true
  }
}
```
- Run format, init, validate, and plan in CI, treat exit `2` as drift, and apply outside CI.
```bash
terraform fmt -check -recursive
terraform init -lockfile=readonly && terraform validate
terraform plan -detailed-exitcode  # exit 2 = drift; apply outside CI
```
- Pin CLI and provider versions and commit the lockfile; use a read-only lockfile in CI.
```bash
terraform providers lock -platform=linux_amd64 -platform=darwin_arm64
```
- Ignore fields owned by another process, or drift never converges.
```hcl
lifecycle {
  ignore_changes = [task_definition]
}
```
- Fork pull requests without secrets must skip credentialed jobs.
```yaml
if: github.event_name == 'push' || github.event.pull_request.head.repo.full_name == github.repository
```
- Import existing resources and clean up resources created outside the stack.
```bash
terraform import aws_s3_bucket.logs <bucket-name>
```
