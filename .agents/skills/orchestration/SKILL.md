---
name: orchestration
description: Coordinate independent planners in parallel, exchange complete drafts for peer review and deliver one implementation plan. Use when the user or workspace requests multi-agent planning.
---

# Parallel planning

## Establish the assignment

Follow the user's request and applicable workspace instructions. Resolve the planner guide through the configured `rules_skill`. If assigned a draft or review, follow the [planner rules](../rules/planning/planner.md) and return the result to the coordinator. For single planning, use the same guide directly and skip peer review.

The coordinator determines the participating planners, `max_review_rounds` and delivery requirements from the request and workspace settings. For a parallel request without a specified team, use the smallest team that permits independent peer review. Confirm that the environment permits concurrent assignments, equivalent read-only access to the same source, separate replies and a follow-up review. Respect any explicit participant or execution constraints.

## Resolve roles before dispatch

Read the effective role settings from the request and workspace, including any per-run overrides. Use the following conventions when supplied.

- `orchestrator` selects the coordinator. Check the active session before assigning work. A coordinator never dispatches a second coordinator to satisfy its own selection.
- `planners` lists peers by unique `id`. Map each ID to a separate assignment and retain it through draft and review, even if a follow-up uses a new session. Peers may share a model. Use the requested team size and reject missing or duplicate assignments.
- Resolve `provider`, `model` and `variant` for each role using the environment's available controls. A missing selection or `default` leaves that choice to the environment. When a provider and model are specified together, match the pair. A model name in a prompt cannot select the executing model.
- Check the actual selections when visible. Handle unavailable required selections or conflicting profiles as missing capabilities. Mark unobservable settings unverified and require confirmation if the task depends on verified identity. Keep the workflow usable without any particular profile format or directory.

## Collect independent drafts

1. Prepare a common brief with a run identifier, original task, constraints, acceptance checks, relevant project guidance, source version, material local changes and open questions. Exclude credentials, private notes and proposed solutions.
2. Give every planner the same brief and [planner rules](../rules/planning/planner.md), its resolved planner ID and a way to return its work privately. Include the instructions directly if the planner cannot open the file.
3. Start all assignments before waiting for results. Keep drafts independent until every assigned planner has returned a complete proposal for this run. Match each response to its assignment.

## Review and decide

Send every reviewer all complete drafts or verified readable references and the same concrete question. Collect a substantive reply from each reviewer. A delivery receipt or a summary of another draft cannot establish a completed review.

Check disputed claims against the source. Compare proposals on correctness, scope, complexity, maintainability and verification. Choose the best-supported approach for each decision and record why. Share replies for another round only when a specific unresolved issue needs new evidence. Stop when resolved, when no new evidence is available or when the configured review limit is reached. Ask the user about unresolved choices that materially change scope.

## Handle missing capabilities or results

Report the specific gap and retain completed work. Retry only the affected assignment when safe, with a distinct attempt identifier. If collaboration remains unavailable, offer the partial result. With `planning_fallback: single`, the owner may finish planning alone unless the user requires a specific team or mode. Otherwise ask before changing the team or mode unless the user already authorized the fallback. Never fabricate replies or claim parallel execution without evidence of overlap.

## Deliver one plan

Only the coordinator consolidates and delivers the final plan. Follow the workspace's scope and output rules once. If no destination is specified, return the plan in the conversation. Include the goal, evidence, affected areas, boundaries, ordered changes, risks and verification checks.

Add a short collaboration record with the run and participant identifiers, requested and observed model selections for each role, one source-backed finding per planner, the review question, actual replies, round count and decisions. Use available timing evidence to distinguish overlapping, sequential and unverified execution. Mark unknown details explicitly. Exclude private reasoning and credentials.

Return the reviewed plan to the workflow owner. When the workspace defines a permission step, the owner immediately summarizes the proposal (Tell) and applies the configured `require_approval` setting (Ask). The coordinator handles this transition when it owns the workflow. Keep read-only peers out of implementation. Peer review alone grants no permission to implement or publish.
