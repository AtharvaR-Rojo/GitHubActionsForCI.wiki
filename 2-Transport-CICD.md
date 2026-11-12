# Transport (CI/CD)

## Purpose

Use this workflow to transport a change from the Dev tenant to INT, VAL and PRD. A single run takes one package and one or more of its artifacts, checks them, and promotes them stage by stage.

Workflow name in GitHub Actions: **SAP CI Artifacts - CI/CD (Dev -> INT -> VAL -> Prod)**

## Diagram

```mermaid
flowchart LR
    S([Start run]) --> E[DEV: Extract]
    E --> R[DEV: CPI Review]
    E --> T[DEV: Regression]
    R --> I[INT]
    T --> I
    I --> VA{{VAL: Approval}}
    VA --> V[VAL]
    V --> PA{{PRD: Approval}}
    PA --> P[PRD]
```

## What it needs

Before starting a run, check that:

- The artifact is saved as a **version** in the Dev tenant. An artifact left in Draft status stops the run.
- All artifacts of the run belong to the **same package**. To transport artifacts from different packages, start one run per package.
- You have an **Explore code** and a **ServiceNow** incident or change number for the change.
- If the package has test cases, they are stored in the source repository (see [Regression Testing](2-Regression-Testing)).

## How to run it

1. Open the **Actions** tab of the repository.
2. Select **SAP CI Artifacts - CI/CD (Dev -> INT -> VAL -> Prod)**.
3. Click **Run workflow**, fill in the form (see below) and start it.
4. Follow the run. It stops at **VAL: Approval** and **PRD: Approval** until a reviewer approves.
5. When the run ends, the **summary** of each job lists the artifacts and the result per stage.

### Form fields

| Field | Required | What to enter | Example |
|---|---|---|---|
| Package ID | Yes | ID of the package that holds the artifacts | `bMx.HRM.itf.employeeData` |
| Artifact ID(s) or Name(s) | Yes | One or more artifacts, separated by commas, or `*` for the whole package | `bMx-HRM-IF-int-employeeData-Replicate` |
| Explore Code | Yes | One letter `I`, `P`, `E` or `R` followed by 4 digits | `P1234` |
| ServiceNow Incident or Change number | Yes | `INC` or `CHG` followed by 7 digits | `CHG0025018` |
| Short description of this change | Yes | One line describing the change | `Add segment E1EDP03 in mapping` |
| Update Package? | Yes | `No` (default), `Create Package` or `Update Package` | `No` |
| Skip Regression | No | Tick to skip the regression tests. The skip is shown as a warning in the run summary | unticked |

**Update Package?** Choose `Create Package` the first time a package reaches an environment, and `Update Package` when the package details or custom tags changed. With `No`, only the artifacts are deployed.

### Approving a promotion

A reviewer with access to the `VAL-Approval` or `PRD-Approval` environment opens the waiting run, checks the artifact list in the summary, and approves or rejects the deployment.

If an older run is still waiting for approval on the same artifact, the newer run is blocked at the approval step. Approve, reject or cancel the older run first, then start the new run again.

## Steps

| Stage | What happens |
|---|---|
| **DEV: Extract** | Checks the Explore and ServiceNow codes, finds the artifacts in the Dev package, makes sure each one is saved as a version, and stores the artifact files in branch `dev` of the source repository. |
| **DEV: CPI Review** | Checks the artifacts against the design rules. It runs only when the package tag `style` contains `biomerieux-cf`; otherwise it is skipped and the summary says so. A failed review stops the run. |
| **DEV: Regression** | Runs the package test cases on Dev. It is skipped if you ticked Skip Regression or the package has no test cases. A failed test stops the run. |
| **INT** | Deploys the artifacts to INT and copies the files to branch `int`. It starts automatically when review and regression passed or were skipped. |
| **VAL: Approval** | Waits for a reviewer. |
| **VAL** | Deploys the artifacts to VAL and copies the files to branch `val`. |
| **PRD: Approval** | Waits for a reviewer. |
| **PRD** | Deploys the artifacts to PRD and copies the files to branch `prd`. |

Artifacts are deployed one at a time. If one fails, the remaining artifacts of that stage are not deployed.

Each commit in the source repository carries the message `<Explore code>-<ServiceNow number>-<last name>-<change description>`, so every change can be traced back to its request.

## Related pages

- [Review iFlow](2-Review-iFlow)
- [Regression Testing](2-Regression-Testing)
- [Environments and Branches](1-Environments-and-Branches)
- [Maintain: CI/CD](3-Maintain-CICD)
- [FAQ](4-FAQ)
