# Maintain: Security Workflow

## Purpose

This page is for the people who look after the workflow **Update AWS Secret and Deploy to CPI**. It explains how the workflow reaches AWS and CPI, what is stored where, and how to make the common changes.

For how developers run it, see [Security Artifacts](2-Security-Artifacts).

## How it is built

The whole workflow is one file, `AWS Secret Manager and CI Update.yml`, with three jobs. All scripts are written inside the file; no other script is needed.

```mermaid
flowchart LR
    V[validate] --> U[update-aws-secret]
    U --> D[deploy-to-cpi]
    V --> D
```

| Job | Environment gate | What it does |
|---|---|---|
| `validate` | None | Checks the inputs and writes the *Review before approving* table. Has no access to AWS or CPI |
| `update-aws-secret` | Yes (`Dev` or `Val`) | Signs in to AWS, then creates the secret or merges the new values into it |
| `deploy-to-cpi` | Yes (`Dev` or `Val`) | Reads the secret from AWS and writes the security artifact to the CPI tenant |

`update-aws-secret` runs only when *Update AWS secret* is ticked. `deploy-to-cpi` runs only when *Deploy to CPI* is ticked, and it also runs when the AWS update was not requested.

## How it reaches AWS

The workflow never holds long-lived AWS keys. It signs in in two steps:

1. GitHub gives the job a short-lived identity token (OIDC). AWS exchanges it for the **Automation role** (`AUTOMATION_ROLE_ARN`).
2. The Automation role then assumes the **Workload role** (`WORKLOAD_ROLE_ARN`) for 20 minutes. Secrets Manager is called with the Workload role.

Both roles are stored as secrets of each GitHub environment, so `Dev` and `Val` can use different roles. AWS must trust the GitHub environment (the `sub` value of the token) for the Automation role. The AWS region is written in the workflow file (`eu-west-1`).

If the Automation role cannot be assumed, the run prints the identity claims that AWS received, including the `sub` value. Send that value to the AWS team so they can correct the trust policy.

## How it reaches CPI

The CPI step signs in with the environment's `CLIENT_ID`, `CLIENT_SECRET` and `OAUTH_TOKEN_URL`, and calls the CPI API at `SAP_CI_HOST`. The same settings are used by the transport workflow. See [Secrets and Variables](3-Secrets-and-Variables).

## What is stored in the AWS secret

One AWS secret holds one security artifact. It is a JSON object with these keys. Only the keys used by the chosen type are written:

| Key | Used by |
|---|---|
| `Name` | All types. Set from the *CPI artifact name* input, never from the secret name |
| `User`, `Password` | User Credentials, OAuth2 Password Credentials |
| `SecureParam` | Secure Parameter |
| `TokenServiceUrl`, `ClientId`, `ClientSecret` | OAuth2 types |
| `ClientAuthentication`, `Scope` | OAuth2 Client Credentials, optional |

When the secret already exists, the new values are **merged** in: keys you provide replace the old ones, all other keys stay. A secret that keeps its fields under an `oauth` object is merged inside that object. After the merge, the workflow checks that every field required by the type is present, and stops if one is missing.

## Common changes

| I want to… | Where | Code change? |
|---|---|---|
| Change the AWS roles of an environment | GitHub: Settings → Environments → the environment → secrets `AUTOMATION_ROLE_ARN`, `WORKLOAD_ROLE_ARN` | No |
| Point the CPI deployment to another tenant | GitHub: the environment variables `SAP_CI_HOST`, `OAUTH_TOKEN_URL` and secrets `CLIENT_ID`, `CLIENT_SECRET` | No |
| Change who approves the update and the deployment | GitHub: required reviewers of the `Dev` and `Val` environments | No |
| Enable the `Prd` environment | Create the GitHub environment `Prd` with its roles and reviewers, and allow `Prd` in the *Validate inputs* step. The form already lists it | Yes |
| Change the AWS region | The `aws-region` setting in the two sign-in steps | Yes |
| Change the default secret name prefix | The `default` of the input `secret_name` | Yes |
| Add a field to an existing type | The input list, the field lists of the *Validate inputs*, the secret update step and the CPI deploy step. Keep the four places in line | Yes |
| Support another type | See below | Yes |

### Supporting another security artifact type

The CPI deployment knows three types, each linked to a CPI API entity: User Credentials, OAuth2 Client Credentials and Secure Parameter. OAuth2 Password Credentials is stored in AWS only. Other types, for example an OAuth2 SAML bearer assertion, are not supported.

To add a type, update every place that lists the types: the `artifact_type` options, the required fields in the validation, the required fields in the AWS update step, and the type table in the CPI deploy step. Check in the CPI API documentation which entity and properties the new type uses.

## Security points to keep

- **The form values are not masked in the run history.** The workflow masks them in its own logs, but the inputs of a run are visible to anyone who can open it. This is a limit of the workflow dispatch form. If it becomes a problem, the credential should be created in AWS another way, and the workflow limited to the CPI deployment.
- **Developers have no AWS access.** Keep it that way: the roles are given only to the workflow, through the GitHub environments.
- **The approval is the control.** The approver sees the *Review before approving* table, which lists the names and the chosen actions but not the secret values. Keep reviewers limited to people who know the target environment.
- **The report never contains secret values.** The deployment report keeps results, names and statuses only. Do not add values to it.

## Testing a change

1. Make the change in a branch.
2. Start the workflow from that branch with environment `Dev`, a test secret name such as `cpi/dev/test-…`, and **dummy values**.
3. Tick *CPI deploy: report only* for the first run. It reads the secret, checks the connection and tells you whether the artifact would be created or updated, without writing to CPI. The AWS update still happens if *Update AWS secret* is ticked, so use a test secret.
4. When the dry run is right, repeat without the option and check the artifact in the Dev tenant.
5. Delete the test secret in AWS and the test artifact in CPI when done.

## Related pages

- [Security Artifacts](2-Security-Artifacts)
- [Secrets and Variables](3-Secrets-and-Variables)
- [FAQ](4-FAQ)
