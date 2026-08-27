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