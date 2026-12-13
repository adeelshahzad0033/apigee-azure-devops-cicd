# Setup and execution

## 1. Prerequisites

- Azure DevOps Services project, Git repository, self-hosted Linux agent pool `Demo-Apigee-Linux`, and Bash.
- Tools on each agent: Mike Farah yq v4, jq, curl, zip, unzip, git, grep, sed, Python 3, Node.js and apigeelint. Pin approved versions in the real agent image.
- Network reachability to the management servers and trusted TLS certificates. Use HTTPS; install the required internal CA rather than disabling certificate verification.
- Apigee organization and environments already created; required virtual hosts, target servers, KVMs, shared flows and TLS resources already provisioned. This pipeline promotes proxy bundles only.
- Dedicated management accounts with scoped export, import and deployment permissions. Repository build identity needs permission to read and contribute to the environment branches. Restrict branch and pipeline access.

## 2. Azure DevOps configuration

Create branches `dev`, `uat`, `sandbox`, `prod`, with the same approved proxy inventory/configuration in each. Commit the portfolio files to the repository. Configure the pipeline using `azure-pipelines-api-deployment.yml`.

Create four authorized variable groups: `demo-apigee-vars-dev`, `demo-apigee-vars-uat`, `demo-apigee-vars-sandbox`, `demo-apigee-vars-prod`.

| Variable | Example / purpose |
|---|---|
| `APIGEE_MGMT_URL` | `https://mgmt-dev.example.invalid` (fictional; no trailing slash or /v1) |
| `APIGEE_USERNAME` | Dedicated management user; secret where appropriate |
| `APIGEE_PASSWORD` | Secret variable, never commit or echo |

The main YAML uses organization `demo-org`; replace it with the approved organization if testing. Source and target variable groups provide their respective management connection details. The example uses the same organization name for all environments.

Create Azure DevOps environments `Demo-Apigee-Dev`, `Demo-Apigee-UAT`, `Demo-Apigee-Sandbox`, `Demo-Apigee-Prod`. Configure approvals, branch controls and exclusive locks as appropriate in Azure DevOps (not in this YAML). Restrict production to authorized operators. Serialize promotion runs to avoid simultaneous changes to the same environment and branch. Keep exported artifacts private with short retention; proxy bundles may contain sensitive configuration.

## 3. Inventory and runtime parameters

`config.yml` contains a fictional proxy name and a per-environment virtual host and target server mapping. Replace with your own approved values and ensure the selected source proxies are deployed. The substitution mode supports at most one VirtualHost per ProxyEndpoint and one LoadBalancer Server per TargetEndpoint. Multi-host or multi-server configurations require explicit mapping or reviewed manual editing. Direct URL targets are not rewritten. XML serialization can change formatting; review the resulting bundle. Keep the inventory consistent across branches.

| Parameter | Meaning |
|---|---|
| `sourceEnv` | Environment from which active proxy bundles are exported |
| `targetEnv` | Environment to which bundles are imported |
| `proxySelection` | `select` or `all` inventory entries |
| `selectedProxies` | Comma-separated names for `select`; `N/A` for `all` |
| `applyAutoSubstitutions` | `true` applies mapped virtual host and server references; `false` leaves bundle XML as-is |
| `toBeDeployed` | `false` imports only; `true` imports and requests deployment |

Example non-production run: source `dev`, target `uat`, selection `select`, selected proxy `demo-customer-v1`, substitutions `true`, deployment `false`. Use distinct source and target environments for promotions. Before enabling deployment, review the imported revision and its configuration in the target environment.

## 4. Stage flow

1. **Validate:** check prerequisites and build the proxy list from the inventory.
2. **Fetch and lint:** check management connectivity, find a single reported revision for each selected proxy, download and extract the bundle, run apigeelint, publish selected bundles. The exporter rejects ambiguous multiple-revision results rather than guessing; the reported revision still requires operator validation of runtime health.
3. **Git synchronization:** download linted artifacts, commit selected proxy directories to the source branch, and record the synchronized commit SHA. Existing unrelated Git files are not intentionally staged.
4. **Target import/deploy:** check out the synchronized commit; use the target variable group and optional XML substitutions, package the bundle, import a new revision, and optionally request deployment using `override=true`. The pipeline fails on reported import/deployment errors.
5. **Production synchronization:** only when production is the target and deployment is enabled, export the reported production revisions and synchronize the production branch. This is not a substitute for runtime readiness testing.

## 5. Operational boundaries

- `override=true` avoids an explicit undeploy-first step, but zero downtime is not guaranteed. Basepath changes and multiple deployed revisions need explicit handling. Confirm behavior on the installed Edge version. See [Apigee deployment API documentation](https://docs.apigee.com/api-platform/deploy/deploy-api-proxies-using-management-api).
- Management HTTP success does not establish message processor readiness. Verify deployment status and execute authenticated smoke tests before accepting a release. Production synchronization currently depends on management responses, not a full readiness gate.
- There is no automatic rollback. Record the previously deployed revision and use the approved operational rollback procedure if necessary. An import-only run still creates revisions and Stage 3 writes to Git.
- The workflow exports from a live source environment rather than starting exclusively from a Git release tag. If substitutions are disabled, the synchronized source bundle is used unchanged; separately edited target bundles are not automatically included.
- Restrict self-hosted agents, variable groups and artifacts. Avoid printing secret values; credentials passed to curl can still be visible to privileged local processes. Use isolated agents and organization-approved credential mechanisms.
- Test Azure DevOps template expansion, agent dependencies, permissions, management API response formats and all failure paths on disposable non-production resources before enabling production use.
