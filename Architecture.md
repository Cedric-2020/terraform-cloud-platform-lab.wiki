# Architecture

## Current design

The lab currently deploys one AWS VPC with two subnets.

```text
VPC: 10.10.0.0/16
│
├── Public subnet
│   └── 10.10.1.0/24
│
└── Private subnet
    └── 10.10.10.0/24
```

## Architecture overview

```text
Terraform Root Module
        |
        v
modules/network
        |
        +--> AWS VPC
        |
        +--> Public Subnet
        |
        +--> Private Subnet
```

## Design principles

The Terraform structure separates:

- root orchestration
- reusable modules
- environment-specific configuration

The root module remains intentionally simple.

The reusable network module contains the AWS networking resources.

This approach makes the project easier to:

- maintain
- reuse
- test
- extend
- review

## Root module

The root module contains:

```text
main.tf
variables.tf
outputs.tf
providers.tf
versions.tf
```

The root module calls:

```text
modules/network
```

## Network module

The network module currently manages:

- AWS VPC
- public subnet
- private subnet
- outputs for VPC and subnet IDs

## Addressing plan

Current CIDR design:

```text
VPC
10.10.0.0/16

Public subnet
10.10.1.0/24

Private subnet
10.10.10.0/24
```

This structure leaves room for future subnet expansion.

Example future layout:

```text
10.10.0.0/16
│
├── 10.10.1.0/24   Public AZ-A
├── 10.10.2.0/24   Public AZ-B
│
├── 10.10.10.0/24  Private AZ-A
├── 10.10.20.0/24  Private AZ-B
│
└── Additional reserved ranges
```

## Future target architecture

```text
Internet
   |
   v
Internet Gateway
   |
   v
Public Subnet
   |
   +--> Load Balancer
   |
   +--> NAT Gateway
            |
            v
      Private Subnet
            |
            +--> Application workloads
            |
            +--> Kubernetes / EKS
```

## Security considerations

A production-ready architecture would include:

- least-privilege IAM
- restricted security groups
- controlled ingress
- controlled egress
- encrypted state
- encrypted storage
- secrets management
- centralized logging
- monitoring and alerting

## Availability considerations

A production environment should avoid relying on a single Availability Zone.

A more resilient design would use:

```text
Region
│
├── Availability Zone A
│   ├── Public subnet
│   └── Private subnet
│
└── Availability Zone B
    ├── Public subnet
    └── Private subnet
```

This would allow:

- multi-AZ workloads
- resilient load balancing
- improved fault tolerance
- controlled maintenance

## Production considerations

A production environment would normally require:

- encrypted remote state
- state locking
- least-privilege IAM
- controlled egress
- secrets management
- multi-AZ design
- monitoring and alerting
- cost controls
- backup and recovery procedures
- change review
- drift detection