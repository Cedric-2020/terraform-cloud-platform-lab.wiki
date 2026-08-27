# Terraform Cloud Platform Lab Wiki

This wiki documents the design, validation workflow, and operational considerations of the `terraform-cloud-platform-lab` repository.

## Purpose

The goal of this lab is to demonstrate production-oriented Terraform practices:

- reusable modules
- environment separation
- AWS networking
- CI validation with GitHub Actions
- infrastructure review and troubleshooting
- production-readiness considerations

## Current architecture

```text
AWS
└── VPC 10.10.0.0/16
    ├── Public subnet  10.10.1.0/24
    └── Private subnet 10.10.10.0/24