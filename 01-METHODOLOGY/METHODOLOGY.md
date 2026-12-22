# The Automation Office — Working methodology

Step 1 working draft • 22 December 2026

AURA Development Standard v3.0 includes five steps. The four-step shorthand used in discussion ends at independent review. Sterling also separates development sign-off from publication and subsequent verification. The founders have yet to decide how to number final validation here.

## 1. Requirements and design discussion

Discuss one subject at a time. Agree intended behaviour, examples, exclusions, permissions, privacy, risks and measurable acceptance criteria. Record unresolved questions separately. A partial decision approves only the stated part.

**Documentation handover.** Capture the agreed requirements in a complete versioned specification. Verify the repository and branch, preserve unrelated edits and check the committed document against the agreement. Report the path and commit. Updating agreed documentation during Step 1 does not advance the project to Step 2.

## 2. Investigation and planning

Inspect the actual starting point and existing work. Identify affected processes, interfaces, dependencies and risks. Compare alternatives, costs and failure paths. Specify the changes, ownership, tests, regression checks and recovery plan. Resolve material questions before implementation.

## 3. Controlled implementation and testing

Work only within approved boundaries. Protect unrelated functionality and concurrent edits. Run the agreed checks, clean up test data and record expected versus actual outcomes. Hand over the exact changed files, commit, limitations and supporting evidence.

## 4. Independent review

A reviewer independent of the implementation checks the actual changes against the baseline, requirements and plan. Verify evidence, failure paths and regressions. Distinguish new issues from pre-existing or uncertain ones. Return a verdict of satisfactory, corrections required or blocked. Keep review read-only. For corrections, revisit the affected planning and implementation steps and review the new revision.

## Validation and closure — AURA Step 5

Verify the reviewed revision in the intended environment where applicable. Record actual results and outstanding limitations. Sterling’s delivery practice separates development evidence, preflight, owner-controlled publication and post-publication checks. A successful review does not itself authorise a release. For documentation, verify the saved revision, links and completeness. Record the owner’s closure decision separately.

## Approval and sources

The owner controls stage transitions. An explicit instruction to proceed with a named stage is sufficient for that scope. Avoid repeated requests for the same permission.

Adapted from AURA’s AGENTS.md and docs/AURA-DELIVERY-AND-VALIDATION.md (Development Standard v3.0), with Sterling scope and sign-off examples. Project-specific deployment commands are excluded. See [Command Centre](../00-COMMAND-CENTRE/COMMAND-CENTRE.md) for coordination.
