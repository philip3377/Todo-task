---
name: rules
description: Guide software planning, plan review, implementation, debugging, refactoring and verification. Select the relevant role for a direct request or a delegated assignment, including a correction or retest.
---

# Role rules

Choose the assignment from the request. Open only the matching guide, resolving its path relative to this file. If one person or agent performs several stages, switch guides as the work changes.

| Assignment | Guide | Expected result |
| --- | --- | --- |
| Draft or review a plan | [Planner](planning/planner.md) | Ordered changes tied to requirements, evidence and acceptance checks. |
| Implement, debug or refactor | [Coder](coding/coder.md) | A focused change or diagnosis, with the evidence supporting it. |
| Reproduce a failure or verify behavior | [Tester](testing/tester.md) | Repeatable checks, observed results and gaps in coverage. |

## Working context

- Start with the requested outcome, limits and available evidence. Use local conventions, tools and approval steps when defined. Discover them from the supplied material and relevant instructions. Avoid assuming a language, directory layout, version control system or test runner.
- Each guide works independently. If no workflow or team is supplied, handle the requested role directly and return the result to the user. A plan-only or review-only request stays read-only unless an output file is requested or authorized.
- For delegated work, stay within the assignment and return findings to its owner. Keep any supplied identifiers. Do not start another workflow or assign more agents on your own.
- At handoff, include enough context to continue without chat history. Identify the target and its current state, decisions, checks performed and unresolved questions. Omit sensitive data. A change of role grants no additional permissions.
