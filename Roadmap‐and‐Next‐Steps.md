# Roadmap and Next Steps

## Current version

The current version of the lab provides:

- AWS provider configuration
- reusable Terraform network module
- VPC
- public subnet
- private subnet
- development and production variable examples
- Terraform validation
- GitHub Actions CI
- documentation
- troubleshooting guidance

## Phase 1 — Foundation

Status:

```text
DONE
```

Scope:

- repository structure
- Terraform provider configuration
- reusable module
- VPC
- public subnet
- private subnet
- Terraform formatting
- Terraform validation
- GitHub Actions

## Phase 2 — Network connectivity

Planned resources:

- Internet Gateway
- public route table
- private route table
- route associations
- controlled egress

Target architecture:

```text
Internet
   |
   v
Internet Gateway
   |
   v
Public Subnet
   |
   +--> NAT Gateway
            |
            v
      Private Subnet
```

## Phase 3 — Security

Planned improvements:

- security groups
- least-privilege network rules
- VPC Flow Logs
- encryption
- secure secrets management
- policy validation

Tools:

- Checkov
- TFLint
- OPA / Conftest

## Phase 4 — Remote Terraform state

The local state model should evolve toward a remote backend.

Target characteristics:

- encrypted state
- access control
- versioning
- locking
- auditability

Conceptual workflow:

```text
Developer / CI
      |
      v
Terraform
      |
      v
Remote Backend
      |
      +--> State
      +--> Lock
      +--> Encryption
```

## Phase 5 — Multi-environment design

The lab currently contains:

```text
dev
prod
```

Future improvements may introduce:

```text
dev
test
staging
prod
```

Environment separation should avoid unnecessary code duplication.

## Phase 6 — Kubernetes platform

A future module may deploy:

- EKS
- worker nodes
- IAM roles
- cluster networking
- security groups
- logging

Conceptual architecture:

```text
AWS VPC
   |
   +--> Public Subnets
   |
   +--> Private Subnets
           |
           v
          EKS
           |
           +--> Applications
           +--> Platform services
```

## Phase 7 — GitOps

The Kubernetes layer may integrate with:

- Argo CD
- Helm
- GitHub

Target workflow:

```text
Git
 |
 v
Pull Request
 |
 v
CI
 |
 v
Terraform
 |
 v
Kubernetes
 |
 v
Argo CD
 |
 v
Applications
```

## Phase 8 — Observability

Planned observability capabilities:

- infrastructure metrics
- application metrics
- centralized logs
- dashboards
- alerting
- SLI/SLO monitoring

Potential tools:

- Prometheus
- Grafana
- OpenTelemetry
- Datadog

## Phase 9 — Reliability

Future reliability topics:

- multi-AZ design
- capacity planning
- fault tolerance
- recovery procedures
- backup strategy
- disaster recovery
- incident runbooks

## Phase 10 — Cost management

Infrastructure should also be evaluated from a FinOps perspective.

Potential improvements:

- mandatory cost tags
- cost estimation in CI
- idle resource detection
- budget alerts
- architecture cost review

## CI/CD roadmap

Current pipeline:

```text
fmt
 |
 v
init
 |
 v
validate
```

Future pipeline:

```text
Pull Request
    |
    v
Terraform fmt
    |
    v
Terraform validate
    |
    v
TFLint
    |
    v
Checkov
    |
    v
Terraform plan
    |
    v
Cost estimation
    |
    v
Review
    |
    v
Approval
    |
    v
Terraform apply
```

## Long-term goal

The long-term objective is to evolve this project from a small Terraform networking lab into a reusable cloud platform reference architecture.

Target capabilities:

- Infrastructure as Code
- CI/CD
- GitOps
- cloud networking
- security
- Kubernetes
- observability
- reliability
- cost control
- operational documentation

## Engineering principle

The roadmap follows an incremental approach:

```text
Small
 |
 v
Validated
 |
 v
Reusable
 |
 v
Secure
 |
 v
Observable
 |
 v
Reliable
 |
 v
Production-oriented
```

Each iteration should remain understandable, testable and documented.