# Confirm the scope

In dual mode, assigned planners stop at their requested draft or review and send it to the coordinator. Only the coordinator completes this step after comparing the proposals. In single mode, the planner owns this step.

Use the findings from What, Where, and How to define the edit boundary.

- For a bug, identify the code and specific functions or ranges to correct, affected dependencies, and adjacent behavior to preserve.
- For a feature, identify the code to add, where it belongs, the existing files and dependencies to update, and the areas outside the requested change.
- Tie each proposed edit to the selected task, observed behavior, or verified dependency. Mark uncertainty explicitly and consult the newly affected area's instructions if the evidence brings another layer into scope.

## Save the final plan

Once the scope is clear, save exactly one final plan at **`<root>/<plan_directory>/<task-id>.md`**.

1. Set `<root>` to the active repository or worktree root, even when the agent starts in a subdirectory.
2. Replace `<plan_directory>` with the repository's configured `plan_directory` value. If unset, use the fallback in the [workspace configuration](../../../config.md#planning-and-authorization). Join the directory to `<root>` once.
3. Use the task identifier as the filename stem, or a short descriptive name if no identifier exists.
4. Create the directory if needed, save the plan, verify the file exists at the resolved path, and report its repository-relative path.

For example, with `plan_directory: plans/` and task ID `UI-42`, save `<root>/plans/UI-42.md` and report `plans/UI-42.md`.

Include the task identifier when available, current evidence, goal and acceptance checks, files and symbols to edit, dependencies and boundaries, implementation order, and verification plan.

If different interpretations would materially change the result and available evidence cannot resolve them, ask one focused question. If saving fails, report the resolved path and the error, then return the complete plan in chat without switching directories. Preserve existing unrelated files.

Once the plan is ready, the owner immediately proceeds to [Tell](../permission-request/Tell.md) and then [Ask](../permission-request/Ask.md). Include the saved path or disclose the save failure. Do not wait for a separate request between these steps.
