# Azure Backup Smart Tiering automation

An audit-first Azure Automation runbook that finds Azure VM backup policies where Vault Archive
Smart Tiering is missing or disabled and enables `TierRecommended` without changing schedule,
retention or tags. Version 1.1 adds the guards that an adversarial review of 1.0 found missing:
an archive-eligibility gate, per-policy error isolation, a fail-closed apply contract, terminal
tracking of the asynchronous update, and full post-write verification.

> **Status:** 1.1 is live-qualified on the same empty-canary fixture as 1.0 (2026-08-25: unfiltered
> audit, `DoNotTier` → `TierRecommended` apply, idempotent repeat, and every fail-closed guard) and is
> validated offline by a 45-scenario behavioural harness that executes the real runbook against a
> mocked ARM transport. See [docs/validation.md](docs/validation.md) for exactly what has and has not
> been proven live, and [CHANGELOG.md](CHANGELOG.md) for what changed in 1.1. The
> [2026-09-27 new-tenant record](docs/LIVE-TEST-2026-09-27.md) adds the first live write to a
> single-item policy protecting a real test VM, made with the `AllowWriteWithoutETag` override.

> **Which tiering product?** This changes an Azure VM **backup policy** so Azure can archive eligible
> recovery points. [Blob Storage smart tier](https://github.com/kevo099/azure-storage-smart-tier-automation)
> changes a **storage account's default blob access tier** and has different eligibility and costs.

> **Part of an Azure governance suite.** The [suite overview](https://github.com/kevo099/azure-enterprise-policy-baseline/blob/main/docs/SUITE.md)
> lists every component, which tool to use when, and the live-test evidence.

> **Runtime notice:** Microsoft support for PowerShell 7.4
> [ended on 2026-11-10](https://learn.microsoft.com/powershell/scripting/install/powershell-support-lifecycle).
> Under Azure Automation's
> [retirement policy](https://learn.microsoft.com/azure/automation/automation-runtime-retirement-policy), runbooks on a
> retired runtime can still be created and run, but they get no security updates and may be limited to fewer
> instances. PowerShell 7.6 runtime environments are generally available, and 7.6 is supported until 2028-11-14. The
> fixture and publish helper in this repository still create and link a 7.4 runtime. **The move to 7.6 is not
> released yet:** one read-only audit
> [completed on 7.6](docs/validation.md#11--health-check-and-powershell-76-compatibility-2026-10-19) on 2026-10-19,
> and no write is recorded on 7.6.

## Start here

| Your goal | Follow this path |
|---|---|
| Deploy and understand this Backup Automation canary | [Standalone walkthrough](docs/replicate-in-azure.md): tools, permissions, exact commands, expected results, recovery, and cleanup |
| Deploy the Policy + Automation showcase together | [Combined walkthrough](https://github.com/kevo099/azure-enterprise-policy-baseline/blob/main/docs/REPLICATE-POLICY-AUTOMATION.md); it owns the shared resource group |
| Inspect an existing deployment | [Portal inspection guide](docs/inspection-guide.md); no deployment required |
| Review the code without deploying | [Local validation](#local-validation) and [recorded qualification](docs/validation.md) |

For your first deployment, keep the chosen walkthrough open and follow it in order. The examples
below explain individual operations and are not a second end-to-end deployment procedure.

## What it changes

Smart Tiering is configured on each Recovery Services vault child backup policy — not on the vault:

```text
Microsoft.RecoveryServices/vaults/backupPolicies
```

For Azure VM policies the intended change is:

```json
{
  "tieringPolicy": {
    "ArchivedRP": {
      "tieringMode": "TierRecommended"
    }
  }
}
```

| Policy state | Audit result | Apply behaviour |
|---|---|---|
| Not an Azure VM policy (SQL, SAP HANA, files) | `SkippedUnsupportedWorkload` | No write |
| Vault is zone-redundant | `SkippedZoneRedundantVault` | No write (archive tier is unsupported on ZRS) |
| `TierRecommended` | `AlreadyCompliant` | No write |
| `TierAfter` | `AlreadyEnabledAlternateMode` | Preserved; no write |
| Unknown / `Invalid` mode | `SkippedUnknownMode` | No write |
| No monthly/yearly retention of at least `MinimumRetentionMonths` (9) | `SkippedNoArchiveEligibility` | No write — nothing in the policy can ever reach the archive tier |
| Protected-item count missing from the API response | `SkippedProtectedItemsUnknown` | No write — fail closed |
| Protects more items than `MaxProtectedItemsPerPolicy` (0) | `SkippedProtectedItemsExceedLimit` | No write until the limit is raised deliberately |
| Protects items and the API returned no ETag | `SkippedNoConcurrencyToken` | No write unless `AllowWriteWithoutETag=true` |
| Missing or `DoNotTier`, eligible | `WouldEnableTierRecommended` | Set `TierRecommended`, follow the operation, verify → `EnabledAndVerified` |

Writes are only attempted with `Apply=true`, and only after the whole scope has been classified
and the preflight guards (below) pass. A vault whose storage redundancy cannot be read is reported
as an error and its policies are not evaluated; any discovery error aborts an apply run before the
first write.

## Why this exists

Azure provides a Portal control and the `Set-AzRecoveryServicesBackupProtectionPolicy` cmdlet, but
no field-level Smart Tiering `PATCH`, vault-wide switch, built-in Azure Policy remediation, or
dedicated CLI flag for existing policies. REST and CLI updates operate on a complete backup policy,
and modifying a policy that protects items re-applies it to every one of those items.

This runbook adds the orchestration needed to do that safely for one policy at a time, or for a
bounded, reviewed set:

- system-assigned managed-identity authentication (no Az modules, no secrets);
- audit-only by default;
- exact vault and policy filters that fail closed (a blank or misspelled filter never widens scope);
- eligibility, protected-item and change-count guards evaluated before the first write;
- fresh reads before mutation and a structural pre-write comparison;
- the asynchronous update followed to a terminal state;
- tags preserved and every non-tiering property verified after the write;
- per-policy error isolation and honest write accounting (submitted / verified / failed / unknown);
- idempotent repeat execution.

## Repository contents

```text
src/Enable-SmartTiering.ps1              Azure Automation runbook (1.1)
infra/test-environment.bicep              Empty two-vault canary fixture
infra/rbac/*.template.json                Portable custom-role definitions
tests/StaticValidation.ps1                Parser and safety-marker checks
tests/BehaviorHarness.ps1                 Behavioural harness: real runbook + mocked ARM (45 scenarios)
scripts/publish-runbook.sh                Publish + link runtime + fetch-back hash check (release pipeline safe)
tests/test_publish_runbook.py             Exact-byte upload and asynchronous-operation regressions
scripts/discovery-role.sh                 Grant / revoke the RG-scoped discovery reader role
scripts/ring-role.sh                      Grant / revoke the ring-scoped policy remediator role
docs/replicate-in-azure.md                Step-by-step replication with the checkpoint expected at each step
docs/gotchas.md                           Everything that bit us — read before the first Apply=true
docs/design-and-limitations.md            Method comparison, limitations, hardening status
docs/validation.md                        Sanitised live-test evidence (1.0) and 1.1 verification
docs/LIVE-TEST-*.md                       Dated sanitized live-test records (2026-09-06, 2026-09-27)
docs/inspection-guide.md                  Azure Portal inspection path
CHANGELOG.md                              What changed in 1.1 and why
.github/workflows/validate.yml            Static checks, harness, PSScriptAnalyzer, RBAC and Bicep CI
```

Raw subscription IDs, principal IDs, role-assignment IDs, job IDs and live Portal links are
intentionally excluded.

> **Replicating this?** Follow [docs/replicate-in-azure.md](docs/replicate-in-azure.md) end to end and read
> [docs/gotchas.md](docs/gotchas.md) first. To reproduce the retained Azure Policy + Azure Automation
> showcase together, use the
> [canonical combined guide](https://github.com/kevo099/azure-enterprise-policy-baseline/blob/main/docs/REPLICATE-POLICY-AUTOMATION.md).
> The sections below are the reference behind those guides.

## Prerequisites

- An Azure subscription (commercial Azure — the runbook uses `management.azure.com` and the
  public identity audience; sovereign clouds are not supported) where you can create the
  isolated test resources.
- Subscription-level permission to create the new resource group; Contributor on the canary group
  for its resources and runbook; Owner or User Access Administrator on that group for custom-role
  definitions and assignments, including revocation. Contributor alone cannot write RBAC.
- Linux or WSL with Bash 4 or newer, Git, `curl`, `jq`, Python 3, and GNU coreutils (`sort -V` and `sha256sum`).
  The role helpers also require Linux `/proc/sys/kernel/random/uuid`; native macOS is not supported.
- Azure CLI 2.75.0 or newer with the experimental `automation` extension pinned
  to the qualified version `1.0.0b2`.
- Bicep CLI and local PowerShell 7.6 or 7.4 for validation. The Bicep fixture creates the separate
  PowerShell 7.4 Runtime Environment in Azure Automation (no packages required).
- A deliberate RBAC and change-approval decision before applying beyond a canary resource group.

See [walkthrough Step 0](docs/replicate-in-azure.md#0-prerequisites-and-source-pin) for installation
links, version checks, the immutable source pin, and explicit tenant/subscription selection.

## Deploy the empty test fixture

Create a **new, empty** resource group, then deploy the Bicep fixture. The deployment is
incremental: if a vault or policy with the same name already exists it will be **overwritten**,
so use names that do not exist anywhere in the subscription.

```bash
set -euo pipefail
SUBSCRIPTION_ID="<subscription-id>"
TEST_RESOURCE_GROUP="<test-resource-group>"
AZURE_REGION="<azure-region>"
RG_CANARY_VAULT="<rg-canary-vault>"
SUBSCRIPTION_CANARY_VAULT="<subscription-canary-vault>"
AUTOMATION_ACCOUNT="<automation-account>"

test "$(az group exists \
  --subscription "$SUBSCRIPTION_ID" \
  --name "$TEST_RESOURCE_GROUP")" = "false"

az group create \
  --subscription "$SUBSCRIPTION_ID" \
  --name "$TEST_RESOURCE_GROUP" \
  --location "$AZURE_REGION" \
  --output none

# Fails if the newly created group is not still empty in the exact subscription.
test "$(az resource list \
  --subscription "$SUBSCRIPTION_ID" \
  --resource-group "$TEST_RESOURCE_GROUP" \
  --query 'length(@)' -o tsv)" = "0"

az deployment group create \
  --subscription "$SUBSCRIPTION_ID" \
  --resource-group "$TEST_RESOURCE_GROUP" \
  --template-file infra/test-environment.bicep \
  --parameters \
    resourceGroupScopeVaultName="$RG_CANARY_VAULT" \
    subscriptionScopeVaultName="$SUBSCRIPTION_CANARY_VAULT" \
    automationAccountName="$AUTOMATION_ACCOUNT" \
    backupPolicyName=smart-tiering-remediation-canary \
    testPolicyTieringMode=TierRecommended \
    retainForInspection=true \
  --output none
```

`testPolicyTieringMode=TierRecommended` leaves both canary policies compliant. The replication guide
fetches one exact zero-item policy and seeds only its archive-tier block for the write proof. Do not
re-run the full fixture merely to change a retained policy: Azure-added defaults can introduce an
unrelated update diff.

The Bicep file creates the Automation Account, the PowerShell 7.4 runtime environment, two empty
vaults and one canary policy in each vault. It does **not** import the runbook or create RBAC
definitions/assignments. Each new vault also receives service-created default policies
(`DefaultPolicy`, `EnhancedPolicy`, `HourlyLogBackup`); 1.1 classifies the first two as
`SkippedNoArchiveEligibility` because they have no monthly/yearly retention.

## Publish the runbook

Use the publisher from the [walkthrough's pinned revision](docs/replicate-in-azure.md#0-prerequisites-and-source-pin).
It creates the runbook when needed, uploads the exact file bytes, links `PowerShell74`, publishes,
and compares the fetched draft and published SHA-256 with the local file. It discovers the
Automation Account's region unless `LOCATION` is explicitly supplied, and exits nonzero if any
content, publication-state, or runtime check fails.

```bash
SUBSCRIPTION_ID="<sub>" RESOURCE_GROUP="<rg>" AUTOMATION_ACCOUNT="<account>" scripts/publish-runbook.sh
```

Azure CLI `@file` expansion removed the source's final newline during the
[2026-09-06 live test](docs/LIVE-TEST-2026-09-06.md). The helper therefore sends the documented
[draft-content PUT](https://learn.microsoft.com/en-us/rest/api/automation/runbook-draft/replace-content?view=rest-automation-2024-10-23)
with `curl --data-binary` and follows an asynchronous response before checking the bytes.
Record the printed SHA-256 with the source commit.

## RBAC model

For a resource-group run, `scripts/discovery-role.sh grant|revoke` renders a collision-resistant reader
definition whose assignable scope is only that resource group. `scripts/ring-role.sh grant|revoke`
does the temporary remediator half, also with the resource group as its only assignable scope. The
subscription-assignable `infra/rbac/discovery-reader-role.template.json` remains available only for
deliberate `ScopeType=Subscription` discovery.

Assign:

- **Azure Backup Smart Tiering Discovery Reader** — at resource-group scope for
  `ScopeType=ResourceGroup` runs; at subscription scope only when you need
  `ScopeType=Subscription` discovery.
- **Azure Backup Smart Tiering Policy Remediator - `<scope-hash>`** — only at the resource group that contains the
  policies you intend to change.

Be explicit about what the writer role is: `Microsoft.RecoveryServices/Vaults/backupPolicies/write`
is **full policy-update authority**. Anyone who can publish or start this runbook — or any other
runbook in the same account — can change schedules and retention with the managed identity, which
changes how long recovery points live. The role grants no direct delete action, and `NotActions`
cannot restrict permissions granted by another role. Keep the account dedicated, keep the
assignment narrow, and treat "start runbook" permission as writer-equivalent.

## Parameters

| Parameter | Default | Meaning |
|---|---|---|
| `SubscriptionId` | required | Subscription to scan |
| `ScopeType` | required | `ResourceGroup` or `Subscription` |
| `ResourceGroupName` | | Required for `ResourceGroup`; **rejected** for `Subscription` (1.0 silently ignored it) |
| `VaultName` | | Exact vault name. A whitespace-only value is rejected, never treated as "no filter" |
| `PolicyName` | | Exact policy name, same rules |
| `Apply` | `false` | Audit only unless `true` |
| `AllowUnfilteredApply` | `false` | `Apply=true` without both filters is refused unless this is `true` |
| `AllowWriteWithoutETag` | `false` | A candidate that protects items but has no ETag is skipped (`SkippedNoConcurrencyToken`) unless this is `true` — set it only inside an exclusive change window |
| `MaxChanges` | `1` | Apply aborts before any write if more policies would change |
| `ExpectedMatches` | `0` | If >0, apply aborts unless exactly this many Azure VM policies matched the filters |
| `MaxProtectedItemsPerPolicy` | `0` | Candidates protecting more items are skipped; raise deliberately |
| `MinimumRetentionMonths` | `9` | Eligibility threshold (minimum 9): monthly/yearly retention needed before any recovery point can become archive-eligible (≥3 months age + ≥6 months left). Only `Months`/`Years` units count |
| `OperationTimeoutSeconds` | `600` | Budget for following the asynchronous update (max 1800) |
| `JobTimeBudgetSeconds` | `8400` | No new write starts after this much job time; the job then fails closed with `SkippedJobBudgetExhausted` rows (Azure Automation stops cloud jobs at three hours) |
| `RequestTimeoutSeconds` | `100` | Per-request timeout |
| `ApiVersion` | `2025-08-01` | Recovery Services API version |

Every result row is one JSON object with `timestamp`, `vaultId`, `policyId`, `policyType`,
`protectedItemsCount`, `retentionHorizonMonths`, `previousMode`, `currentMode`, `action`, `stage`,
`operationStatus` and `message`. Once execution reaches the result section, the last output line is
`SUMMARY {...}` with `policiesMatched`, `candidates`, `policiesWritten` (verified),
`writesSubmitted`, `writesUnknown`, `writesFailed`, `writesSkipped`, `errors` and `abortReason`.
Null values are emitted as JSON `null`.

Failures before that section do not have a summary: parameter binding, script-level parameter
validation, managed-identity token acquisition, and a top-level vault-list failure such as the
expected no-reader 403. Use the Azure Automation job status and Error stream for those failures.
Also distinguish an attempted request from a verified change: a reader-only apply that receives 403
reports `writesSubmitted=1`, `writesFailed=1`, and `policiesWritten=0`.

## Run audit first

```bash
az automation runbook start \
  --subscription "<subscription-id>" \
  --resource-group "<test-resource-group>" \
  --automation-account-name "<automation-account>" \
  --name Enable-SmartTiering \
  --parameters \
    SubscriptionId="<subscription-id>" \
    ScopeType=ResourceGroup \
    ResourceGroupName="<test-resource-group>" \
    VaultName="<rg-canary-vault>" \
    PolicyName=smart-tiering-remediation-canary \
    Apply=false
```

Review the job output. A newly deployed fixture reports `AlreadyCompliant` because both policies
start as `TierRecommended`. A mutation proof requires the exact-policy seed, reader-readiness
check, temporary writer grant, and cleanup in [walkthrough Steps 5–9](docs/replicate-in-azure.md#5-grant-rg-only-reader-access-and-seed-only-the-exact-policy).
That sequence requires one `WouldEnableTierRecommended` audit result, one verified apply, then
zero writes with `AlreadyCompliant` on repeat. With the defaults (`MaxChanges=1`,
`MaxProtectedItemsPerPolicy=0`) the runbook writes at most one empty policy. An audit job alone does
not prove writer authorization or successful remediation.

For subscription discovery, set `ScopeType=Subscription` and omit `ResourceGroupName`. Audit
freely; applying at subscription scope requires `AllowUnfilteredApply=true` or exact filters and
is still bounded by `MaxChanges`.

No recurring schedule is created by this repository.

## Mutation canary track (`DoNotTier` → `TierRecommended`)

Do not redeploy the full retained fixture to seed a write. Follow the exact-policy GET → sanitized
PUT procedure in [docs/replicate-in-azure.md](docs/replicate-in-azure.md). It first requires
`protectedItemsCount=0`, removes read-only response members, changes only
`tieringPolicy.ArchivedRP`, and records a pre/post non-tiering diff. Then run audit → bounded apply →
apply again and expect `WouldEnableTierRecommended` → `EnabledAndVerified`
(`writesSubmitted=1`, `policiesWritten=1`) → `AlreadyCompliant` (`policiesWritten=0`).

## Teardown

The default walkthrough removes temporary writer access and leaves the reader and inspection
resources alive. For a dedicated Automation-only group, use its [guarded teardown](docs/replicate-in-azure.md#11-optional-teardown)
to inspect current ownership, remove the two custom roles and assignments, delete the group, and
wait for confirmed deletion. An originally empty fixture may have changed since deployment.
If the group is shared with the Policy showcase, use the combined guide's coordinated cleanup.

## What has been validated

- **1.0, live (2026-08-24):** resource-group and subscription audit / apply / idempotence cycles on
  two empty V1 policies; `DoNotTier` → `TierRecommended`; schedule and retention unchanged;
  repeated apply wrote nothing. See [docs/validation.md](docs/validation.md).
- **1.0, live audit (2026-08-25):** an unfiltered resource-group audit selected the
  service-created daily-only `DefaultPolicy` and `EnhancedPolicy` as write candidates — the
  defect that motivated the 1.1 eligibility gate.
- **1.1, offline:** `tests/BehaviorHarness.ps1` runs the real runbook through 45 scenarios
  (classification, filters, guards, pagination, throttling, token refresh, 202 + operation
  tracking, unknown outcomes, byte-stable date strings and tags, structural verification incl.
  sibling tiering members, fail-closed redundancy/protected-item facts, foreign-URL refusal,
  ambiguous-write reconciliation, error isolation).
- **1.1, live (2026-08-25):** unfiltered audit (daily-only defaults skipped as ineligible), `DoNotTier`
  → `TierRecommended` apply with post-write verification, idempotent repeat, and the whitespace /
  unfiltered / misspelled-name guards all failing closed before any write — as an additional runbook in
  the same Automation Account. Details in [docs/validation.md](docs/validation.md).
- **1.1, fresh live replica (2026-08-31):** published bytes matched source, RG-only audit → bounded
  apply → idempotent repeat produced `1/0/0` → `1/1/1` → `0/0/0` candidates/submitted/verified,
  non-tiering pre/post hashes matched, and the writer was removed while the reader-only showcase was
  retained. The no-reader 403 also exposed the pre-summary failure boundary documented above.
- **1.1, standalone walkthrough (2026-09-06):** the corrected walkthrough passed exact publication,
  no-reader denial, RG-reader readiness, exact zero-item seed, audit, reader-only write denial,
  bounded apply, idempotent repeat, unchanged non-tiering properties and the strict reader-only
  invariants, with recovery from inconsistent role-deletion reads. See
  [docs/LIVE-TEST-2026-09-06.md](docs/LIVE-TEST-2026-09-06.md).
- **1.1, new tenant and protected policy (2026-09-27):** in a brand-new tenant on a Free Trial
  subscription, with Automation in East US, the combined guide repeated the empty-canary
  `1/0/0` → `1/1/1` → `0/0/0` cycle. An optional extension then targeted one V1 daily policy
  protecting a single real test VM. Both protected-policy guards held: `SkippedProtectedItemsExceedLimit`,
  then `SkippedNoConcurrencyToken` because no ETag was returned. With `AllowWriteWithoutETag=true` in an
  exclusive test window, the apply verified `1/1/1` with non-tiering properties unchanged, and the repeat
  wrote nothing. That PUT returned `202` and was followed through `Azure-AsyncOperation` to `Succeeded`,
  the first recorded live exercise of the asynchronous branch. See
  [docs/LIVE-TEST-2026-09-27.md](docs/LIVE-TEST-2026-09-27.md).

## Important limitations

- Live writes cover empty Azure VM V1/daily policies and one V1/daily policy protecting a single
  real test VM, written with `AllowWriteWithoutETag=true` in an exclusive test window
  ([2026-09-27](docs/LIVE-TEST-2026-09-27.md)). V2/hourly, tagged, and multi-item policies,
  policies whose items already hold recovery points, and estate-scale runs need their own canaries
  before use; the defaults refuse protected policies until `MaxProtectedItemsPerPolicy` is raised.
- SQL Server and SAP HANA policies are skipped.
- The API returned no ETag during validation (reconfirmed on 2026-09-27 for a protected policy: none
  in the response body or headers), so concurrency protection is the structural pre-write comparison
  plus an operator-enforced exclusive change window. Do not run two apply jobs against the same vault
  at once.
- The runbook issues no DELETE, but a policy update is re-applied to every item the policy
  protects (observed on 2026-09-27 as a `ConfigureBackup` job on the protected item right after
  the write), and a retention change can shorten recovery-point lifetime — which is why the write is
  verified to change nothing but `ArchivedRP`. Recovery points moved to the archive tier carry a
  180-day early-deletion charge. Enabling Smart Tiering does not
  guarantee immediate recovery-point movement; Azure's archive eligibility rules still apply.
- Resource Guard / MUA can block the update; the runbook reports the denial per policy and
  continues with the next policy.
- Commercial Azure only. Archive-tier region support and per-recovery-point dependency rules are
  Azure's; the eligibility gate only rules out policies that can never qualify.

See [docs/design-and-limitations.md](docs/design-and-limitations.md) for the full list and the
hardening status.

## Local validation

Run from the repository root on Linux/WSL after installing PowerShell 7.6 or 7.4, Python 3, `jq`, and
Azure CLI/Bicep (installation links are in walkthrough Step 0). These checks do not authenticate to
Azure or deploy resources. Install PSScriptAnalyzer once in your local PowerShell module directory:

```bash
pwsh -NonInteractive -NoProfile -Command 'Install-Module PSScriptAnalyzer -Scope CurrentUser -Repository PSGallery -Force'
```

Then run the checks. The analyzer command below fails when it finds an error or warning.

```bash
set -euo pipefail
python3 scripts/check_public_content.py
python3 -m unittest discover -s tests -p 'test_publish_runbook.py' -v
pwsh -NonInteractive -NoProfile -File tests/StaticValidation.ps1
pwsh -NonInteractive -NoProfile -File tests/BehaviorHarness.ps1
pwsh -NonInteractive -NoProfile -Command '$findings = @(Invoke-ScriptAnalyzer -Path src/Enable-SmartTiering.ps1 -Severity Error,Warning -ErrorAction Stop); $findings | Format-Table -AutoSize; if ($findings.Count -gt 0) { exit 1 }'
for file in scripts/*.sh; do bash -n "$file"; done
bash tests/ReplicationGuideTrapTest.sh
jq empty infra/rbac/*.json
az bicep build --file infra/test-environment.bicep --stdout > /dev/null
```

## Official references

- [Use Azure Backup Archive tier and enable Smart Tiering](https://learn.microsoft.com/en-us/azure/backup/use-archive-tier-support)
- [Azure Backup archive support matrix](https://learn.microsoft.com/en-us/azure/backup/archive-tier-support)
- [Backup policy Create or Update REST API (asynchronous)](https://learn.microsoft.com/en-us/rest/api/backup/protection-policies/create-or-update)
- [Track asynchronous Azure operations](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/async-operations)
- [Backup policy ARM/Bicep schema](https://learn.microsoft.com/en-us/azure/templates/microsoft.recoveryservices/vaults/backuppolicies)
- [Set-AzRecoveryServicesBackupProtectionPolicy](https://learn.microsoft.com/en-us/powershell/module/az.recoveryservices/set-azrecoveryservicesbackupprotectionpolicy)
- [Azure Automation managed identity](https://learn.microsoft.com/en-us/azure/automation/enable-managed-identity-for-automation)
- [Azure Automation runtime environments](https://learn.microsoft.com/en-us/azure/automation/runtime-environment-overview)
