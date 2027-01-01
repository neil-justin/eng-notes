# Cloud, IaC, and AWS

> **In short:** declare desired infrastructure in a template. The tool compares desired state with reality and reconciles the gap.

## IaC core

- **Imperative:** step-by-step script, such as a loop calling `run-instances` three times. Re-run duplicates resources.
- **Declarative:** desired end state, such as `count: 3`. Tool applies only the gap.
- **Idempotent:** re-applying a matching desired state is a no-op.
- **Drift:** real infrastructure diverged from declared state through console edits or manual deletes. Next apply reconciles by creating missing resources and deleting extras.
- IaC in git gives reviewable history. Declarative reconciliation makes environments reproducible.

## CloudFormation

- **Template:** YAML/JSON file declaring resources.
- **Stack:** one deployed copy of a template in one account and region. Dev and prod accounts have separate stacks.
- Failed stack updates roll back to the last working state by default.
- `DeletionPolicy`: `Retain` keeps a resource on stack delete, `Snapshot` deletes it and keeps a final snapshot, `Delete` is the default.
- Logical IDs let resources reference each other without hardcoded IDs. IDs resolve at deploy time, so the same template works across accounts and regions.
  - `!Ref AppSG` returns the primary ID or name. Examples: security-group ID, subnet ID, bucket name.
  - `!GetAtt MyBucket.Arn` returns a named attribute, such as an ARN or AvailabilityZone.
- **Change set:** preview of adds, modifies, and removes per resource before execution.
- `Replacement: True` means destroy and recreate. Replacing stateful resources such as RDS destroys data and causes downtime. Snapshot first and test in non-prod.

## Terraform core

- Provider block `provider "aws"` tells Terraform which cloud API, region, and credentials to use.
- `terraform plan` previews the diff. CloudFormation equivalent is change set.
- `terraform apply` executes changes.
- `.tf` files hold desired config.
- No automatic rollback. If apply fails halfway, created resources stay in state. Fix config and apply again.
- `lifecycle { prevent_destroy = true }` errors on any plan that would destroy the resource.

## State and collaboration

- State file `terraform.tfstate` maps declared resources to real AWS IDs and attributes. It is Terraform's ownership record.
- **Missing state:** Terraform thinks it owns nothing and does not scan AWS to adopt resources. Apply tries to create duplicates or hits name-uniqueness errors.
- AWS resources carry no built-in "managed by this config" marker. State is the only ownership record.
- Local state files on separate laptops diverge. A teammate with empty state creates duplicates.
- Store state in a shared remote backend such as S3 so every run reads the same map.
- State locking stops two applies from using the same state at once.

## Environments and reuse

- Share one template or config across environments through inputs: CloudFormation parameters or Terraform variables. Duplicated files drift when only one gets a fix.
- Terraform variable values live in `.tfvars` files, such as `terraform apply -var-file=prod.tfvars`.
- Each environment needs its own stack and Terraform state. Shared state causes resource name collisions, lets one environment modify or remove another's resources, and makes a destroy hit both.
- **Terraform module:** a directory of `.tf` files reused through a `source` path. Caller passes inputs and reads outputs.
- Read a module output as `module.<name>.<output_name>`, such as `module.app.bucket_name`.

## Secrets and deployment identity

- Store passwords and secrets in AWS Secrets Manager or SSM Parameter Store (`SecureString`). CloudFormation dynamic references and Terraform data sources fetch them at deploy time.
- Terraform state stores resource attributes in plaintext JSON, including passwords. Use an encrypted, access-restricted backend and never commit state to git.
- `sensitive = true` hides a variable in CLI output only. The value still lands in state.
- IAM follows least privilege: grant only actions and resources the deployment needs.
- CI/CD assumes an IAM role per run, such as GitHub OIDC, and gets short-lived credentials. No long-lived AWS access keys in CI secrets.

## CI/CD for IaC

- Pull requests run `terraform plan` or create a CloudFormation change set so reviewers see the diff.
- Production apply runs from the pipeline after manual approval, using a scoped IAM role and shared locked state.
- Laptop apply relies on local state and personal credentials. It risks duplicates and over-privileged access.
- A scheduled `plan` catches drift from console edits that bypass the pipeline.
