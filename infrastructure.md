# Infrastructure

## Set up cloud access

- Exchange a short-lived OIDC token for cloud credentials in CI; pin the trust policy to the issuer, audience, and exact repo, branch, or environment subject.
```json
{
  "Effect": "Allow",
  "Principal": { "Federated": "arn:aws:iam::<account-id>:oidc-provider/token.actions.githubusercontent.com" },
  "Action": "sts:AssumeRoleWithWebIdentity",
  "Condition": { "StringEquals": {
    "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
    "token.actions.githubusercontent.com:sub": "repo:<owner>/<repo>:ref:refs/heads/main"
  } }
}
```
```yaml
permissions:
  id-token: write
  contents: read
steps:
  - uses: aws-actions/configure-aws-credentials@0123456789abcdef0123456789abcdef01234567
    with:
      role-to-assume: arn:aws:iam::<account-id>:role/gha-deploy
      aws-region: us-east-1
```
- Remember that trust only permits role assumption; the permission policy bounds actions, so scope resource ARNs and keep `*` out unless required.
- Give the execution role only image pull, log write, and secret read; set budgets and alarms before spend with verified recipients.

## Run workloads

- Reference security groups instead of CIDR ranges between load balancer, app, and database; keep the database private.
```hcl
resource "aws_security_group_rule" "app_from_lb" {
  type                     = "ingress"
  from_port                = 3000
  to_port                  = 3000
  protocol                 = "tcp"
  security_group_id        = aws_security_group.app.id
  source_security_group_id = aws_security_group.lb.id
}
```
- Keep durable state in a managed database with backups and retention; generate credentials into a secret store and inject the connection string at runtime.
- Serialize startup migrations across replicas with an advisory lock or coordinator, and test rolling deploys for migration races.

## Manage infrastructure as code

- Use shared remote state with locking; never commit local state because it may contain secrets.
```hcl
terraform {
  backend "s3" {
    bucket       = "<state-bucket>"
    key          = "app/terraform.tfstate"
    region       = "us-east-1"
    use_lockfile = true
    encrypt      = true
  }
}
```
- Run format, init, validate, and plan in CI; exit code `2` means drift, and apply outside CI to limit blast radius.
```bash
terraform fmt -check -recursive
terraform init -lockfile=readonly
terraform validate
terraform plan -detailed-exitcode
```
- Import existing resources instead of recreating them; ignore fields owned by another process, and skip credential jobs for fork PRs without secrets.
