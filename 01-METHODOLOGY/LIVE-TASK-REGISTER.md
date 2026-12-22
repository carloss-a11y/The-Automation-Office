# Live Task Register

Use this register for [development](DEVELOPMENT-METHODOLOGY.md). Follow the [collaboration and handover rules](AI-COLLABORATION-AND-HANDOVER.md). This file records assignments. It does not run a scheduler or enforce locks on its own.

## Development queue

Keep tasks in owner-approved order. Use one row per task and reference its approved scope. An empty queue means no development work is assigned here.

| Task ID and name | Scope and dependencies | Current step | Status | AI name or contributor | Department | Last progress (UTC) | Handover or decision link |
| --- | --- | --- | --- | --- | --- | --- | --- |

## Claim and release

1. Read the latest register and note the branch commit. Check approvals, dependencies and pauses. If the next required step is already claimed, wait. Never skip ahead because a scheduled check is due.
2. Claim an eligible row by recording the name, department, step, **In progress** status and UTC timestamp. Submit the change only if the branch still matches the commit you read. Never force an update. If another change wins, reread the register and reassess. Confirm your saved claim before starting.
3. Update progress during work and recheck ownership before writing. After 60 minutes without progress, verify the unfinished work and any renewed activity before claiming the same step. A timeout never completes a step or overrides a pause.
4. Record a handover below or link it from the row. Explicitly release the claim and mark the next eligible step **Ready** only after its prerequisites pass. For interrupted work, release the current step for continuation. Use **Blocked**, **Paused** or **Awaiting owner** when work must wait. After Step 4 passes, stop automation and mark Step 5 **Awaiting independent validation**. Only mark **Closed** after final owner approval.

## Handover and decision history

Append a dated entry per handover or decision. Retain earlier entries when updating the queue.

- Task, step, contributor, department, UTC time and claim status
- Branch, starting and saved commits, changed files, completed work and unsaved progress
- Checks, evidence, skipped tests, implementers, independent reviewers and verdicts
- Blockers, unrelated findings, disagreements, decision maker, resolution and approval references
- Next required action and any outstanding owner decision

Keep private information and credentials out of the register.
