# FAQ

Quick answers to the most common questions and problems, grouped by topic. Message texts are quoted as the workflows show them.

## General

### Where do I see the result of a run?
Open the run in the **Actions** tab and read the **summary** at the bottom of the run page. Review, regression and security runs also keep a downloadable report as a run artifact.

### Which workflow do I start?
| I want to… | Workflow |
|---|---|
| Transport a change to INT, VAL and PRD | SAP CI Artifacts - CI/CD (Dev -> INT -> VAL -> Prod) |
| Check an iFlow without transporting | CPI IFlow Review (Manual) |
| Run test cases | bMx CPI Regression |
| Create or change a credential | Update AWS Secret and Deploy to CPI |

### Where do I change a tenant address or a credential?
In GitHub: **Settings → Environments → the environment**. See [Secrets and Variables](3-Secrets-and-Variables).

## Transport (CI/CD)

### The run stops with "Artifact '…' is in Draft status. Please Save it as Version and Rerun".
The artifact in the Dev tenant has not been saved as a version. Save it as a version in CPI and start the run again.

### The run stops with "Package '…' not found in Dev" or "Artifact '…' not found by ID or Name in package '…'".
Check the spelling of the package ID and the artifact ID or name, and that the artifact is in that package in the Dev tenant. All artifacts of one run must be in the same package.

### The run stops with "'*' can't be combined with other artifact IDs".
Use `*` alone to transport the whole package, or list the artifact IDs separated by commas. You cannot mix them.

### The run stops with "Invalid explore code" or "Invalid ServiceNow code".
Use one letter `I`, `P`, `E` or `R` followed by 4 digits for the Explore code (for example `P1234`), and `INC` or `CHG` followed by 7 digits for the ServiceNow number (for example `CHG0025018`).

### Can I transport artifacts of different packages in one run?
No. Start one run per package.

### Can I start a run at VAL or PRD?
No. Every run starts from Dev: it reads the artifacts from the Dev tenant, then goes through INT, VAL and PRD.

### The review job was skipped. Why?
The review runs only when the package tag `style` contains `biomerieux-cf`. The job summary says when it is skipped for this reason.

### The regression job was skipped. Why?
Either *Skip Regression* was ticked (the run summary then shows a warning), or the package has no test cases.

### INT did not start. Why?
INT starts only when the review and the regression both passed or were skipped. Open the failed job, fix the cause, and start a new run.

### "VAL: Approval" or "PRD: Approval" failed with "Older run still waiting at the … gate for the same artifact".
An older run is waiting for approval on the same artifact. The summary names it. Approve, reject or cancel the older run first, then start your run again.

### An artifact failed to deploy. What happens to the others?
Artifacts are deployed one at a time and the first failure stops the rest of that stage. Fix the cause and start the workflow again. An artifact that is identical to the last commit does not create a new commit.

### The run stops with "Dev OAuth2 token request failed" or "No Dev OAuth2 token received".
The settings of the `DEV` environment are wrong or missing (`OAUTH_TOKEN_URL`, `CLIENT_ID`, `CLIENT_SECRET`). See [Secrets and Variables](3-Secrets-and-Variables).

## Review

### The review run is green but says the gate FAILED.
By default a manual run stays green even when the gate fails. Tick *Fail the run if the quality gate fails* if you want the run to turn red. Inside the transport, a failed review stops the run.

### The run stops with "Enter a package name, or at least an iFlow name".
The manual review does not scan everything. Enter a package name, an iFlow name, or both.

### The report says "No package/iFlow matched filters".
Check the spelling of the name you entered. Wildcards such as `bMx.HRM.*` are allowed. Check that the artifact exists in the tenant.

### What do Failed, Warning and SKIP mean?
**Failed** is a rule of severity *error* that is not met, and fails the gate. **Warning** is a rule of severity *warning*; it never fails the gate. **SKIP** means the check could not run because an earlier check failed or a value was missing. See [Review iFlow](2-Review-iFlow).

### I think a finding is wrong, or a rule should be off.
Ask the owner of the rules. A rule can be disabled or turned into a warning in `cpi-rules.yaml`. See [Maintain: Review Rules](3-Maintain-Review-Rules).

## Regression testing

### The result is `no-tests`.
The package folder has no `Test_Cases` folder with a Bruno collection on the branch you ran. This is not an error and does not fail the run.

### The result is `error`.
A collection produced no result, usually because of missing settings. The summary gives the reason for known causes:
- **Tenant host not found**: check `SAP_CI_HOST_IFLOWRUN`, or `SAP_CI_HOST` if the first is not set.
- **Tenant not reachable**: check the same setting, and that the iFlow is deployed on Dev.
- **Login failed**: check the token address and the client ID and secret.
- **Access denied**: the client lacks the role the iFlow sender requires.

See [Secrets and Variables](3-Secrets-and-Variables).

### How do I run only some tests?
Fill the *Test cases* field with test IDs, names or folders, separated by commas, for example `P03,N02`. If a selector matches nothing, the run stops with "No request or folder matches" and names it.

### A manual regression run is green although a test failed.
The option *Mark the run red when a test case fails* is off by default for manual runs. The summary still shows the failed tests. Inside the transport, a failed test always stops the run.

## Security artifacts

### The run stops with "Tick at least one of Update AWS / Deploy to CPI".
Tick at least one of the two actions in the form.

### The run stops with "Secret name must not end with /".
Add the secret name after the prefix. The default `cpi/dev/` is only a prefix.

### The run stops with "Invalid CPI artifact name".
Use only letters, digits, `.`, `_` and `-`.

### The run stops with "Only the Dev and Val environments are enabled".
`Prd` is in the list but is not enabled yet. It needs its AWS role secrets and AWS trust setup first. See [Maintain: Security Workflow](3-Maintain-Security-Workflow).

### The run stops with "OAuth2 Password Credentials cannot be deployed to CPI by this workflow".
This type is stored in AWS only. Untick *Deploy to CPI*.

### The run stops with "Missing fields for … after merging with the existing secret".
The AWS secret does not hold every field that the type needs. Fill in the missing fields listed in the message and run again. A field left empty keeps the existing value only if the secret already has one.

### The run stops with "The … environment is missing: AUTOMATION_ROLE_ARN" (or `WORKLOAD_ROLE_ARN`).
The role secrets are not set for that environment. See [Secrets and Variables](3-Secrets-and-Variables).

### The run stops with "Could not assume the Workload role", or the sign-in to the Automation role fails.
AWS did not accept the sign-in. When the Automation role fails, the run prints the identity values that AWS received, including `sub`. Send them to the AWS team.

### I left a field empty. What happens?
The value already stored in the AWS secret is kept. This lets you change one value without retyping the others.

### Are the values I type hidden?
No. The values typed in the form are **not masked in the run history**. See [Security Artifacts](2-Security-Artifacts).

## Still stuck?

Check the job summary and the failed step of the run first. If the message is not listed here, contact the maintainers of the framework and send them the link to the run.
