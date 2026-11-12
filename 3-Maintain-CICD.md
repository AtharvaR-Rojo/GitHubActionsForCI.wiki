# Maintain: CI/CD

## Purpose

This page is for the people who look after the transport workflow. It explains how the workflow files fit together, where the common changes are made, and how to test a change safely.

For how developers use the workflow, see [Transport (CI/CD)](2-Transport-CICD).

## How it is built

Two workflow files make up the transport:

| File | Role |
|---|---|
| `SAP CI DevOps_CICD.yml` | The entry point. Reads the artifacts from Dev, calls the review and regression workflows, holds the two approval gates, and calls `promote-environment.yml` once per environment. It contains no deployment logic of its own. |
| `promote-environment.yml` | A reusable workflow. Deploys the artifacts into one environment and copies their files to that environment's branch. |

```mermaid
flowchart TD
    M[SAP CI DevOps_CICD.yml] --> E[dev-extract]
    M --> RV[CPI_iflow_Review.yml]
    M --> RG[Automated Regression Testing.yml]
    M --> P1[promote-environment: INT]
    M --> A1[VAL: Approval]
    M --> P2[promote-environment: VAL]
    M --> A2[PRD: Approval]
    M --> P3[promote-environment: PRD]
```

### Jobs in the main workflow

| Job | Runs in environment | Purpose |
|---|---|---|
| `dev-extract` | `DEV` | Checks the codes, finds the artifacts, checks the version status, commits the files to branch `dev` |
| `cpi-review` | (own workflow) | Calls the review workflow. Runs only when the package tag `style` contains `biomerieux-cf` |
| `cpi-regression` | `DEV` | Calls the regression workflow. Skipped when *Skip Regression* is ticked |
| `int-deploy` | `INT` | Promotes from branch `dev` to `int` |
| `val-approval` | `VAL-Approval` | Waits for the reviewer, then checks for older waiting runs |
| `val-deploy` | `VAL` | Promotes from branch `int` to `val` |
| `prd-approval` | `PRD-Approval` | Same as the VAL approval |
| `prod-deploy` | `PRD` | Promotes from branch `val` to `prd` |

### How `promote-environment.yml` works

- It deploys the artifacts **one at a time**. If one fails, the rest of the batch is not deployed.
- For each artifact it first tries to **update** the active version in the tenant. If the artifact does not exist yet (HTTP 404), it **creates** it.
- When *Update Package?* is not `No`, the first artifact of the batch also creates or updates the package and its custom tags from the `Package_Details` folder.
- After the deployment it copies the artifact file to the environment branch. The commit is made by the user `sapci-devops-bot`. If the file is identical to the last commit, nothing is committed.
- Each artifact holds a lock named `deploy-artifact-<artifact ID>-<environment>`, so two runs cannot deploy the same artifact into the same environment at the same time. A waiting run is queued and is never cancelled.

## What to know before changing anything

- **Approvals live in the main workflow, not in `INT`, `VAL` or `PRD`.** Those three GitHub environments must have **no** required reviewers. Approval is done only by the `VAL-Approval` and `PRD-Approval` environments. If you add a reviewer to `VAL`, every artifact deployment will ask for approval again.
- **The create payload must stay `Name`, `Id`, `PackageId`, `ArtifactContent`.** Adding other fields (for example sender or receiver with placeholder values) made CPI answer with an unclear HTTP 500.
- **The approval check reads the artifact list of older runs.** It uses a run artifact named `run-artifacts`. If that file has expired, the check can only warn and cannot compare.
- **The repository name `biomerieux/integration-sapCPI` is written in the workflow files.** See the table below.

## Common changes

| I want to… | Where | Code change? |
|---|---|---|
| Change who can approve VAL or PRD | GitHub: Settings → Environments → `VAL-Approval` or `PRD-Approval` → required reviewers | No |
| Point a stage to another CPI tenant | GitHub: Settings → Environments → the environment → variables `SAP_CI_HOST` and `OAUTH_TOKEN_URL`, and its secrets | No |
| Rotate the credentials | GitHub: Settings → Environments → secrets `CLIENT_ID`, `CLIENT_SECRET`, `SAP_CI_REPO_PAT` | No |
| Change the repository that holds the CPI content | `SAP_CI_REPO` in the main workflow and in `promote-environment.yml`, and `TEST_REPO` in the regression workflow | Yes |
| Change the commit message format | The commit step of `dev-extract` in the main workflow, and the commit step of `promote-environment.yml` | Yes |
| Change when the review runs | The step that reads the package tag `style` in `dev-extract` | Yes |
| Support another artifact type | The list of artifact types in the step *Resolve artifacts (Dev)* of `dev-extract`. The deployment builds the API address from the type, so check that the new type uses the same CPI API pattern | Yes |
| Add or remove a stage | Add or remove a call to `promote-environment.yml` in the main workflow, create the matching GitHub environments and the matching branch, and update the `needs` of the following jobs | Yes |
| Skip or add a check before INT | The `if` condition of `int-deploy` and the `needs` list | Yes |

## Testing a change

1. Create a branch in `integration-devops-framework` and make the change there.
2. Open **Actions**, select the workflow, and in **Use workflow from** choose your branch. The review and regression calls use the files of that same branch, so the whole chain runs your version.
3. Use a test package in Dev and a test artifact.
4. Let the run go through INT. When it reaches `VAL: Approval`, **reject** it unless you really want to deploy to VAL.
5. Check the run summary and the commit in branch `int` of the CPI content repository.
6. When it works, merge the branch.

If you change a workflow, update the matching page of this wiki in the same change.

## Points to clean up

These are small leftovers found while reading the files. They do not affect how the workflow runs.

- `promote-environment.yml` has two inputs, `package_name` and `lock_key`, that it does not use. They are kept only because the main workflow still passes them.
- The description of the input `source_branch` in `promote-environment.yml` says `dev` for VAL and `val` for PRD. The main workflow actually passes `int` for VAL and `val` for PRD.

## Related pages

- [Transport (CI/CD)](2-Transport-CICD)
- [Environments and Branches](1-Environments-and-Branches)
- [Secrets and Variables](3-Secrets-and-Variables)
- [FAQ](4-FAQ)
