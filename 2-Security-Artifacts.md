# Security Artifacts

## Purpose

Use this workflow to create or change a credential (security artifact) in SAP CPI. The credential is stored in AWS Secrets Manager and then deployed from there to the CPI tenant.

Developers do not need access to AWS or to the CPI security material screen. The workflow does both steps, and each step waits for an approval.

Workflow name in GitHub Actions: **Update AWS Secret and Deploy to CPI**

## Diagram

```mermaid
flowchart LR
    S([Start run]) --> V[Validate inputs]
    V --> A{{Approval}}
    A --> U[Update AWS secret]
    U --> A2{{Approval}}
    A2 --> D[Deploy to CPI]
    D --> R[Report]
```

The two approvals apply only to the steps you tick. You can update AWS only, deploy to CPI only, or both in one run.

## What it needs

- A **ServiceNow** change or request number.
- The **AWS secret name** and the **CPI artifact name**. The two names are independent. Name the CPI artifact according to the security material convention of the bMx CPI naming conventions, for example `app.crm.salesforce-UserCredentials-https-Development`.
- The credential values for the type you choose (see the table below).
- A reviewer with access to the GitHub environment (`Dev` or `Val`) to approve each step.

Only the **Dev** and **Val** environments are enabled. `Prd` appears in the list but is rejected until its role settings are in place.

## How to run it

1. Open the **Actions** tab of the repository.
2. Select **Update AWS Secret and Deploy to CPI**.
3. Click **Run workflow**, fill in the form and start it.
4. The run first validates your input and shows a **Review before approving** table in its summary.
5. A reviewer checks that table and approves each step that is waiting.
6. When the run ends, read the summary. The deployment report can be downloaded as `cpi-deploy-report-<environment>` and is kept for 30 days.

### Form fields

| Field | Required | What to enter |
|---|---|---|
| SNOW reference | Yes | ServiceNow change or request number |
| Environment | Yes | `Dev` or `Val` |
| AWS secret name | Yes | Name of the secret in AWS Secrets Manager, for example `cpi/dev/<name>`. It must not end with `/` |
| CPI artifact name | Yes | Name of the security artifact in CPI. Letters, digits, `.`, `_` and `-` only |
| Security artifact type | Yes | One of the four types in the table below |
| Values | Depends on the type | See the table below |
| Update AWS secret | Yes | Tick to create or update the secret in AWS |
| Deploy the AWS secret to CPI | Yes | Tick to create or update the artifact in CPI from the AWS secret |
| CPI deploy: report only | No | Tick for a dry run. The deployment is checked and reported but nothing is written in CPI |

Tick at least one of *Update AWS secret* and *Deploy to CPI*.

### Values per type

| Type | Fields to fill |
|---|---|
| User Credentials | User, Password |
| Secure Parameter | Value |
| OAuth2 Client Credentials | Either the JSON, or the fields: Token service URL, Client ID, Client secret. Client authentication and Scope are optional |
| OAuth2 Password Credentials | User, Password. This type is stored in AWS only: do not tick *Deploy to CPI* |

For OAuth2 Client Credentials the JSON looks like `{"oauth":{"clientid":"…","clientsecret":"…","tokenurl":"…","url":"…"}}`.

**A field left empty keeps the value already stored in the AWS secret.** This lets you change one value, for example only the password, without retyping the others.

### Handle the values with care

> ⚠️ The values you type in the form are **not masked in the run history**. Anyone who can open the run can read them.
> - Use this workflow only for the credentials of the target environment, never for personal or production secrets that should not be visible.
> - Do not paste a real credential into a run you only want to test. Use a dummy value with the dry run.
> - After a run that contained a real value, rotate the credential if the repository is visible to more people than should know it.

## Steps

| Step | What happens |
|---|---|
| **Validate inputs** | Checks the environment, the names, the ticked actions and the values for the chosen type. It needs no approval and has no access to AWS. It writes the *Review before approving* table to the summary. |
| **Update AWS secret** | Waits for approval. Then creates the secret in AWS, or merges the new values into the existing one. |
| **Deploy to CPI** | Waits for approval. Then reads the secret from AWS and creates or updates the security artifact in CPI. It reads the artifact back to confirm that the write worked, and writes the report. |

## Related pages

- [Maintain: Security Workflow](3-Maintain-Security-Workflow)
- [Secrets and Variables](3-Secrets-and-Variables)
- [FAQ](4-FAQ)
