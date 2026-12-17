---
name: project-knowledge
description: "Use when changing the task API, tracing a request through routes→controllers→service, editing validation or error handling, working on the public/ web UI, or choosing a check before shipping a change."
---

# TaskFlow API project knowledge

TaskFlow (`taskflow-api`) is a Node.js/TypeScript/Express 4 task-management REST API with in-memory storage, serving a framework-free web UI from `public/` on the same port (monolith, no database, no auth). It doubles as a playground for CI/CD and security-scanning experiments. Start with the matching task and open only the references it needs.

## Task mapping

| Task | Start here | Check |
| --- | --- | --- |
| Find where a behavior lives | [Structure map](project-overview/structure-map.md) | Locate the owning file and its tests in `tests/`. |
| Trace a request end-to-end (create/update/delete, failure paths) | [Project flow](project-overview/project-flow.md) | Follow the layer order: app middleware → route → controller → validate → service; reproduce with the curl examples. |
| Change or consume the HTTP contract | [API reference](project-overview/api.md) | Verify status codes and the `{ error: { status, message } }` shape against `tests/tasks.api.test.ts`. |
| Change validation, error handling, or storage rules | [Backend behavior](project-backend/backend-behavior.md) | Add/adjust a focused test, then `npm test`, `npm run lint`, `npm run typecheck`. |
| Change a UI interaction or data flow | [UI components](project-ui-ux/project-components.md) | Walk the mutation in a browser at `http://localhost:3000` (`npm run dev`). |
| Change how the UI looks, spacing, or responsive behavior | [Layout](project-ui-ux/layout.md) | Manual visual pass + the narrow-viewport breakpoint (≤ 560px). |
| Set up, run, or debug the project | [Project flow — commands](project-overview/project-flow.md#setup-and-check-commands) | Commands verified in-session: `npm test` (30 passing), `npm run lint`, `npm run typecheck`. |

Cross-cutting rules worth remembering: one error envelope for every failure; whitelisted request fields only; storage is a single in-memory `Map` that resets on restart; UI renders with `textContent` only (CSP forbids inline scripts).

## Update Documentation

After verifying a change, update each affected reference: the structure map for moved/renamed files, the project flow for processing or configuration changes, the API reference for request/response or status-code changes, the backend guide for validation/error/storage behavior, and the UI references for component or styling changes. Repair links when paths change. Keep the README aligned if the change invalidates its commands or examples.

Known documentation gap: the README's GitLab CI/CD sections (`.gitlab-ci.yml`, `.gitlab/`) describe an intended pipeline that is **not present in this working copy** — see [structure map](project-overview/structure-map.md#not-present-in-this-working-copy). Reconcile those sections if pipeline files are added or the CI story changes.
