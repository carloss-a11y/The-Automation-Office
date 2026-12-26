# AI collaboration and handover

Agreed 22 December 2026 • Applies to the [development methodology](DEVELOPMENT-METHODOLOGY.md)

## Choosing work

The [Live Task Register](LIVE-TASK-REGISTER.md) on GitHub is the mandatory shared record for manual and automated development. When scheduling is enabled, each AI checks hourly at staggered times. For example, Codex checks on the hour and Claude at half past. Space additional checks evenly. If nothing is eligible, stop.

1. Check the owner’s pause status, approved scope, branch, latest commit, current task and handover. Resolve discrepancies before acting.
2. Take only the next approved step in sequence. If a predecessor is unfinished or another contributor holds the claim, wait. A scheduled slot grants no priority. Parallel work is limited to approved independent tasks with no conflicting files or dependencies.
3. No step belongs permanently to a provider. Before work, claim the step using the register's instructions. The first eligible contributor whose claim succeeds owns it. Everyone else must respect that claim.
4. Check the previous step before advancing. The same AI may plan and implement. Every implementer is excluded from reviewing that implementation, including after a takeover. If two AIs contributed code, use a third independent reviewer or wait.

## GitHub outage

Pause all automated development if GitHub is unavailable or the register cannot be read or updated. Preserve local progress. When access returns, verify the latest branch, register, approvals, pause state, handover and any intervening changes. Reconcile local work and confirm ownership before resuming. Restored access never lifts an owner's pause.

## Mandatory GitHub handover

Every AI records a handover before releasing work, including on interruption where possible. Use the same record for manual work. Keep it current enough for another contributor to recover.

| Field | What to record |
| --- | --- |
| Task and status | Approved scope, step, contributor, time of last progress and whether the claim is active or released |
| Work completed | Branch, starting and latest saved commits, files changed, decisions and any unsaved work |
| Evidence | Checks run, actual results, skipped tests, review verdict and revision reviewed |
| Outstanding work | Issues, limitations, blockers, approvals needed and the next specific action |
| Independence | All implementation contributors and who performed each review |

An explicit release allows immediate takeover. After **60 minutes without a progress update** on an active claim, another eligible contributor may claim it. First verify the latest GitHub state, saved changes and outstanding work. Check for renewed activity before taking ownership. Recheck ownership before writing. A returning contributor must stop if ownership changed. Never assume an interrupted step passed.

## Corrections and escalation

Record findings against the reviewed commit. Return the task to the step that needs correction, then repeat all affected checks and independent reviews. After three unsuccessful correction cycles on the task, stop and send the owner the evidence, unresolved issues and recommended next action. Scope changes require owner approval immediately.

Automated work ends after Step 4 passes. Hand over the exact revision for independent Step 5 validation and final owner approval.

## Technical disagreements

Record the disagreement, evidence, decision maker and resolution on GitHub using the register or a linked record. The department manager resolves disagreements within the department. Escalate unresolved cross-department disputes, competing priorities and matters outside the manager's authority to the COO. The COO consolidates the evidence and recommends a decision; unresolved conflicts, competing priorities and decisions outside delegated authority go to the owner. Hold the disputed work until resolved. A decision cannot waive independent review or authorise rollback on the owner's behalf.

## Owner controls and costs

- The owner can pause all automated development with one instruction. Stop active work immediately on receipt, preserve progress and prevent new claims or takeovers. Check the pause before each action. Only the owner can resume. Recheck GitHub before continuing.
- Use only existing subscription allowances and available tokens. AI contributors cannot purchase credits, enable paid overages, upgrade plans or increase spending. Any extra expenditure requires the owner’s explicit approval and action.
- Checkpoint before credits run out where possible. Release the task to another eligible AI with available credits, or wait if none is available. If a handover was interrupted, apply the inactivity rule.
- Use existing platform usage tracking. No separate per-task token log is required.
