# Secrets and Variables

## Purpose

This page lists every GitHub environment, secret and variable the framework needs, which workflow uses which, and what to check when you set up or change an environment.

No values are written on this page or anywhere in the wiki. Values are entered only in GitHub: **Settings → Environments → the environment**.

## GitHub environments

| Environment | Used for | Required reviewers |
|---|---|---|
| `DEV` | Reading from the Dev tenant, review and regression | None |
| `INT` | Deployment to INT | **None** |
| `VAL` | Deployment to VAL | **None** |
| `PRD` | Deployment to PRD | **None** |
| `VAL-Approval` | The approval gate before VAL | Yes |
| `PRD-Approval` | The approval gate before PRD | Yes |
| `Dev`, `Val` (security workflow) | Approval and settings of the AWS and CPI security workflow | Yes, see below |

The deployment environments `INT`, `VAL` and `PRD` must have no required reviewers. The transport workflow asks for approval only in the two `-Approval` environments. A reviewer on `VAL` would ask for a second approval for every artifact.

The security workflow uses the names `Dev` and `Val` (its form offers `Dev`, `Val` and `Prd`). Check in Settings → Environments that these names point to the environments you expect, and that the reviewers of those environments are the people who should approve a credential change.

## Settings per environment

Each of `DEV`, `INT`, `VAL` and `PRD` needs the same set of settings, with the values of its own tenant:

| Name | Type | Purpose | Format |
|---|---|---|---|
| `SAP_CI_HOST` | Variable | Address of the CPI tenant API | Base URL including the port |
| `OAUTH_TOKEN_URL` | Variable | Address that issues the access token for the CPI API | Full token endpoint URL |
| `CLIENT_ID` | Secret | Client ID of the CPI service key | Text |
| `CLIENT_SECRET` | Secret | Client secret of the CPI service key | Text |
| `SAP_CI_REPO_PAT` | Secret | Token that reads and writes the CPI content repository | GitHub personal access token |

`SAP_CI_REPO_PAT` must be able to read and push to `integration-sapCPI`, because the workflows commit to its branches.

### Extra settings for regression testing (`DEV`, optional)

The test cases call the iFlow at runtime, which can use a different host and a different client from the design-time API. If these are not set, the workflow derives the runtime address from `SAP_CI_HOST` and uses `CLIENT_ID` and `CLIENT_SECRET`.

| Name | Type | Purpose |
|---|---|---|
| `SAP_CI_HOST_IFLOWRUN` | Variable | Runtime address of the tenant (the part before `/http`) |
| `SAP_CI_HOST_IFLOWRUN_TOKEN` | Variable | Token address for runtime calls. `/oauth/token` is added if missing |
| `CLIENT_ID_IFLOW` | Secret | Client ID for runtime calls |
| `CLIENT_SECRET_IFLOW` | Secret | Client secret for runtime calls |

The runtime client needs the role that the iFlow sender requires (for example `ESBMessaging.send`), otherwise the tests end with an access denied message.

### Extra settings for the security workflow (`Dev`, `Val`)

| Name | Type | Purpose |
|---|---|---|
| `AUTOMATION_ROLE_ARN` | Secret | AWS role that GitHub signs in to |
| `WORKLOAD_ROLE_ARN` | Secret | AWS role that the Automation role then assumes, used for Secrets Manager |
| `SAP_CI_HOST`, `OAUTH_TOKEN_URL`, `CLIENT_ID`, `CLIENT_SECRET` | Variable and secrets | Same as above. The CPI service key must have a role that allows managing security material |

## Which workflow uses what

| Setting | CI/CD (extract, INT, VAL, PRD) | Review | Regression | Security workflow |
|---|:-:|:-:|:-:|:-:|
| `SAP_CI_HOST`, `OAUTH_TOKEN_URL` | ✔ | Manual run only | ✔ | ✔ |
| `CLIENT_ID`, `CLIENT_SECRET` | ✔ | Manual run only | ✔ | ✔ |
| `SAP_CI_REPO_PAT` | ✔ | ✔ | ✔ | |
| `*_IFLOW`, `*_IFLOWRUN` settings | | | Optional | |
| `AUTOMATION_ROLE_ARN`, `WORKLOAD_ROLE_ARN` | | | | ✔ |

"Manual run only" means the review reads the tenant only when it is started by hand. Inside the transport it reviews the files that were just extracted to the repository.

The called workflows (review, regression, deployment) receive the secrets of the calling workflow, so the settings only need to exist once per environment.

## Set up or change an environment

1. Open **Settings → Environments** in the repository.
2. Create the environment if it does not exist, with the exact name from the table above.
3. For a deployment environment, leave **Required reviewers** empty. For an approval environment, add the reviewers.
4. Add the variables and secrets for that environment.
5. Run the transport with a test package and check the first stage that uses the environment.

## Rotating credentials

Replace the secret in the environment settings. No workflow change is needed. Rotate in this order so that no run is interrupted:

1. Create the new key or token (a new service key in CPI, a new GitHub token).
2. Replace the secret in each environment that uses it.
3. Run a test (a manual review or a regression run) to confirm it works.
4. Delete the old key or token.

| Credential | Rotation owner and interval |
|---|---|
| CPI service key (`CLIENT_ID`, `CLIENT_SECRET`) per tenant | To be confirmed with the client |
| Runtime key (`CLIENT_ID_IFLOW`, `CLIENT_SECRET_IFLOW`) | To be confirmed with the client |
| GitHub token (`SAP_CI_REPO_PAT`) | To be confirmed with the client |
| AWS roles (`AUTOMATION_ROLE_ARN`, `WORKLOAD_ROLE_ARN`) | To be confirmed with the client. They are roles, not keys, so they hold no key to rotate |

## Related pages

- [Environments and Branches](1-Environments-and-Branches)
- [Maintain: CI/CD](3-Maintain-CICD)
- [Maintain: Security Workflow](3-Maintain-Security-Workflow)
- [Maintain: Regression](3-Maintain-Regression)
- [FAQ](4-FAQ)
