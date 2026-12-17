# Agent configuration

Edit the YAML block below to configure this repository. Read it at startup and on resume. An explicit user choice overrides the corresponding setting for that run. Links elsewhere describe the bundled layout. Always use the configured selection.

## Repository settings

```yaml
# Reusable skills, selected by front matter name
workflow_skill: workflow
orchestration_skill: orchestration
rules_skill: rules

# Project files and directories, relative to the repository root
project_knowledge_skill: .agents/project-knowledge/SKILL.md
project_memory_skill: .agents/memory/SKILL.md
lesson_directory: .agents/memory/lessons/
plan_directory: plans/

# Planning and delivery
planning_mode: dual              # single | dual
max_review_rounds: 3             # Positive integer for dual planning
planning_fallback: ask           # ask | single
implementation_mode: single      # One writer is supported
require_approval: true           # true | false for implementation
delivery_mode: on_request        # on_request | local_only

# Coding, verification and learning
coding:
  tdd: preferred                 # preferred | required
  comments: none                 # none | minimal | project
verification:
  required_checks: []            # Extra checks to require, e.g. [lint, build]
  commands: {}                   # Discover commands, or set e.g. {lint: "npm run lint"}
memory_mode: read_write          # read_write | read_only | disabled

# Models and providers
orchestrator:
  provider: studioamk
  model: studioamk-plan
  variant: default

planners:
  - id: A
    provider: studioamk
    model: studioamk-plan
    variant: default
  - id: B
    provider: openai
    model: gpt-6.3-astra
    variant: high

implementer:
  provider: studioamk
  model: studioamk-code
  variant: default

tester:
  provider: openai
  model: gpt-6.3-astra
  variant: high
```

## Skills and paths

- Match `workflow_skill`, `orchestration_skill` and `rules_skill` to the `name` in each reusable skill's front matter. Resolve each guide relative to its selected skill. Use the [workflow](skills/workflow/SKILL.md) for fixes and features and the [role rules](skills/rules/SKILL.md) for each assignment, including direct edits and retests.
- Resolve file and directory settings once from the active repository or worktree root, even from a subdirectory. Open the [project guide](project-knowledge/SKILL.md) and [memory guide](memory/SKILL.md) by their configured paths. Internal links are relative to the file containing them.
- For questions, follow the project guide's task mapping and check the source. For a small authorized edit, inspect the affected files, make the scoped change and run a focused check. Revisit scope if dependencies expand the change.
- To reuse this setup, supply the new project's guide or set `project_knowledge_skill` to `null`. If the guide is absent, use local source and documentation for discovery and updates. Start with an empty lesson directory for each project.

## Planning and authorization

- For implementation planning, use `single` when `planning_mode` is unset. In single mode the active session plans directly. In dual mode the [coordinator](skills/orchestration/SKILL.md) sends the same brief to two independent, read-only planners with distinct IDs and limits cross-review to `max_review_rounds`. Only the owner confirms scope and saves a plan.
- Report missing capabilities before changing modes. `planning_fallback` selects whether to ask first or continue with a single planner when dual planning is unavailable. Ask if unset or invalid. Respect explicit team constraints.
- Save plans under `plan_directory` (use `plan/` if unset). [Resume a saved plan](skills/workflow/SKILL.md#resume-a-saved-plan) by checking it against the current source before reusing it.
- After a new, revised or resumed proposal, immediately [Tell](skills/workflow/permission-request/Tell.md) then [Ask](skills/workflow/permission-request/Ask.md). Only a YAML boolean `false` for `require_approval` permits automatic continuation. Missing or invalid values require approval. Reuse explicit approval for the same scope. Honor refusals and plan-only requests.
- In `single` implementation mode one authorized writer receives the plan and scope decision. The tester checks the actual diff and returns failures for correction and retesting. `local_only` keeps delivery local. `on_request` allows publication only with separate authorization. Configuration never grants tool permissions or permission to publish.

## Coding, verification and memory

- `coding.tdd` controls when a failing check must precede the implementation. `coding.comments` controls explanatory comments. See the [coder guide](skills/rules/coding/coder.md) for each option.
- The [tester](skills/workflow/testing/test.md) discovers applicable checks. Use `verification.required_checks` to require additional checks and `verification.commands` to specify their entry points. Both use the keys `format`, `lint`, `type`, `unit`, `functional`, `integration`, `e2e`, `build` and `regression`. Empty settings keep discovery enabled.
- `memory_mode` allows lookup and saving (`read_write`), lookup alone (`read_only`) or neither (`disabled`). Search `lesson_directory` on startup and resume when enabled. If the guide is unavailable, continue with discovery and report any unsaved finding. Update affected project documentation before saving a qualifying lesson. Every applicable test must pass on the final change.

## Model selection

- Set each role's `provider` and `model` to identifiers available in your environment, or set both to `default` for host selection. Use `variant: default` for no variant override. Keep credentials outside this file.
- Match each role at its stage using the host's model controls or profiles. Keep planner IDs stable across draft and review. A Markdown declaration cannot switch a running model. Check the coordinator and peers before dispatch and report unavailable selections before any substitution. A read-only session must hand off edits to an authorized writer.
