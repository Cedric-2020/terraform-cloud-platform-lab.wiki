# Validation and CI

## Local validation

Before pushing Terraform changes, run:

```bash
terraform fmt -recursive
terraform init
terraform validate
```

Expected validation result:

```text
Success! The configuration is valid.
```

## Formatting

Terraform formatting can be checked with:

```bash
terraform fmt -check -recursive
```

This ensures consistent HCL formatting across the repository.

## Initialization

Terraform initialization downloads the required providers and modules.

Run:

```bash
terraform init
```

For CI validation without configuring a real backend:

```bash
terraform init -backend=false
```

## Validation

Run:

```bash
terraform validate
```

This checks the Terraform configuration for:

- invalid HCL syntax
- invalid references
- module configuration issues
- provider configuration issues
- structural errors

## GitHub Actions

The repository contains the following workflow:

```text
.github/workflows/terraform-ci.yml
```

The workflow runs automatically on:

- push to `main`
- pull requests

## CI workflow

```text
Git push / Pull Request
        |
        v
GitHub Actions
        |
        +--> terraform fmt -check
        |
        +--> terraform init -backend=false
        |
        +--> terraform validate
        |
        v
Pass / Fail
```

## Why there is no automatic apply

The current CI pipeline validates infrastructure code but does not automatically deploy it.

This is intentional.

A production deployment pipeline would normally require:

- authenticated cloud access
- protected environments
- approval gates
- remote Terraform state
- state locking
- Terraform plan review
- security scanning
- controlled apply stages
- rollback procedures

## Recommended production workflow

```text
Developer change
      |
      v
Pull Request
      |
      v
terraform fmt
      |
      v
terraform validate
      |
      v
Security checks
      |
      v
terraform plan
      |
      v
Review / Approval
      |
      v
terraform apply
```

## Terraform provider lock file

Terraform generates:

```text
.terraform.lock.hcl
```

This file records the selected provider versions.

It is recommended to commit this file so that local development and CI use consistent provider versions.

## CI troubleshooting

If GitHub Actions fails, reproduce the same checks locally:

```bash
terraform fmt -check -recursive
terraform init -backend=false
terraform validate
```

Also verify the local Terraform version:

```bash
terraform version
```

Then compare it with the version configured in:

```text
.github/workflows/terraform-ci.yml
```

## Future CI improvements

Planned improvements include:

- TFLint
- Checkov
- Terraform plan
- policy-as-code
- cost estimation
- pull request comments
- drift detection
- security validation
- approval gates
- controlled deployment stages