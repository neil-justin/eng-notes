# Cloud / IaC / AWS Notes

## IaC Core Concepts

- **Imperative** = step-by-step script (e.g. loop `run-instances` x3). Re-run duplicates resources.
- **Declarative** = desired end state (e.g. `count: 3`). Tool compares desired vs current, applies only the gap.
- **Idempotent** = re-applying same desired state leaves unchanged result (no-op when matched).
- **Drift** = real infra diverged from declared state (console edits, manual deletes). Next apply reconciles: creates missing, deletes extras.
- IaC in git gives reviewable history, but the bigger win is reproducible declarative reconciliation.

## AWS CloudFormation

- **Template** = text file (YAML/JSON) declaring resources.
- **Stack** = one deployed copy of a template in one account + region. Dev and prod accounts = separate stacks.
- Failed stack update rolls back to the last working state by default.
- `DeletionPolicy` controls what stack delete does to a resource: `Retain` keeps it running, `Snapshot` deletes it and keeps a final snapshot, `Delete` is the default.
- Resource logical IDs let resources reference each other without hardcoded IDs:
  - `!Ref AppSG` = primary ID/name (security-group ID, subnet ID, bucket name).
  - `!GetAtt MyBucket.Arn` = any named attribute (ARN, AvailabilityZone, etc.).
  - IDs resolved at deploy time, so same template works across accounts/regions.
- **Change set** = CloudFormation preview: add / modify / remove per resource before executing.
  - Watch `Replacement: True` — means resource is destroyed and recreated.
  - Replacing stateful resources (RDS) destroys data and causes downtime: snapshot/backup first, test in non-prod.

## Terraform Core

- **Provider block** (`provider "aws"`) tells Terraform which cloud API, region, and credentials to use.
- **`terraform plan`** = preview diff (CloudFormation equivalent: change set).
- **`terraform apply`** = execute changes.
- Terraform has no automatic rollback. If apply fails halfway, resources already created stay in state. Fix the config and apply again to continue.
- `lifecycle { prevent_destroy = true }` makes Terraform error on any plan that would destroy the resource.
- `.tf` files = desired config. **State file** (`terraform.tfstate`) = Terraform's ownership map: declared resource → real AWS ID + attributes.
- Missing state means Terraform thinks it owns nothing; it does not scan AWS to adopt resources, so apply tries to create duplicates or hits name-uniqueness errors.
- State is the only record of ownership because AWS resources carry no built-in "managed by this config" marker.

## Environments

- Share one template or Terraform config across environments through inputs (CloudFormation parameters, Terraform variables). Duplicated template files drift when only one gets a fix.
- Terraform variable values live in `.tfvars` files, for example `terraform apply -var-file=prod.tfvars`.
- Give each environment its own stack and its own Terraform state. Shared state causes logical resource name collisions, lets one environment's apply modify or remove another's resources, and makes a destroy hit both environments.
- A Terraform module is a directory of `.tf` files reused by calling it with a `source` path. The caller passes input variables and reads results back from outputs.

## Secrets

- Store database passwords and other secrets in AWS Secrets Manager or SSM Parameter Store (SecureString). CloudFormation dynamic references and Terraform data sources fetch them at deploy time.
- Terraform state stores resource attributes in plaintext JSON, including passwords. Keep state in an encrypted, access-restricted backend and never commit it to git.
- `sensitive = true` on a Terraform variable hides it in CLI output only. The value still lands in state.
- IAM credentials follow least privilege: grant only the actions and resources the deployment needs.
- CI/CD assumes an IAM role per run (for example GitHub OIDC) and receives short-lived credentials. This avoids storing long-lived AWS access keys in CI secrets.

## CI/CD for IaC

- Pull requests run `terraform plan` (or create a CloudFormation change set) so reviewers see the diff before merge.
- Production apply runs from the pipeline after a manual approval gate, using the pipeline's scoped IAM role and shared locked state. Laptop apply relies on local state and personal credentials, which risks duplicates and over-privileged access.
- A scheduled `plan` catches drift from console edits that bypass the pipeline.

## Shared Terraform state

- Local state files on separate laptops diverge. A teammate with an empty state file runs apply and Terraform creates duplicate resources because it thinks nothing exists.
- Teams store state in a shared remote backend (for example S3) so every run reads the same ownership map.
- State locking stops two applies from running against the same state at once and overwriting each other.
