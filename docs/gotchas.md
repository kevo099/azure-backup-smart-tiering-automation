# Gotchas

Everything on this page was hit for real while building, reviewing or live-qualifying this runbook.
Read it before the first `Apply=true`.

## Cost and irreversibility

- `TierRecommended` hands the decision to Azure: eligible recovery points move to the vault-archive tier
  when Azure recommends it. Restores from archive take hours and are billed for rehydration. Nothing
  moves back automatically.
- Only policies with **monthly or yearly retention of at least 9 months** can ever produce an
  archive-eligible recovery point (≥ 3 months old with ≥ 6 months left). Daily-only policies are rejected
  by ARM with `400 BMSUserErrorInvalidPolicyInput` — 1.0 recorded that as an `Error` row, 1.1 skips them
  with `SkippedNoArchiveEligibility` and never sends the PUT.
- A backup policy PUT is a **full-document write**. The runbook preserves JSON values, including
  date-like strings, removes read-only members, changes the archive-tier block and serializes the whole
  policy. Verification compares structure and values, not original whitespace or byte layout. A concurrent
  edit can still be overwritten when the API returns no ETag — see `AllowWriteWithoutETag` below.
- Every policy write re-configures the items that policy protects. In the
  [2026-09-27 live test](LIVE-TEST-2026-09-27.md), Azure started a `ConfigureBackup` job on the single
  protected item right after the runbook's write; it completed in about 10 seconds. Microsoft's
  [crash-consistent backup article](https://learn.microsoft.com/en-us/azure/backup/backup-azure-vms-agentless-multi-disk-crash-consistent#option-2-modify-the-backup-policy-to-change-from-applicationfile-system-consistent-backup-to-crash-consistent-backup)
  shows a Configure backup job for each VM after a policy modification; only one item was observed
  here, so per-item scaling was not measured. Keep the write inside the planned change window and
  check the jobs afterwards, for example with
  `az backup job list --resource-group <rg> --vault-name <vault> --operation ConfigureBackup`.

## Behaviour that looks like a bug but is the contract

- With the defaults (`MaxChanges=1`, `MaxProtectedItemsPerPolicy=0`) the runbook will change at most one
  policy per run and **skips any policy that protects items** (`SkippedProtectedItemsExceedLimit`). Raise
  `MaxProtectedItemsPerPolicy` to the real count of the policy you intend to change — never to a blanket
  large number.
- `Apply=true` without both `VaultName` and `PolicyName` is refused unless `AllowUnfilteredApply=true`.
  Unfiltered apply is a fleet write; the review rejected it as a default.
- `SkippedNoConcurrencyToken`: a candidate that protects items but came back without an ETag is skipped
  unless `AllowWriteWithoutETag=true`. The flag is an acknowledgement that there is no concurrency token —
  use it only inside an exclusive change window.
- `WriteOutcomeUnknown` (a lost response, or a 202 whose operation could not be followed to completion)
  fails the job and is **never resubmitted**. Re-run the audit; the next apply is idempotent.
- `ExpectedMatches` counts Azure VM policies that matched the filters, not candidates. A misspelled
  `PolicyName` aborts with `NoPolicyMatched` and zero writes.
- A `SUMMARY` exists only after execution reaches the result section. Parameter binding,
  script-level parameter validation (whitespace names, unfiltered apply), managed-identity token
  acquisition, and the top-level vault-list call can all fail earlier. The live no-reader canary
  produced the expected vault-list 403 with a Failed job and Error stream but no `SUMMARY`.
  In the 2026-09-06 test the stream list was empty; the same 403 was recorded in the job metadata's
  `properties.exception`. Inspect both metadata and streams before identifying the cause.
- `writesSubmitted` counts a PUT attempt, not a verified mutation. An exact apply with only the
  reader role reaches the policy, attempts the PUT, and fails with 403; expect
  `writesSubmitted=1`, `writesFailed=1`, `errors=1`, and `policiesWritten=0`. The policy is unchanged.

## Azure Automation platform

- PowerShell 7.4 runtime environment; no Az modules are needed (the runbook talks to ARM with
  `Invoke-WebRequest` and the Automation identity endpoint). Link the runbook to the runtime environment
  explicitly — a Portal-created runbook may land on the legacy runtime. Microsoft support for 7.4 ended on
  2026-11-10; a 7.6 default is not released yet.
- `scripts/publish-runbook.sh` discovers the Automation Account's location. If you override
  `LOCATION`, it must be the account's actual region; quota-driven region changes should not leave a
  stale East US 2 publishing default.
- Automation Account limits depend on the subscription offer
  ([Automation limits](https://learn.microsoft.com/en-us/azure/automation/automation-subscription-limits-faq#service-and-subscription-limits)):
  Enterprise and CSP subscriptions allow 10 per region, pay-as-you-go and similar offers allow 2 per region,
  each in any supported public region. Free Trial, Azure for Students and Azure in Open subscriptions can create only one Automation
  Account per region, and only in an allow-listed set of regions
  ([Automation limits](https://learn.microsoft.com/en-us/azure/automation/automation-subscription-limits-faq#service-and-subscription-limits)).
  `centralus`, the walkthrough's example, is not on that list; the
  [2026-09-27 live test](LIVE-TEST-2026-09-27.md) placed its Automation Account in `eastus`. Choose an
  allow-listed region that has no Automation Account in this subscription yet. For example, if the
  combined showcase's account is still in `eastus`, use a different allow-listed region.
- Azure CLI 2.90.0 expanded `--content @file` by stripping the source's final newline during the
  [2026-09-06 live walkthrough](LIVE-TEST-2026-09-06.md). The published runbook was valid but its
  SHA-256 differed, so the publisher correctly failed. `az rest --body @file` shares the CLI's
  file-expansion path. The corrected helper sends `curl --data-binary` to the documented
  [draft-content PUT API](https://learn.microsoft.com/en-us/rest/api/automation/runbook-draft/replace-content?view=rest-automation-2024-10-23),
  follows a 202 response, verifies draft bytes, then verifies the final published bytes and runtime.
- Job streams are capped at 1 MiB per job; a subscription with many vaults is better audited per resource
  group, or ship job streams to Log Analytics.
- Azure Automation stops cloud jobs after three hours; `JobTimeBudgetSeconds` (default 8400) stops new
  writes well before that and fails closed with `SkippedJobBudgetExhausted` rows.
- Text `true`/`false` job parameters bind to `[bool]` correctly (proved live).

## RBAC

- The remediator role's `backupPolicies/write` is full policy-update authority: whoever can publish or
  start runbooks in that Automation account can change schedules and retention with the managed
  identity. Assign the remediator role only at the ring vault/resource group, only for the window.
- The RBAC action for following an asynchronous policy update is
  `Microsoft.RecoveryServices/Vaults/backupPolicies/operations/read` — confirmed against the live
  provider manifest (`az provider operation show --namespace Microsoft.RecoveryServices`). A Microsoft
  Learn page names a different action; the manifest is authoritative.
- Expect propagation lag and stale tokens after a grant: `AuthorizationFailed … refresh your credentials`
  can persist until the CLI token rolls over even when the assignment is correct.
- Role-definition deletion reads can disagree temporarily. During the second
  [2026-09-06 walkthrough](LIVE-TEST-2026-09-06.md), a successful DELETE was followed by
  alternating present/absent CLI lists, raw ARM lists, and exact-definition GETs. The helper
  correctly refused its final absence assertion, and the EXIT retry also failed before reads
  converged. Keep the assignment absent; inspect the exact deletion in Activity Log; wait for
  consistent reads and rerun final inspection without regranting or repeating apply. A single
  HTTP 404 is insufficient evidence of stable read convergence. Microsoft describes
  [custom-role deletion propagation](https://learn.microsoft.com/en-us/azure/role-based-access-control/custom-roles-portal#delete-a-custom-role)
  as taking a few minutes, without a guaranteed deadline.
- For `ScopeType=ResourceGroup`, use `scripts/discovery-role.sh`; its custom reader definition and
  assignment are both RG-scoped. The subscription reader template is intentionally broader and
  requires custom-role authority at its subscription assignable scope.

## Fixture lifecycle

- Use `infra/test-environment.bicep` to create a new empty fixture, not to mutate a retained one.
  Azure adds service-default properties after deployment, so a later full-template update can carry
  unrelated drift. The replication guide seeds only the exact zero-item policy with a sanitized PUT.
- `retainForInspection=true` changes lifecycle tags; it does not create a lock or make deletion
  impossible. The default replication handoff removes the writer and deliberately leaves the
  reader-only resources alive.
- New Recovery Services vaults were observed with soft delete `AlwaysOn`, which cannot be disabled
  (Microsoft's [secure-by-default soft delete](https://learn.microsoft.com/en-us/azure/backup/secure-by-default)).
  This repository's fixture protects no items. If you extend a test to protect a real VM, stopping
  protection with delete-data leaves a soft-deleted item in the vault for the soft-delete retention
  period (14 days by default). Put that VM and its vault in a separate resource group so that the
  walkthrough's Step 11 teardown or the combined guide's coordinated cleanup is not blocked; the
  [2026-09-27 live test](LIVE-TEST-2026-09-27.md) used the showcase group and kept its VM vault for
  the hold. Microsoft's pages differ on vault deletion: the
  [vault-deletion article](https://learn.microsoft.com/en-us/azure/backup/backup-azure-delete-vault#before-you-start)
  says a vault holding soft-deleted items can't be deleted until they are permanently removed, while
  the secure-by-default article says a portal deletion moves the
  vault into a soft-deleted state. Neither path was tested. Either way, expect the vault, or a
  soft-deleted copy of it, to persist for the retention period. The same record lists two Azure CLI
  traps met while protecting that VM ([CLI observations](LIVE-TEST-2026-09-27.md#cli-observations)).

## Reusing or modifying the code

- Run the harness non-interactively (`pwsh -NonInteractive -NoProfile -File tests/BehaviorHarness.ps1`).
- `ConvertFrom-Json` rewrites date-like strings into `DateTime`; a tag value such as `2026-08-25` would be
  sent back reformatted. The runbook preserves JSON value types with
  `System.Text.Json.Nodes`, so date-like JSON strings remain strings while
  numbers, booleans, arrays, objects and null keep their JSON meaning.
- `System.Text.Json` nodes are enumerable: returning one from a PowerShell function unrolls it unless you
  use the comma operator (`return , $node`).
- `HttpResponseException` inherits from `HttpRequestException`; only treat an exception as transient when
  it carries no response.
- The `az automation` CLI group is marked experimental and cannot link a runtime environment; use the REST
  `PATCH …/runbooks/{name}?api-version=2024-10-23`.
