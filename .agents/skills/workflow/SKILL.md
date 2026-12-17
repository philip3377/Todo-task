---
name: workflow
description: Run a selected software bug fix or feature through understanding, scope planning, authorization, implementation, verification, and handoff.
---

# Development workflow

Start with the assigned issue or feature and the active workspace instructions. Open the references for the current step as needed. Keep small, already-authorized edits proportional to the change.

## Before starting or resuming work

- Read the [workspace configuration](../../config.md#repository-settings) first. When `memory_mode` allows lookup, open `project_memory_skill` by path and share relevant, verified lessons with assigned agents.
- Use the skill named by `rules_skill` for [role-specific standards](../rules/SKILL.md). Apply the appropriate guide when entering a stage, including when one agent handles the whole task.
- Open `project_knowledge_skill` relative to the repository root and use its task mapping. If the path is unset, null or unavailable, use the workspace source and documentation.
- Identify the available tools, permissions, repository conventions, test commands and delivery requirements. Carry evidence, assumptions, approvals and remaining gaps between steps.
- Resolve `plan_directory` relative to the repository root. Use the fallback in the [configuration](../../config.md#planning-and-authorization) when unset. If the user asks to implement an existing plan, [resume it](#resume-a-saved-plan) before starting a new planning round.

## Overall agentic flow

| Step | Actions in order | Output for the next step |
| --- | --- | --- |
| 1. Understanding | [How the project works](understanding/how.md) → [Why the affected code exists](understanding/why.md) | Explain current behavior and its purpose using source evidence. |
| 2. Planning | [Choose the planning mode](#planning-mode). Each planner follows the [planner rules](../rules/planning/planner.md) and covers [What](planning/what.md) → [Where](planning/where.md) → [How](planning/how.md). The owner [confirms scope](planning/scope-ensurement.md) once. | Save one final plan in `plan_directory` and immediately enter Step 3. |
| 3. Permission request | [Tell](permission-request/Tell.md) → [Ask](permission-request/Ask.md) in the same turn. | Summarize the scope and apply `require_approval` from the workspace configuration. Respect explicit limits on editing. |
| 4. Implementation | After authorization, the configured `implementer` [makes the scoped change](implementation/touch.md). | Pass the plan, diff and acceptance checks to the tester. |
| 5. Testing | The configured `tester` [verifies the change](testing/test.md). | Record results and update affected documentation. In `read_write` mode, [save a qualifying lesson](testing/test.md#before-handoff) only after all applicable tests pass. |
| 6. Deploy | [Deliver the change for review](deploy/pull-request.md) when `delivery_mode` permits it and publication is authorized. | The reviewer decides whether to merge. For local work, return the verified diff and results. |

## Planning mode

Honor the user's explicit choice for this task. Otherwise read `planning_mode` from the workspace settings.

- **Single** or unset — One planner drafts the plan and confirms scope.
- **Dual** — Before drafting, the coordinator loads the skill named by `orchestration_skill`. Send the same brief to two independent planners before waiting. Collect both drafts, request cross-review and consolidate the evidence. Report missing capabilities and follow `planning_fallback`. Resolve material scope questions before proceeding. Only the coordinator confirms scope and saves the final plan.
- **Assigned planners** — Return the requested draft or review to the coordinator without delegating, saving files or seeking approval.

## Resume a saved plan

When asked to implement a previous plan, including in a new session, use the path or task ID supplied by the user. Otherwise match the request to a unique plan under `<root>/<plan_directory>/`. Ask which plan to use if the match is missing or ambiguous. Never choose by modification time alone.

Read the full plan and relevant project guidance. Compare the requested result, edit boundaries and acceptance checks with current source and local changes. If the plan still applies, reuse it and go directly to [Tell](permission-request/Tell.md) → [Ask](permission-request/Ask.md). Skip a new planning round and duplicate plan writes. When resuming a pending approval for an unchanged proposal, continue from Ask with the user's reply.

If the scope has materially changed, revisit the affected planning decisions, update the same plan and repeat Tell and Ask for the revised scope. A saved file alone does not establish authorization.

## Verification and handoff

If a check fails, distinguish a defect in the change from an unrelated failure or a blocked environment. Revisit the Implementation Step for an in-scope defect. If correcting it changes the approved scope materially, return to the Planning Step and the Permission Request Step. Carry any remaining evidence gaps into the handoff.
