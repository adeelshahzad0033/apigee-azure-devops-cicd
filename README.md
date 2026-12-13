# Apigee OPDK | Azure DevOps CI/CD

Sanitized engineering portfolio sample for controlled API proxy promotion across DEV, UAT, Sandbox and Production. This is an adapted version of an existing modular deployment pipeline; customer identifiers and operational details have been replaced with fictional examples. No customer API bundles, credentials or environment exports are included.

## Overview

The pipeline exports selected deployed API revisions from a source Apigee Edge for Private Cloud environment, runs static lint checks, synchronizes the approved source branch, and imports or deploys the corresponding bundles into the target environment. A conditional final stage synchronizes deployed production bundles back to Git.

![Pipeline architecture](docs/pipeline-architecture.png)

## Engineering capabilities

- Parameterized selective or bulk promotion using a proxy inventory.
- Reusable YAML stage and step templates, Bash and Apigee management REST APIs.
- Static analysis with apigeelint; linted bundles transferred between jobs as pipeline artifacts.
- Git synchronization with exact source commit selection for target import.
- Optional target-specific VirtualHost and TargetServer reference substitution.
- Import-only mode (default) or revision deployment with override.
- Azure DevOps environment integration for externally configured approvals/checks.
- Environment-specific credentials supplied through variable groups, mapped to script environment variables.

## Repository layout

| Location | Purpose |
|---|---|
| `azure-pipelines-api-deployment.yml` | Entry point and runtime parameters |
| `config.yml` | Fictional proxy inventory and environment mappings |
| `templates/stages/` | Five stages: validation, export/lint, Git sync, target import/deploy, production sync |
| `templates/steps/` | Five reusable implementation templates |
| `docs/` | Architecture diagram and setup/execution guide |

## Getting started

Read [setup and execution](docs/setup-and-execution.md) before configuring any environment. This sample is for review and non-production validation; it does not provision infrastructure or create Apigee environment resources. An accessible Apigee OPDK instance and Azure DevOps Services project are required for live testing.

## Portfolio adaptations and validation

The original five-stage design and management API workflow have been retained. This portfolio version replaces customer names and Git identity, omits four unused alternative templates, introduces explicit artifact transfer, fixes the proxy-list path, selects the synchronized commit, maps credentials into script environment variables, removes inherited lint exclusions, replaces direct undeployment with revision override, adds stricter failure handling and uses XML-aware substitutions for the supported single-value mapping model. The sample inventory and documentation are newly created.

Static checks are recorded in `docs/validation.md`. Live Azure DevOps template expansion, Apigee deployment, runtime health and approvals have not been verified. Automatic rollback and application smoke tests are not implemented. This is not a production-ready certification.
