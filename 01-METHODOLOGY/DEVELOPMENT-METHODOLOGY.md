# Development methodology

Agreed 22 December 2026 • Software development only

## 1. Requirements and design discussion

Discuss one subject at a time. Agree intended behaviour, examples, exclusions, permissions, privacy, risks and measurable acceptance criteria. Record unresolved questions separately. A partial decision approves only the stated part.

**Documentation handover.** Capture the agreed requirements in a complete versioned specification. Verify the repository and branch, preserve unrelated edits and check the committed document against the agreement. Report the path and commit. Updating agreed documentation during Step 1 does not advance the project to Step 2.

## 2. Investigation and planning

Confirm the owner-approved Step 1 scope on GitHub. Assess feasibility against the actual starting point and existing work. Identify affected processes, interfaces, dependencies and risks. Compare alternatives, costs and failure paths. Specify the changes, ownership, tests, regression checks and recovery plan. Resolve material questions before implementation.

## 3. Controlled implementation and testing

Review the Step 2 plan before making changes. Return gaps to Step 2. Work only within approved boundaries. Protect unrelated functionality and concurrent edits. Run the agreed checks, clean up test data and record expected versus actual outcomes. Hand over the exact changed files, commit, limitations and supporting evidence.

## 4. Independent review

A reviewer independent of the implementation checks the actual changes against the baseline, requirements and plan. Verify evidence, failure paths and regressions. Distinguish new issues from pre-existing or uncertain ones. Return a verdict of satisfactory, corrections required or blocked. Keep review read-only. For corrections, revisit the affected planning and implementation steps and review the new revision.

## 5. Independent validation and owner approval

Automated progression stops after a satisfactory Step 4. An independent validator must verify the reviewed revision in the intended environment where applicable. Record actual results and outstanding limitations. Sterling’s delivery practice separates development evidence, preflight, owner-controlled publication and post-publication checks. A successful review does not itself authorise a release. For documentation, verify the saved revision, links and completeness. Record the owner’s final approval against the validated revision before closure or deployment. If the owner is unavailable, wait. Record publication and post-publication verification separately.

## Approval and sources

The owner approves Step 1 and the scope eligible for automation. Within that authority, Steps 2–4 may proceed without repeated permission. Respect any narrower instruction. Scope changes return to the owner. Never infer approval from silence.

Follow [AI collaboration and handover](AI-COLLABORATION-AND-HANDOVER.md) for task claims, independent review, corrections, pauses and spending limits.

Adapted from AURA’s AGENTS.md and docs/AURA-DELIVERY-AND-VALIDATION.md (Development Standard v3.0), with Sterling scope and sign-off examples. Project-specific deployment commands are excluded. See [COO](../00-COO/COO.md) for coordination.
