# Architecture

## Purpose

This page explains how the DevOps framework fits together: what it is made of and how a change travels from the Dev tenant to Production.

## Workflow Design

```mermaid
flowchart LR
    DEV[(CPI Dev tenant)] --> EXT[DEV: Extract]
    EXT --> REV[DEV: CPI Review]
    EXT --> REG[DEV: Regression]
    REV --> INT[INT deploy]
    REG --> INT
    INT --> VA{{VAL approval}}
    VA --> VAL[VAL deploy]
    VAL --> PA{{PRD approval}}
    PA --> PRD[PRD deploy]
```

A developer starts one run of the **CI/CD workflow** for a package and its artifacts. The run then goes through these stages:

1. **Extract**: the active version of each artifact is read from the Dev tenant and stored in the source repository (branch `dev`).
2. **Review and regression**: the artifacts are checked against the design rules, and the package test cases are run on Dev.
3. **INT**: if both checks pass (or were skipped), the artifacts are deployed to INT automatically.
4. **VAL**: a reviewer approves, then the artifacts are deployed to VAL.
5. **PRD**: a second approval, then the artifacts are deployed to PRD.

Every stage also copies the artifact files to the matching branch of the source repository (`dev`, `int`, `val`, `prd`), so the repository always shows what is deployed where.

## Building blocks

| Block | Role | Used by |
|---|---|---|
| **CI/CD workflow** | Entry point for transporting a change | Developers |
| **Promote Environment** | Deploys artifacts into one environment and updates its branch | CI/CD workflow (once per environment) |
| **Artifact Review** | Quality gate against the rule catalogue | CI/CD workflow and manual review |
| **Regression Testing** | Runs the package test cases on Dev | CI/CD workflow and manual runs |
| **AWS Secret and CI Update** | Stores credentials in AWS and deploys security artifacts to CPI | Developers (separate run) |
| **Rule catalogue and validator** | The review rules and the engine that applies them | iFlow Review |

## Controls built into the flow

| Control | Effect |
|---|---|
| Approvals before VAL and PRD | A named reviewer must approve each Workflow Run |
| Review and regression gates | A failed check stops the run before INT |
| One run per artifact and environment at a time | Two runs can't deploy the same artifact into the same environment simultaneously |
| Older-run check at approval | A newer run can't overtake an older run still waiting for approval on the same artifact |
| Traceable commits | Each commit message holds the Explore code, ServiceNow number, developer last name and change description |

## Related pages

- [Environments and Branches](1-Environments-and-Branches)
- [Repo Map](1-Repo-Map)
- [Transport (CI/CD)](2-Transport-CICD)
