# Review iFlow/Artifacts

## Purpose

The iFlow review checks integration content against the bMx naming and design rules before it is transported. Use it on its own to check your work early, without starting a transport.

The same review also runs automatically inside the [Transport (CI/CD)](2-Transport-CICD) workflow, so a change that fails the review never reaches INT.

Workflow name in GitHub Actions: **CPI IFlow Review (Manual)**

## Diagram

```mermaid
flowchart LR
    S([Start run]) --> C[Check inputs]
    C --> F[Read artifacts from the CPI tenant]
    F --> G[Apply the rules]
    G --> R[Summary and report]
    R --> D[Delete the files read from the tenant]
```

## What it needs

- A **package name**, an **iFlow name**, or both. Reviewing everything is not allowed from the manual run.
- The artifact must exist in the tenant. The review reads the **active version** of the artifact straight from the CPI tenant, so you do not need to commit or transport anything first.
- Access to the GitHub environment named in the form (default `DEV`), which holds the tenant settings.

## How to run it

1. Open the **Actions** tab of the repository.
2. Select **CPI IFlow Review (Manual)**.
3. Click **Run workflow**, fill in the form and start it.
4. When the run ends, open it and read the **summary** at the bottom of the run page. The detailed report can be downloaded from the run as `cpi-quality-gate-report`.

### Form fields

| Field | Required | What to enter | Example |
|---|---|---|---|
| Package name | One of package or iFlow | Package name. Wildcards are allowed | `bMx.HRM.itf.*` |
| iFlow ID or name | One of package or iFlow | Artifact ID or name. Wildcards are allowed. Several values can be separated by commas | `bMx-HRM-IF-int-employeeData*` |
| Fail the run if the quality gate fails | No | Tick to make the run fail when the review fails. Leave unticked to only read the result | unticked |
| Environment | No | GitHub environment holding the settings. Default `DEV` | `DEV` |

### Reading the result

Each check ends in one of these results:

| Result | Meaning | Effect on the gate |
|---|---|---|
| ✅ Passed | The rule is met | None |
| ❌ Failed | A rule of severity *error* is not met | The gate is **FAILED** |
| ⚠️ Warning | A rule of severity *warning* is not met | None. Fix it when you can |
| SKIP | The check could not run because an earlier check failed or a value was missing | None |

The summary gives the number of passed, failed and warning checks, and for each finding a short hint on how to fix it. By default the run itself stays green even when the gate is FAILED. Tick the *fail* option if you want the run to turn red, for example to test the behaviour of the transport gate.

Nothing that is read from the tenant is stored. The files exist only during the run and are deleted at its end. The only thing kept is the report with the check results.

## Steps

| Step | What happens |
|---|---|
| **Check inputs** | Stops the run if neither a package name nor an iFlow name was entered. |
| **Read artifacts** | Reads the active version of the selected artifacts, and the package custom tags, from the CPI tenant. |
| **Apply the rules** | Runs every enabled rule from the rule catalogue. See below. |
| **Summary and report** | Writes the summary to the run page and the detailed report as a downloadable file. |
| **Delete files** | Removes everything that was read from the tenant. |

## What the rules cover

The rules are grouped by what they check:

| Group | Checks |
|---|---|
| Package (`PKG-…`) | Package name pattern, allowed business domain and type, consistency with the package tags, no transport of test packages |
| Artifact (`ART-…`) | Artifact name pattern for iFlows, mappings, script collections and value mappings, and consistency with the package |
| iFlow design (`IF-…`) | Trigger prefix, exception handling, use of script collections and message mappings instead of local ones, endpoint names |
| Variables (`IF-02x`) | Headers and properties follow the naming convention |
| Step status (`IF-03x`) | iFlows for verification, transformation, communication, validation and execution set the matching error status |

The rules follow the bMx CPI naming conventions. To change, disable or add a rule, see [Maintain: Review Rules](3-Maintain-Review-Rules).

## Related pages

- [Transport (CI/CD)](2-Transport-CICD)
- [Maintain: Review Rules](3-Maintain-Review-Rules)
- [FAQ](4-FAQ)
