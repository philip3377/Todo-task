# Verify the affected path

Resolve `tester` from the workspace settings. Apply the [tester rules](../../rules/testing/tester.md) for initial verification and retesting. Confirm that the tester has the authorized plan, acceptance checks and current diff. Identify the changed behavior and affected dependencies.

Read `verification.required_checks` and `verification.commands` in the [workspace configuration](../../../config.md#coding-verification-and-memory). Include the required checks in addition to those relevant to this change. Use the configured command for each matching step after confirming its scope and prerequisites. Discover other commands and fixtures from project guidance, manifests, tooling and CI. Report an unavailable required check as a gap, even if a fallback passes.

Work through the steps in order, recording the outcome of each before moving on. Respect required prerequisites. If one command covers several steps, reuse its evidence only for the checks that actually ran on this revision.

## 1. Format Check

Run the configured formatter in check-only mode on the affected files. Record any files that would change. Leave formatting fixes to the implementer.

## 2. Lint Check

Run the project's linter for the affected code without automatic fixes. Report errors and warnings with file locations. Apply the project's configured failure threshold.

## 3. Type Check

Run the configured type checker for the changed modules and their dependents. If type checking is part of the build, use that entry point and record the type-check result separately. A successful transpilation alone does not verify types.

## 4. Unit Testing

Run focused tests for the changed functions or components. Cover expected inputs, boundary cases and relevant error conditions. Confirm that the intended tests were discovered and executed.

## 5. Functional Testing

For a bug fix, repeat the original reproduction and compare the result with the expected behavior. For a feature, exercise each acceptance check. Record the inputs, expected outcome and observed result for manual checks.

## 6. Integration Testing

Exercise the affected boundaries between components, services or data stores using the project's test fixtures. Verify exchanged data, state changes and error handling. Identify any boundary replaced by a mock.

## 7. End-to-End Testing

Run the affected user journey from its entry point to its final observable result in a test environment. Include relevant failure and recovery paths. Record which parts of the journey were actually exercised.

## 8. Build Check

Run the project's normal build for the affected target and verify the expected output. Reuse a completed build from Step 3 if the inputs are unchanged. If an earlier stage stopped the build, report which stages did not run.

## 9. Regression Testing

Check adjacent behavior that must remain unchanged, especially existing callers of shared code. Run the relevant regression suite or repeat representative existing workflows. Compare results with the known baseline where available.

## 10. Update Documentation

After verification, the workflow owner or authorized writer opens the repository-relative `project_knowledge_skill` path and follows its documentation guidance. If unset, null or unavailable, use the repository's existing instructions and references.

- Update directory maps, paths and links for added, moved, renamed or removed project files.
- Update affected guides for verified changes to behavior, interfaces, workflows or operational instructions.
- Check updated links against the final tree. Leave unrelated documentation untouched.

## Results and retesting

For each step, record the command or manual procedure, scope, status and evidence. Use the following statuses consistently.

| Status | When to use it |
| --- | --- |
| Pass | The check ran and the observed result met its criteria. |
| Fail | The check ran and exposed a discrepancy. |
| Not Configured | The project provides no applicable tool, suite or procedure for this check. |
| Not Applicable | The check has no bearing on the change. Give the reason. |
| Blocked | A prerequisite or environment issue prevented completion. Identify the blocker. |
| Not Run | An applicable check was skipped. Explain why. |

Never mark an unexecuted check as passed. When a fallback is possible, record its result and remaining coverage gaps separately. Continue independent checks when safe.

For an in-scope failure, send the reproduction steps, expected result and observed failure to the [implementer](../implementation/touch.md). After correction, rerun the failed check and any earlier or downstream checks affected by the new diff. Keep unrelated failures separate. If the fix changes scope materially, revisit [scope confirmation](../planning/scope-ensurement.md) and authorization.

## Before handoff

Check the final diff against the approved scope and finish the affected documentation. If any applicable test has no current passing result, leave lessons unchanged and report the gap.

Only when `memory_mode` is `read_write` and all applicable tests and retests pass, follow `project_memory_skill` to save a qualifying lesson as the last step before handoff. Skip routine changes. Include test results and unresolved gaps in the local handoff or pass them to [Deploy](../deploy/pull-request.md) when publication is authorized.
