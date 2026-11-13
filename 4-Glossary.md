# Glossary

| Term | Meaning |
|---|---|
| **Approval gate** | A GitHub environment with required reviewers (`VAL-Approval`, `PRD-Approval`). The run waits there until a reviewer approves |
| **Artifact** | One piece of integration content inside a package, for example an iFlow, a value mapping, a message mapping or a script collection |
| **AWS Secrets Manager** | The AWS service that stores the credentials before they are deployed to CPI |
| **Bruno** | The tool used for the regression test cases. A test collection is a folder of `.bru` files |
| **Branch (`dev`, `int`, `val`, `prd`)** | The branches of the CPI content repository. Each shows what was deployed to that stage |
| **bMx** | The prefix used in the client's naming conventions for integration content |
| **Collection** | A folder of Bruno test cases for one iFlow |
| **CPI** | SAP Cloud Platform Integration (SAP Integration Suite), the integration platform that the framework deploys to |
| **Custom tags** | Labels on a package in CPI, such as `style`. They are copied with the package and used by the review |
| **Dev, INT, VAL, PRD** | The stages of the transport. Each has its own CPI tenant |
| **Dry run (report only)** | A run of the CPI deployment that checks and reports what it would do, without writing to CPI |
| **Draft** | The state of an artifact in CPI that has not been saved as a version. It cannot be transported |
| **Explore code** | A project or run reference: one letter `I`, `P`, `E` or `R` followed by 4 digits |
| **Extract** | The first stage of the transport. It reads the artifacts from the Dev tenant and stores them in branch `dev` |
| **GitHub environment** | A named set of settings, secrets and approval rules in the repository (Settings → Environments) |
| **iFlow** | An integration flow, the main kind of CPI artifact |
| **Lock** | A rule that lets only one run deploy a given artifact into a given environment at a time |
| **Message mapping** | A CPI artifact that holds a data transformation |
| **OAuth2** | The sign-in method used to call the CPI API with a client ID and a client secret |
| **OIDC** | The short-lived identity that GitHub gives a job, which AWS accepts instead of stored keys |
| **Package** | A container of artifacts in CPI, with a name such as `bMx.HRM.itf.employeeData` |
| **PAT** | Personal access token, the GitHub token (`SAP_CI_REPO_PAT`) used to read and write the CPI content repository |
| **Promote** | Deploy the artifacts into the next stage and copy their files to that stage's branch |
| **Quality gate** | The result of the review: PASSED or FAILED |
| **Regression test** | A test that calls an iFlow with prepared data and checks the answer, to confirm that a change did not break it |
| **Reusable workflow** | A workflow that is called by another workflow, for example the review and the regression |
| **Rule catalogue** | The file `cpi-rules.yaml` that holds all review rules |
| **Run artifact** | A file attached to a run, such as a report, that can be downloaded from the run page |
| **Run summary** | The page of results shown at the bottom of a run |
| **Script collection** | A CPI artifact that holds reusable Groovy scripts |
| **Security artifact** | A credential stored in CPI: user credentials, a secure parameter or an OAuth2 credential |
| **Service key** | The client ID and secret that give the workflows access to a CPI tenant |
| **Severity** | How a review rule counts. *Error* fails the gate. *Warning* is shown but never fails it |
| **ServiceNow number** | The incident (`INC`) or change (`CHG`) number followed by 7 digits that identifies the request |
| **SKIP** | A review result: the check could not run because an earlier check failed or a value was missing |
| **Tenant** | One CPI installation, for example the Dev tenant |
| **Value mapping** | A CPI artifact that holds lookup tables |
| **Version** | A saved version of an artifact in CPI. Only versions can be transported |
| **Workflow** | A GitHub Actions automation, started from the Actions tab with **Run workflow** |
