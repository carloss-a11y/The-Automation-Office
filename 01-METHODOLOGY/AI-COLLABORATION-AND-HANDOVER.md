# AI collaboration and handover

Agreed 22 December 2026 • Applies to the [development methodology](DEVELOPMENT-METHODOLOGY.md)

## Choosing work

GitHub is the shared record. When scheduling is enabled, each AI checks hourly at staggered times. For example, Codex checks on the hour and Claude at half past. Space additional checks evenly. If nothing is eligible, stop.

1. Check the owner’s pause status, approved scope, branch, latest commit, current task and handover. Resolve discrepancies before acting.
2. The first eligible contributor with available capacity and credits claims the task on GitHub. Record who, which step, starting revision, affected files and time. Confirm the claim succeeded before working. If claims conflict, wait until ownership is clear.
3. No step belongs permanently to a provider. Record manual work under the same rules. Run tasks in parallel only when files and dependencies do not conflict.
4. Check the previous step before advancing. The same AI may plan and implement. Every implementer is excluded from reviewing that implementation, including after a takeover. If two AIs contributed code, use a third independent reviewer or wait.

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

## Owner controls and costs

- The owner can pause all automated development with one instruction. Stop active work immediately on receipt, preserve progress and prevent new claims or takeovers. Check the pause before each action. Only the owner can resume. Recheck GitHub before continuing.
- Use only existing subscription allowances and available tokens. AI contributors cannot purchase credits, enable paid overages, upgrade plans or increase spending. Any extra expenditure requires the owner’s explicit approval and action.
- Checkpoint before credits run out where possible. Release the task to another eligible AI with available credits, or wait if none is available. If a handover was interrupted, apply the inactivity rule.
- Use existing platform usage tracking. No separate per-task token log is required.
