
### 3) Page `Repository-structure`

```markdown
# Repository structure

```text
terraform-cloud-platform-lab/
├── .github/
│   └── workflows/
│       └── terraform-ci.yml
├── environments/
│   ├── dev/
│   │   └── terraform.tfvars.example
│   └── prod/
│       └── terraform.tfvars.example
├── modules/
│   └── network/
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
├── .gitignore
├── LICENSE
├── README.md
├── main.tf
├── outputs.tf
├── providers.tf
├── variables.tf
└── versions.tf