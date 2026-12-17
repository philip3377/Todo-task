# Build project knowledge for a repository

Use this guide when asked to create or refresh a project's knowledge files. Write for an agent arriving without chat history. It should be able to find the code that owns a behavior, trace its callers and choose a check that demonstrates the result.

## Find the destination

1. Read the target repository's instructions and configuration. If `.agents/config.md` defines `project_knowledge_skill`, resolve that file path from the repository root. Its parent is the knowledge directory, even when you start in a subdirectory.
2. For a new project without a configured path, use `.agents/project-knowledge/SKILL.md` unless the user specifies another location. If the setting is explicitly `null`, keep automatic lookup disabled. For an explicit generation request, write to the requested or default location and report the path the owner can set to enable lookup.
3. Inspect any existing guide and references before writing. Keep accurate material, local naming and unrelated edits. Replace inherited examples with evidence from this repository. Keep this reusable guide outside the generated directory.

Limit changes to the requested knowledge files. Leave application code, agent settings and lesson history untouched unless separately requested. For a read-only assignment, return the proposed contents and paths in chat.

## Discover the project

- Identify what the project does, who uses it and which packages it owns. Check the README, manifests, build files, workspace configuration, entry points, tests and CI. Use the project's own terms.
- Trace a representative action from its entry point through the responsible code to an observable result. Follow a failure path too. Identify state owners, external dependencies and what survives a retry or restart.
- Verify documented commands against scripts or tooling. Include the working directory, prerequisites and expected outcome. Distinguish commands found in source from checks actually run.
- Prefer current source and observed behavior when older docs disagree. Label unresolved differences and distinguish local mocks from deployed services. Record configuration key names only. Exclude credentials, private data and raw logs.

## Decide where each fact belongs

All paths below are relative to the knowledge directory. Create only references that answer real questions about this project. Keep each fact in one place and link to it from other relevant topics.

| Destination | Question it answers | What to include |
| --- | --- | --- |
| `SKILL.md` | Where should I start for this task? | Project purpose, task-to-reference links, when to follow each link and which documents to update after a change. Keep detailed behavior in the references. |
| `project-overview/structure-map.md` | Where does the code live? | Important directories, packages, entry points, configuration, tests and generated boundaries. Explain each area's responsibility. Omit dependencies and build output from the tree. |
| `project-overview/project-flow.md` | How does the project run and how does work move through it? | Setup and check commands, main use cases, triggers, calls between modules, shared state, persistence, failure and recovery. Link to the owning files or symbols. |
| `project-overview/api.md` | What can callers send and expect back? | Public operations, callers, inputs, outputs, types, authentication requirements, errors and versioning. Identify which interfaces are implemented locally, mocked or external. Link to authoritative schemas. |
| `project-backend/backend-behavior.md` | How does the service perform the work? | Server or worker entry points, handlers, validation, authorization, business rules, storage, transactions, retries and side effects. Include a safe way to check success and rejected operations. |
| `project-ui-ux/project-components.md` | Which screen or component owns an interaction? | Screens, routes, reusable components, state ownership, events, data dependencies, navigation and loading, empty, error and success states. |
| `project-ui-ux/layout.md` | How should the interface look and respond? | Layout hierarchy, shared styles, design tokens, platform constraints, responsive behavior, keyboard access and visual checks. Use breakpoints and dimensions evidenced in the project. |

**Example — changing a form submission.** Put the request fields and error response in `api.md`, the rule that rejects invalid input and prevents a write in `backend-behavior.md`, and the retained values and focus behavior in `project-components.md`. Put error placement and spacing in `layout.md`. Link the end-to-end journey from `project-flow.md`. Include only behavior you can verify.

## Adapt the structure

- For an **API or background service**, omit UI files. For a queue consumer, use `project-overview/events.md` for message contracts and the backend guide for processing, retries and duplicate handling.
- For a **frontend or mobile client**, document the external contract as seen by the client. Omit backend internals when the service lives elsewhere.
- For a **CLI or library**, use `project-overview/commands.md` for commands, flags, output and exit codes, or `project-overview/api.md` for exports, types and usage. Trace one real invocation. Omit absent layers.
- In a **monorepo**, start with a workspace map. Route tasks by package or service and scope commands to the correct working directory. Link to shared contracts once.
- For a **small or unusual project**, keep short topics in the overview. Add a focused reference for a distinct concern such as a data pipeline or firmware only when the source supports it. Skip empty folders and placeholder pages.

## Write the entry file last

Use the following `SKILL.md` example as a pattern. Replace the example project, tasks and checks with actual ones. Preserve the headings `Task mapping` and `Update Documentation` when other instructions link to them. Add a direct relative link to each relevant reference, including any new topic.

```markdown
---
name: project-knowledge
description: "Use when tracing the report CLI, changing export flags, or locating output formatting code."
---

# Report CLI project knowledge

This CLI converts local records into reports. Start with the matching task and open only the references it needs.

## Task mapping

| Task | Start here | Check |
| --- | --- | --- |
| Locate a formatter | [Structure map](project-overview/structure-map.md) | Find the implementation and its tests. |
| Trace a failed export | [Project flow](project-overview/project-flow.md) | Follow the input through validation to the output file. |
| Change an option | [Command reference](project-overview/commands.md) | Check the parser, help text and exit status together. |

## Update Documentation

After verifying a change, update each affected reference. Update the structure map for moved files, the flow for processing changes and the command reference for flags or exit codes. Repair links when paths change.
```

## Verify before handing off

- Resolve every link from the file containing it. Check path casing, headings, source symbols and the configured entry path. Use portable relative links.
- Start at `SKILL.md` with one realistic maintenance question. Follow its links to the implementation and a relevant test or manual check. Fix any missing step.
- Check that each documented layer exists and that inherited names, commands, URLs and assumptions are gone. Keep unverified claims clearly marked.
- Report the entry path, files created or updated, checks performed and remaining gaps. On later updates, revisit only the references affected by the verified change.
