# TaskFlow API project flow

How the project runs, how a request travels through it, and what happens when things fail. Structure is documented in [structure-map.md](structure-map.md); request/response contracts in [api.md](api.md).

## Setup and check commands

All commands run from the repository root. Requires Node.js >= 20 (package.json `engines`) and npm 10+.

| Command | What it does | Verified in this session |
| --- | --- | --- |
| `npm install` | Installs dependencies from `package-lock.json` | implied by `npm ci` parity; lock file is committed |
| `npm run dev` | `tsx watch src/server.ts` — dev server with auto-restart | command defined in package.json |
| `npm run build` | `tsc -p tsconfig.build.json` — compiles `src/` → `dist/` | command defined in package.json |
| `npm start` | `node dist/server.js` — runs the compiled app (build first) | command defined in package.json |
| `npm test` | `vitest run` — whole suite once | **Run: 2 files, 30 tests passed** |
| `npm run test:watch` | `vitest` — watch mode | command defined in package.json |
| `npm run lint` | `eslint .` (flat config) | **Run: clean exit** |
| `npm run typecheck` | `tsc -p tsconfig.json` (noEmit, includes tests) | **Run: clean exit** |
| `npm run audit` | `npm audit --audit-level=high` — fails on high/critical findings | command defined in package.json; not run in this session |

Expected server output on start: `TaskFlow API listening on http://localhost:3000` (printed by [src/server.ts](../../../src/server.ts)).

## Configuration

| Key | Where read | Behavior |
| --- | --- | --- |
| `PORT` | [src/server.ts](../../../src/server.ts) `resolvePort()` | `parseInt` of the env var; unset or non-numeric → 3000 |
| `NODE_ENV` | [src/middleware/errorHandler.ts](../../../src/middleware/errorHandler.ts) `resolveMessage()` | When set to `production`, 5xx responses return the generic `Internal server error` instead of the real error message |

A `.env` file exists locally with a `PORT` key, but **nothing loads it**: there is no `dotenv` dependency and no `--env-file` flag in any npm script. Values in `.env` apply only if the shell exports them. There are no secrets, keys, or connection strings in this project.

## Main use case: the task board (end-to-end)

The UI and API share one Express process (monolith). The happy path for creating a task:

1. **Browser** — [public/app.js](../../../public/app.js) `handleCreate` intercepts the `#new-task-form` submit, trims the title, and (on empty title) shows a local error without calling the API.
2. **HTTP** — `POST /api/tasks` with `{ title, description }` JSON (see [api.md](api.md#post-apitasks)).
3. **App entry** — [src/app.ts](../../../src/app.ts) middleware chain: `helmet()` security headers → `express.json({ limit: '16kb' })` body parsing → static → `/api` router.
4. **Route** — [src/routes/index.ts](../../../src/routes/index.ts) mounts `apiRouter`; `/tasks` delegates to [src/routes/task.routes.ts](../../../src/routes/task.routes.ts), which maps `POST /` to `createTask`.
5. **Controller** — [src/controllers/task.controller.ts](../../../src/controllers/task.controller.ts) `createTask` calls `parseCreateTaskBody(req.body)` ([src/middleware/validate.ts](../../../src/middleware/validate.ts)) for whitelisting/trimming/length checks, then `taskService.create(...)`, then responds `201` with the task.
6. **Service** — [src/services/task.service.ts](../../../src/services/task.service.ts) generates `id` via `randomUUID()`, stamps `createdAt`, stores the task in its `Map`, returns it.
7. **Back in the browser** — the form resets, focus returns to the title input, and `loadTasks()` re-fetches `GET /api/tasks`; `render()` rebuilds the board (state → DOM in [project-components.md](../project-ui-ux/project-components.md)).

Reads (`GET /api/tasks`, `GET /api/tasks/:id`) skip validation and go straight to the service. Updates (`PUT`) run through `parseUpdateTaskBody` and `taskService.update` (partial merge, `undefined` → controller throws `ApiError(404)`). Deletes (`DELETE`) map a `false` return from `taskService.delete` to `404`, success is `204` with no body.

## Failure paths

| Failure | Path | Observable result |
| --- | --- | --- |
| Invalid field (wrong type, too long, empty title, empty update) | `parse*TaskBody` throws `ApiError(400, message)` → [errorHandler](../../../src/middleware/errorHandler.ts) | `400` + `{ error: { status: 400, message } }`; UI shows the message in the form error or edit-card error |
| Malformed JSON | `express.json` throws a body-parser error (`status` 400) → `errorHandler` | `400` JSON error, no stack trace (covered by tests) |
| Body over 16 KB | `express.json` limit error (status 413) passes through `resolveStatusCode` (accepts any 4xx `error.status`) | Rejected before controllers; **code-read only — not covered by a test** |
| Unknown task id | Controller throws `ApiError(404, 'Task with id "…" was not found')` | `404` JSON error |
| Unknown route | [notFoundHandler](../../../src/middleware/errorHandler.ts) (after static + router) | `404` `Route not found: METHOD /path` |
| Unexpected exception | `errorHandler` → status 500 | Dev: real message + `console.error('[TaskFlow API] Unhandled error:', …)`. `NODE_ENV=production`: generic message; server error responses always stay JSON |
| Server unreachable (UI) | `fetch` throws → `api()` in app.js tags the error `unavailable` | Top banner with Retry appears; status lamp stays `CHECKING…`; dismissed via Dismiss or recovered by Retry |

## Shared state and persistence

- **State owner**: the `taskService` singleton in [src/services/task.service.ts](../../../src/services/task.service.ts) — a `Map<string, Task>` keyed by UUID. Insertion order = listing order; updates overwrite the same key, so order is stable.
- **Persistence: none.** Storage is in-memory only; every task is lost when the process restarts. There is no database, no file writes, no queue.
- **Retry/restart semantics**: a restart yields an empty board (`GET /api/tasks` → `[]`) and a reset `uptime` in `/api/health`. Idempotency is not guaranteed across restarts because ids are new UUIDs per create.
- **Test isolation**: API and unit tests call `taskService.reset()` in `beforeEach`, so each test starts with an empty store. All tests share one module instance per test file process.

## Shutdown

[src/server.ts](../../../src/server.ts) traps SIGINT/SIGTERM, logs `Received <signal>, shutting down gracefully...`, closes the HTTP server (draining in-flight requests), and exits 0.

## Where pipeline definitions would live

The README describes a GitLab CI/CD pipeline (install → lint/typecheck/test → audit → build, on `node:24-alpine`). This working copy has **no `.gitlab-ci.yml`** — that documentation describes the intended CI environment, not files present here. The same checks are runnable locally via the commands in the table above.
