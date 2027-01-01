# Cloud / IaC / AWS notes

## IaC core concepts

- Imperative: step-by-step script (e.g. loop `run-instances` x3). Re-run duplicates resources.
- Declarative: desired end state (e.g. `count: 3`). Tool compares desired vs current and applies only the gap.
- Idempotent: re-applying the same desired state leaves the result unchanged (no-op when matched).
- Drift: real infra diverged from declared state (console edits, manual deletes). Next apply reconciles by creating missing resources and deleting extras.
- IaC in git gives reviewable history; declarative reconciliation makes environments reproducible.

## AWS CloudFormation

- Template: text file (YAML/JSON) declaring resources.
- Stack: one deployed copy of a template in one account and region. Dev and prod accounts are separate stacks.
- Failed stack updates roll back to the last working state by default.
- `DeletionPolicy` controls what stack delete does to a resource: `Retain` keeps it running, `Snapshot` deletes it and keeps a final snapshot, `Delete` is the default.
- Logical IDs let resources reference each other without hardcoded IDs:
  - `!Ref AppSG` returns the primary ID or name (security-group ID, subnet ID, bucket name).
  - `!GetAtt MyBucket.Arn` returns any named attribute (ARN, AvailabilityZone, etc.).
  - IDs resolve at deploy time, so the same template works across accounts and regions.
- Change set: CloudFormation preview showing add, modify, or remove per resource before execution.
  - Watch `Replacement: True`, which means the resource is destroyed and recreated.
  - Replacing stateful resources such as RDS destroys data and causes downtime. Snapshot or back it up first and test in non-prod.

## Terraform core

- Provider block (`provider "aws"`) tells Terraform which cloud API, region, and credentials to use.
- `terraform plan` previews the diff. CloudFormation equivalent: change set.
- `terraform apply` executes changes.
- Terraform has no automatic rollback. If apply fails halfway, resources already created stay in state. Fix the config and apply again to continue.
- `lifecycle { prevent_destroy = true }` makes Terraform error on any plan that would destroy the resource.
- `.tf` files hold the desired config.

## State and collaboration

- State file (`terraform.tfstate`) maps declared resources to real AWS IDs and attributes. It is Terraform's ownership record.
- Missing state means Terraform thinks it owns nothing and does not scan AWS to adopt resources. Apply tries to create duplicates or hits name-uniqueness errors.
- AWS resources carry no built-in "managed by this config" marker, so state is the only record of ownership.
- Local state files on separate laptops diverge. A teammate with an empty state file runs apply and creates duplicate resources because it thinks nothing exists.
- Teams store state in a shared remote backend (e.g. S3) so every run reads the same ownership map.
- State locking stops two applies from running against the same state at once and overwriting each other.

## Environments and reuse

- Share one template or Terraform config across environments through inputs (CloudFormation parameters, Terraform variables). Duplicated template files drift when only one gets a fix.
- Terraform variable values live in `.tfvars` files, e.g. `terraform apply -var-file=prod.tfvars`.
- Give each environment its own stack and Terraform state. Shared state causes logical resource name collisions, lets one environment's apply modify or remove another's resources, and makes a destroy hit both environments.
- A Terraform module is a directory of `.tf` files reused by calling it with a `source` path. The caller passes input variables and reads results from outputs.
  - Callers read an output as `module.<name>.<output_name>`, for example `module.app.bucket_name`.

## Secrets and deployment identity

- Store database passwords and other secrets in AWS Secrets Manager or SSM Parameter Store (SecureString). CloudFormation dynamic references and Terraform data sources fetch them at deploy time.
- Terraform state stores resource attributes in plaintext JSON, including passwords. Keep state in an encrypted, access-restricted backend and never commit it to git.
- `sensitive = true` on a Terraform variable hides it in CLI output only. The value still lands in state.
- IAM credentials follow least privilege: grant only the actions and resources the deployment needs.
- CI/CD assumes an IAM role per run (e.g. GitHub OIDC) and receives short-lived credentials. This avoids storing long-lived AWS access keys in CI secrets.

## CI/CD for IaC

- Pull requests run `terraform plan` or create a CloudFormation change set so reviewers see the diff before merge.
- Production apply runs from the pipeline after a manual approval gate, using the pipeline's scoped IAM role and shared locked state. Laptop apply relies on local state and personal credentials, which risks duplicates and over-privileged access.
- A scheduled `plan` catches drift from console edits that bypass the pipeline.
