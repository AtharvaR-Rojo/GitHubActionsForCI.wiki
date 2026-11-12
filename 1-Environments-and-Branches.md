# Environments and Branches

## Purpose

This page lists the environments used by the framework and shows how they map to branches in the source repository.

## Environment overview

| Stage | CPI tenant | GitHub Environment | Approval | Source of the artifact files |
|---|---|---|---|---|
| Dev | Dev | `DEV` | None | Read from the Dev tenant |
| INT | INT | `INT` | None | Branch `dev` |
| VAL | VAL | `VAL` | Gate `VAL-Approval` | Branch `int` |
| PRD | PRD | `PRD` | Gate `PRD-Approval` | Branch `val` |

The approval gates are separate GitHub Environments (`VAL-Approval`, `PRD-Approval`) with required reviewers. The deployment environments `INT`, `VAL` and `PRD` themselves have **no** required reviewers; approval is handled only by the gates.

## Branches

The branches of the source repository mirror the stages:

```mermaid
flowchart LR
    D[branch dev] --> I[branch int] --> V[branch val] --> P[branch prd]
```

| Branch | Holds |
|---|---|
| `dev` | Artifacts extracted from the Dev tenant, plus the test cases used for regression |
| `int` | What was deployed to INT |
| `val` | What was deployed to VAL |
| `prd` | What was deployed to PRD |

Each stage promotes from the branch of the previous stage, so VAL receives exactly what was deployed to INT, and PRD exactly what was deployed to VAL.

## Settings per environment

Each GitHub Environment holds its own tenant address and credentials. The full list is on [Secrets and Variables](3-Secrets-and-Variables).

## Related pages

- [Architecture](1-Architecture)
- [Repo Map](1-Repo-Map)
