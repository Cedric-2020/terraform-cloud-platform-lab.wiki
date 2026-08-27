# Terraform Cloud Platform Lab

This wiki documents the architecture, validation workflow, repository structure and operational considerations of the `terraform-cloud-platform-lab` project.

## Purpose

The goal of this lab is to demonstrate production-oriented Terraform practices:

- reusable Terraform modules
- environment separation
- AWS networking
- CI validation with GitHub Actions
- infrastructure troubleshooting
- production-readiness considerations
- clear documentation and operational thinking

## Current architecture

```text
AWS
└── VPC 10.10.0.0/16
    ├── Public subnet  10.10.1.0/24
    └── Private subnet 10.10.10.0/24
```

## Main topics

- [Architecture](Architecture)
- [Repository structure](Repository-structure)
- [Validation and CI](Validation-and-CI)
- [Troubleshooting](Troubleshooting)

## Current status

The first iteration of the lab includes:

- AWS provider configuration
- one VPC
- one public subnet
- one private subnet
- reusable network module
- environment-specific variable examples
- Terraform validation
- GitHub Actions CI

## Repository goals

This project is designed to show practical Infrastructure as Code skills, including:

- modular Terraform design
- clean HCL structure
- cloud networking fundamentals
- validation before deployment
- version-controlled infrastructure
- CI-based quality checks
- documentation and troubleshooting practices

## Production roadmap

Planned improvements include:

- Internet Gateway
- route tables
- NAT Gateway
- security groups
- remote Terraform state
- state locking
- TFLint
- Checkov
- EKS module
- policy-as-code
- observability
- cost controls
- drift detection
- disaster recovery considerations

## Engineering approach

The project follows a simple principle:

```text
Design
  |
  v
Code
  |
  v
Format
  |
  v
Validate
  |
  v
Review
  |
  v
Plan
  |
  v
Deploy
  |
  v
Observe
```

The current lab focuses on the first validation and CI stages before introducing automatic infrastructure deployment.