# Repo Map

## Purpose

This page shows which repository holds what, and which file does what.

## Repositories

| Repository | Contains |
|---|---|
| `integration-devops-framework` | The workflows, the review rules and the validator (this framework) |
| `integration-sapCPI` | The CPI content: one folder per package, with artifact zips, package details and test cases. Branches `dev`, `int`, `val`, `prd` |

## Layout of `integration-devops-framework`

```
.github/
├── workflows/
│   ├── SAP CI DevOps_CICD.yml            Transport: Dev → INT → VAL → PRD
│   ├── promote-environment.yml           Deploys into one environment (called by the CI/CD workflow)
│   ├── CPI_iflow_Review.yml              Quality gate (called by the CI/CD workflow and the manual review)
│   ├── CPI_Review_Dispatch.yml           Manual start of the review
│   ├── Automated Regression Testing.yml  Runs the package test cases
│   └── AWS Secret Manager and CI Update.yml   Security artifacts: AWS secret + CPI deployment
└── rules/
    ├── cpi-rules.yaml                    The review rules
    └── cpi_validator.py                  The engine that applies the rules
```

## Layout of `integration-sapCPI`

```
<package>/
├── <artifact>.zip          Artifact exported from CPI
├── Package_Details/        Package metadata and custom tags
└── Test_Cases/             Regression test cases for the package
```

## Which workflow calls which

```mermaid
flowchart TD
    CICD[SAP CI DevOps_CICD] --> REVIEW[CPI_iflow_Review]
    CICD --> REG[Automated Regression Testing]
    CICD --> PROMOTE[promote-environment]
    DISPATCH[CPI_Review_Dispatch] --> REVIEW
    REVIEW --> RULES[cpi-rules.yaml + cpi_validator.py]
    AWS[AWS Secret Manager and CI Update]
```

| Workflow | Started by | Calls |
|---|---|---|
| SAP CI DevOps_CICD | A developer | CPI_iflow_Review, Automated Regression Testing, promote-environment |
| CPI_Review_Dispatch | A developer | CPI_iflow_Review |
| Automated Regression Testing | A developer, or the CI/CD workflow | none |
| AWS Secret Manager and CI Update | A developer | none |

## Related pages

- [Architecture](1-Architecture)
- [Environments and Branches](1-Environments-and-Branches)
