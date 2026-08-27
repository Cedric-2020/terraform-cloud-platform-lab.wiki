# Security and Hardening

## Security objectives

The infrastructure should be designed around the following principles:

- least privilege
- defense in depth
- minimal exposure
- encrypted data
- secure secrets handling
- controlled network flows
- auditable changes
- reproducible deployments

## IAM

Production infrastructure should use least-privilege IAM policies.

Avoid:

- wildcard permissions
- long-lived access keys
- shared credentials
- administrator access for CI

Prefer:

- IAM roles
- short-lived credentials
- OIDC federation
- scoped policies
- separate identities for CI/CD

## Network security

The current lab only creates the VPC and subnets.

Future iterations should add:

- security groups
- controlled ingress
- controlled egress
- private workloads
- restricted administrative access
- VPC endpoints where appropriate

Example target principle:

```text
Internet
   |
   v
Load Balancer
   |
   v
Application Tier
   |
   v
Private Services
```

Only required flows should be allowed.

## Security groups

Security groups should follow a deny-by-default mindset.

Examples:

```text
Internet
   |
   +--> HTTPS 443
           |
           v
       Load Balancer
           |
           +--> Application port
                     |
                     v
                 Private workload
```

Avoid opening:

```text
0.0.0.0/0
```

unless there is a clear functional requirement.

## Secrets management

Secrets should never be stored directly in:

- Terraform source files
- Git repositories
- README files
- CI logs
- plain-text variable files

Prefer:

- AWS Secrets Manager
- AWS Systems Manager Parameter Store
- HashiCorp Vault
- CI/CD secret stores

## Terraform state security

Terraform state may contain sensitive infrastructure information.

Production state should use:

- remote backend
- encryption at rest
- access controls
- versioning
- state locking
- audit logging

Example target architecture:

```text
Terraform
   |
   v
Remote State Backend
   |
   +--> Encryption
   +--> Locking
   +--> Versioning
   +--> Restricted IAM
```

## Repository security

The repository should never contain:

```text
*.tfstate
*.tfstate.*
*.tfvars
credentials
private keys
API tokens
cloud secrets
```

The `.gitignore` file helps prevent accidental commits.

However, `.gitignore` is not a security control by itself.

Secrets should never be created inside the repository in the first place.

## CI/CD security

The CI pipeline should follow these principles:

- minimal permissions
- pinned actions
- no static cloud credentials
- protected environments
- pull request review
- security scanning
- auditability

For cloud authentication, OIDC federation is preferred over permanent access keys.

## Infrastructure scanning

Future CI improvements should include:

### TFLint

Used for Terraform quality and provider-specific checks.

```bash
tflint
```

### Checkov

Used for Infrastructure as Code security scanning.

```bash
checkov -d .
```

### Terraform validation

```bash
terraform validate
```

## Policy as Code

Future iterations may introduce tools such as:

- Open Policy Agent
- Conftest
- Sentinel
- cloud-native policies

Example policy goals:

- prevent public storage buckets
- reject overly permissive security groups
- require encryption
- enforce mandatory tags
- restrict approved regions

## Resource tagging

Production resources should include standard tags.

Example:

```hcl
tags = {
  Environment = var.environment
  ManagedBy   = "Terraform"
  Project     = "cloud-platform-lab"
}
```

Additional useful tags may include:

```text
Owner
CostCenter
Application
Criticality
DataClassification
```

## Logging and audit

A production architecture should support:

- CloudTrail
- VPC Flow Logs
- centralized logs
- infrastructure change audit
- CI/CD audit trail

The goal is to answer:

```text
Who changed what?
When?
Why?
From where?
What was the impact?
```

## Hardening approach

A practical hardening workflow is:

```text
Inventory
   |
   v
Baseline
   |
   v
Identify gaps
   |
   v
Prioritize
   |
   v
Remediate
   |
   v
Validate
   |
   v
Monitor
```

## Security standards

Production environments may align with standards such as:

- CIS Benchmarks
- NIST
- ISO 27001
- organizational security policies

The exact controls depend on the workload and regulatory context.

## Security principle

Infrastructure security is not a one-time configuration.

It is a continuous cycle:

```text
Design
  |
  v
Build
  |
  v
Scan
  |
  v
Deploy
  |
  v
Monitor
  |
  v
Improve
```