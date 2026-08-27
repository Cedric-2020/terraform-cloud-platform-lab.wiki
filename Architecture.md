
### 2) Page `Architecture`

```markdown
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