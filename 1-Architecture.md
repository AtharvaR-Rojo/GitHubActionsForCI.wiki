# Architecture

## Purpose

This page describes the overall architecture of the DevOps framework: its components, the way they interact, and the controls that apply to every change. The procedures for each component are described on the pages referenced in the component table.

## Framework Overview

```mermaid
flowchart LR
    DEVR([Developer])

    subgraph GH[GitHub]
        direction TB
        T[Artifact Transport Workflow]
        R[Review Artifacts Workflow]
        G[Regression Testing Workflow]
        S[AWS Security Artifacts Workflow]
        REPO[(integration-sapCPI<br/>branches dev, int, val, prd)]
    end

    subgraph CI[SAP CI tenants]
        direction TB
        D[Dev]
        I[INT]
        V[VAL]
        P[PRD]
    end

    AWS[(AWS Secrets Manager)]

    DEVR --> T
    DEVR --> R
    DEVR --> G
    DEVR --> S
    T --> R
    T --> G
    T <--> REPO
    T -->|extract| D
    T -->|deploy| I
    T -->|deploy| V
    T -->|deploy| P
    G -->|test calls| D
    S --> AWS
    S -->|deploy credentials| D
```

The framework consists of GitHub Actions workflows that operate on the SAP CI tenants, on the repository that holds the integration content, and on AWS Secrets Manager for credentials. Developers start the workflows from the Actions tab of the repository. The configuration and credentials of each environment are held in GitHub environments.

## Components

| Component | Function | Documentation |
|---|---|---|
| Source repositories | `integration-devops-framework` holds the workflows and the review rules. `integration-sapCPI` holds the integration content, with one branch per environment | [Repository Structure](Repository-Structure), [Environments and Branches](Environments-and-Branches) |
| Repository synchronisation | Scheduled commit of the Dev tenant content to branch `dev` | This page |
| Artifact transport workflow | Promotes artifacts from Dev through INT and VAL to PRD, with approvals | [Artifact Transport Workflow (CI/CD Pipeline)](Artifact-Transport-Workflow) |
| Review workflow | Checks artifacts against the review rules. Called by the transport workflow and available as a manual run | [Review Artifacts Workflow](Review-Artifacts-Workflow) |
| Regression testing workflow | Executes the test cases of a package against the Dev tenant | [Regression Testing Workflow](Regression-Testing-Workflow) |
| AWS security artifacts workflow | Stores credentials in AWS Secrets Manager and deploys them to SAP CI | [AWS Security Artifacts Workflow](AWS-Security-Artifacts-Workflow) |
| Environment configuration | GitHub environments hold the tenant addresses, credentials and approval rules | [Secrets and Variables](Secrets-and-Variables) |

## Change Lifecycle

```mermaid
flowchart LR
    S([Start]) --> E[Extract from Dev]
    E --> R[Review]
    E --> T[Regression]
    R --> I[Deploy to INT]
    T --> I
    I --> VA{{VAL approval}}
    VA --> V[Deploy to VAL]
    V --> PA{{PRD approval}}
    PA --> P[Deploy to PRD]
```

A pipeline run processes one package and one or more of its artifacts. The run proceeds through the following stages:

1. The active versions of the selected artifacts are read from the Dev tenant and committed to branch `dev`.
2. The review and the regression tests are executed. A failure in either stops the run.
3. The artifacts are deployed to INT.
4. After approval, the artifacts are deployed to VAL.
5. After a second approval, the artifacts are deployed to PRD.

Each deployment also commits the artifact files to the branch of the corresponding environment, so that the repository records the content of each environment.

## Repository Synchronisation

A scheduled process synchronises the content of the Dev tenant with the `dev` branch of `integration-sapCPI` once a day. Integration flows, value mappings and script collections are committed under the path `<PackageID>/<ArtifactID>`. Only the development environment is synchronised.

## Quality Control

Two controls precede every deployment to INT.

The review applies the rule catalogue to the selected artifacts. The catalogue is a configuration file, so rules can be added, modified or deactivated without changing the workflow code. A rule of severity *error* fails the quality gate. A rule of severity *warning* is reported only.

The regression tests are Bruno collections stored with the package. They call the deployed integration flows on the Dev tenant and check the responses.

## Security Artifact Management

Credentials are stored in AWS Secrets Manager and deployed to SAP CI from there. Developers require no access to AWS or to the security material screen of SAP CI. The update of the AWS secret and the deployment to SAP CI are separate steps, and each requires approval.

GitHub authenticates to AWS with a short-lived identity token (OIDC). No AWS keys are stored in the repository.

## Access and Configuration

The workflows authenticate to the SAP CI APIs with OAuth2 client credentials (service key). Access to the content repository uses a personal access token. The credentials and tenant addresses are stored per environment as GitHub environment secrets and variables, and no values are written in the workflow files.

## Control Points

| Control | Effect |
|---|---|
| Approval before VAL and before PRD | A designated reviewer approves each promotion |
| Review and regression gates | A failed check stops the run before INT |
| Deployment lock | Two runs cannot deploy the same artifact into the same environment at the same time |
| Older-run check | A newer run cannot pass an approval gate while an older run for the same artifact is still waiting |
| Credential approvals | The AWS update and the SAP CI deployment each require approval |
| Traceable commits | Each commit message contains the Explore code, the ServiceNow number, the developer's last name and the change description |

## Design Characteristics

- The review, the regression tests and the environment promotion are reusable workflows. The transport workflow calls them and contains no deployment logic of its own.
- The review rules are held in a configuration file, separate from the engine that applies them.
- Environment-specific values are held in GitHub environments and not in the code.
- One branch of the content repository corresponds to each environment.

## Related Pages

- [Environments and Branches](Environments-and-Branches)
- [Repository Structure](Repository-Structure)
- [Artifact Transport Workflow (CI/CD Pipeline)](Artifact-Transport-Workflow)
