# Troubleshooting

## Troubleshooting approach

When troubleshooting Terraform or cloud infrastructure, start with the symptom and work through the stack progressively.

```text
Symptom
   |
   v
Impact
   |
   v
Recent changes
   |
   v
Terraform syntax
   |
   v
Terraform configuration
   |
   v
Provider
   |
   v
Cloud API
   |
   v
IAM / Network
   |
   v
State
   |
   v
Mitigation
   |
   v
Root cause
```

The priority during a production incident is to understand user impact and restore service safely before completing the full root cause analysis.

## Terraform command not found

Check whether Terraform is available:

```powershell
terraform version
```

If Terraform is not installed on Windows:

```powershell
winget install Hashicorp.Terraform
```

After installation, close and reopen PowerShell.

Then verify:

```powershell
terraform version
```

## Terraform initialization

Run:

```bash
terraform init
```

Expected result:

```text
Terraform has been successfully initialized!
```

If provider or module configuration changes, reinitialize with:

```bash
terraform init -upgrade
```

## Invalid HCL syntax

Typical errors may include:

```text
Invalid single-argument block definition
```

or:

```text
Missing attribute separator
```

Run:

```bash
terraform fmt -recursive
terraform validate
```

Typical causes include:

- missing newlines
- missing braces
- malformed module blocks
- several attributes incorrectly written on one line
- invalid references

## Terraform formatting failure

Check formatting with:

```bash
terraform fmt -check -recursive
```

Automatically correct formatting with:

```bash
terraform fmt -recursive
```

Then check the modified files:

```bash
git status
```

## Terraform validation failure

Run:

```bash
terraform validate
```

Validation errors often identify the affected file and line number.

Check:

- variable definitions
- module syntax
- output references
- provider configuration
- resource arguments

## Remove local Terraform cache

On Windows:

```powershell
Remove-Item -Recurse -Force .terraform
terraform init
```

On Linux:

```bash
rm -rf .terraform
terraform init
```

This can help when local provider or module cache data becomes inconsistent.

Do not remove production Terraform state unless you fully understand the impact.

## Provider version issues

Check:

```text
.terraform.lock.hcl
```

The lock file records the selected provider versions.

Verify provider information with:

```bash
terraform providers
```

If an upgrade is intentionally required:

```bash
terraform init -upgrade
```

Then review the changes to:

```text
.terraform.lock.hcl
```

before committing them.

## GitHub Actions failure

If GitHub Actions fails, reproduce the same checks locally.

Run:

```bash
terraform fmt -check -recursive
terraform init -backend=false
terraform validate
```

Also verify:

```bash
terraform version
```

Then compare the local version with the version configured in:

```text
.github/workflows/terraform-ci.yml
```

## CI passes locally but fails remotely

Possible causes include:

- different Terraform versions
- different provider versions
- missing files
- incorrect repository paths
- case sensitivity
- files not committed
- workflow syntax errors

Check:

```bash
git status
```

Then:

```bash
git log --oneline -5
```

Confirm the expected files exist in GitHub.

## AWS authentication errors

The current CI workflow validates Terraform and does not require real AWS credentials.

However, commands such as:

```bash
terraform plan
```

or:

```bash
terraform apply
```

may require AWS authentication.

Check AWS identity with:

```powershell
aws sts get-caller-identity
```

Never commit AWS credentials to Git.

## AWS credentials

Credentials should be supplied through secure mechanisms such as:

- AWS CLI profiles
- environment variables
- temporary credentials
- IAM roles
- OIDC federation
- CI secret management

Do not place credentials directly inside Terraform files.

## State troubleshooting

Terraform state maps configuration to deployed infrastructure.

Useful commands include:

```bash
terraform state list
terraform state show RESOURCE
```

State should be treated as sensitive operational data.

Production state should normally use:

- remote backend
- encryption
- locking
- restricted access
- backup/versioning

## Module troubleshooting

List installed modules and providers with:

```bash
terraform providers
```

If a module changes:

```bash
terraform init
terraform validate
```

Check that the module path is correct.

Example:

```hcl
module "network" {
  source = "./modules/network"
}
```

## Git troubleshooting

Check repository state:

```bash
git status
```

Review changes:

```bash
git diff
```

Review commits:

```bash
git log --oneline --graph --decorate -10
```

Check remote configuration:

```bash
git remote -v
```

## Safe troubleshooting principle

Avoid immediately applying changes while investigating.

Prefer:

```text
Observe
   |
   v
Validate
   |
   v
Understand
   |
   v
Plan
   |
   v
Review
   |
   v
Apply
```

This reduces the risk of creating additional infrastructure changes during troubleshooting.

## Useful validation sequence

A practical sequence is:

```bash
terraform fmt -check -recursive
terraform init
terraform validate
terraform plan
```

For CI-only syntax validation:

```bash
terraform fmt -check -recursive
terraform init -backend=false
terraform validate
```

## Incident principle

For production infrastructure:

```text
Detect
  |
  v
Assess impact
  |
  v
Stabilize
  |
  v
Restore
  |
  v
Communicate
  |
  v
Root Cause Analysis
  |
  v
Corrective actions
```

A safe rollback or mitigation may be more important than proving the root cause during the active outage.