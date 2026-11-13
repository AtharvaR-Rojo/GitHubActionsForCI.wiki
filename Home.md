# SAP CI DevOps Framework
Welcome to the handover documentation for the SAP Integration Suite (CPI) DevOps framework.

This documentation is a complete guide to the framework: the overall architecture, step-by-step guides for developers (transport, review, security artifacts and regression testing), maintenance instructions for the workflows, rules and settings, and quick answers to common questions. It gives you what you need to deliver integration changes safely from Dev to Production, and to keep the framework running and up to date.

## What the framework does

| Need | What the framework provides |
|---|---|
| Move a change to the next environment | One CI/CD run promotes artifacts Dev → INT → VAL → PRD, with approvals before VAL and PRD |
| Check the quality of an iFlow | A review against the bMx naming and design rules, run automatically or on demand |
| Test an interface | Automated regression test cases run against the Dev tenant |
| Manage credentials safely | Security artifacts are stored in AWS Secrets Manager and deployed to CPI |

## Where to start

| I want to… | Go to |
|---|---|
| Understand the overall setup | [Architecture](1-Architecture) |
| See which environments and branches exist | [Environments and Branches](1-Environments-and-Branches) |
| Find my way around the repositories | [Repo Map](1-Repo-Map) |
| Transport a change | [Transport (CI/CD)](2-Transport-CICD) |
| Review an iFlow | [Review iFlow](2-Review-iFlow) |
| Create or update a security artifact | [Security Artifacts](2-Security-Artifacts) |
| Run or write test cases | [Regression Testing](2-Regression-Testing) |
| Maintain or change the framework | [Maintain: CI/CD](3-Maintain-CICD), [Review Rules](3-Maintain-Review-Rules), [Regression](3-Maintain-Regression), [Security Workflow](3-Maintain-Security-Workflow), [Secrets and Variables](3-Secrets-and-Variables) |
| Find a quick answer | [FAQ](4-FAQ), [Glossary](4-Glossary) |
