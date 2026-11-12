# Regression Testing

## Purpose

Regression testing calls the deployed iFlows of a package with prepared test cases and checks the answers. Use it to confirm that a change did not break an interface, before the change is transported.

The test cases are [Bruno](https://www.usebruno.com/) collections stored next to the package in the source repository. The tests run on the **Dev** tenant.

The same tests run automatically inside the [Transport (CI/CD)](2-Transport-CICD) workflow, right after the review. A failed test stops the run before INT.

Workflow name in GitHub Actions: **bMx CPI Regression**

## Diagram

```mermaid
flowchart LR
    S([Start run]) --> B[Find test cases of the package]
    B --> R[Run each Bruno collection on Dev]
    R --> P[Summary and report]
    P --> X{Any test failed?}
    X -- No --> OK([Passed])
    X -- Yes --> KO([Failed])
```

## What it needs

- The iFlow to test is **deployed on the Dev tenant**.
- The package folder in the source repository contains a `Test_Cases` folder with at least one Bruno collection (a folder with a `bruno.json` file):

```
<package>/
├── <artifact>.zip
├── Package_Details/
└── Test_Cases/
    └── <iFlow ID>/          Bruno collection
        ├── bruno.json
        ├── environments/
        └── *.bru            one file per test case
```

- Test cases are read from branch `dev` of the source repository by default.
- The settings in the GitHub environment `DEV` are filled in (tenant address, token address, credentials). See [Secrets and Variables](3-Secrets-and-Variables).

If a package has no test cases, the run ends with the result `no-tests` and does not fail.

### Writing test cases

- Add one `.bru` file per test case. Start the name with a short ID, for example `P03` for a positive case and `N02` for a negative case. The ID is what you use to select a test later.
- Group test cases in folders, for example `01 Mapping - Positive` and `02 Mapping - Negative`.
- Name the collection after the iFlow ID.
- Commit the collection to the `Test_Cases` folder of the package on branch `dev`.

## How to run it

1. Open the **Actions** tab of the repository.
2. Select **bMx CPI Regression**.
3. Click **Run workflow**, fill in the form and start it.
4. When the run ends, read the **summary** on the run page.

### Form fields

| Field | Required | What to enter | Example |
|---|---|---|---|
| Package | Yes | Package folder, Package ID or Package name. Case, dots, hyphens and underscores are ignored | `bMx.HRM.itf.employeeData` |
| Environment | No | Target tenant. Only `DEV` is available | `DEV` |
| Branch | No | Branch holding the package folders and test cases. Default `dev` | `dev` |
| Test cases | No | Run only these tests. IDs, names or folders, separated by commas. Empty runs all tests | `P03,N02` |
| Mark the run red when a test case fails | No | Tick to make the run fail on a failed test. Unticked by default for manual runs | unticked |
| Show payloads | No | Shows the input and output body of each request in the summary. Ticked by default | ticked |

### Reading the result

The summary starts with the number of test cases passed, then lists each test case:

| Column | Meaning |
|---|---|
| Test case and name | ID and name of the test |
| Folder | Where the test is stored in the collection |
| Result | ✅ Passed or ❌ Failed |
| Checks | Number of checks that passed out of the total |
| Reason | For a failed test, the first failed check, with a hint when the cause is a known one (missing variable, login failed, endpoint not found, access denied) |

Below the table, failed tests are listed with all their failed checks. With *Show payloads* ticked, each request has a collapsible block with the body sent to the iFlow (before mapping) and the body returned (after mapping). Headers and tokens are never shown.

The overall result is one of:

| Result | Meaning |
|---|---|
| `passed` | All test cases passed |
| `failed` | At least one test case failed |
| `no-tests` | The package has no test cases, so nothing ran |
| `error` | A collection produced no result, for example because settings are missing. See the run log |

The full reports (HTML, JSON, JUnit) can be downloaded from the run as the artifact `bruno-reports-…`. They are kept for 14 days.

## Steps

| Step | What happens |
|---|---|
| **Find the branch** | Checks that the branch exists in the source repository. |
| **Find test cases** | Looks for the package folder and lists the Bruno collections in its `Test_Cases` folder. |
| **Run Bruno** | Runs each collection, one after the other, against the Dev tenant. Before each run it warns about variables used in the tests but not defined. |
| **Report** | Builds the summary and the downloadable reports. |
| **Result** | Sets the overall result. The run is marked red when a test failed, if that option is on. |

## Related pages

- [Transport (CI/CD)](2-Transport-CICD)
- [Maintain: Regression](3-Maintain-Regression)
- [Secrets and Variables](3-Secrets-and-Variables)
- [FAQ](4-FAQ)
