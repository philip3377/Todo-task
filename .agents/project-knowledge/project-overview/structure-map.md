# TaskFlow API structure map

TaskFlow (`taskflow-api` v1.0.0) is a task management REST API built with Node.js, TypeScript, and Express 4. It is a deliberate playground for CI/CD, dependency-update, and security-scanning experiments. One Express process serves both the JSON API under `/api` and a framework-free web UI from `public/` — a monolith with no database and no external services. All paths below are relative to the repository root.

## Directory tree

```text
├── src/                     # The whole backend (compiled to dist/ for production)
│   ├── app.ts               # createApp(): middleware chain, static UI, routers, error handlers
│   ├── server.ts            # Entry point: PORT resolution, listen, SIGINT/SIGTERM shutdown
│   ├── routes/
│   │   ├── index.ts         # apiRouter: GET /api/health + mount /tasks router
│   │   └── task.routes.ts   # URL → controller mapping for /api/tasks CRUD
│   ├── controllers/
│   │   ├── health.controller.ts   # GET /api/health handler
│   │   └── task.controller.ts     # Task CRUD: parse body → service → HTTP response
│   ├── services/
│   │   └── task.service.ts  # TaskService class + taskService singleton; in-memory Map storage
│   ├── types/
│   │   └── task.ts          # Task, CreateTaskInput, UpdateTaskInput interfaces
│   └── middleware/
│       ├── errorHandler.ts  # ApiError class, notFoundHandler, centralized JSON error handler
│       └── validate.ts      # parseCreateTaskBody / parseUpdateTaskBody validation
├── public/                  # Web UI served by express.static (no build step)
│   ├── index.html           # Single page: banner, masthead, issue form, board, footer
│   ├── app.js               # Browser logic: state, render, fetch calls, event delegation
│   ├── styles.css           # "Work order board" theme; design tokens in :root
│   └── favicon.svg          # Tab icon
├── tests/
│   ├── tasks.api.test.ts    # 24 Supertest tests: API behavior, validation, static UI, 404s
│   └── task.service.test.ts # 6 Vitest unit tests: service defaults, ordering, updates, delete
├── dist/                    # Build output of `npm run build` (gitignored; not committed)
├── .env                     # Local overrides, currently only the PORT key (gitignored; NOT auto-loaded — see project-flow.md)
├── .gitignore               # node_modules/, dist/, coverage/, .env*
├── .npmrc                   # fund=false, update-notifier=false, audit=true
├── eslint.config.mjs        # ESLint 10 flat config (Node globals for TS, browser for public/)
├── package.json             # Scripts, deps (express, helmet), engines node >=20
├── package-lock.json        # Locked versions; CI installs from it with npm ci
├── tsconfig.json            # Strict ES2022, noEmit; typechecks src + tests + vitest.config.mts
├── tsconfig.build.json      # Extends tsconfig.json; compiles src/ → dist/ (rootDir src, outDir dist)
├── vitest.config.mts        # Node environment, include tests/**/*.test.ts
└── README.md                # Full manual: setup, API reference, GitLab CI/CD and security notes
```

## Areas and responsibilities

| Area | Files | Responsibility |
| --- | --- | --- |
| App assembly | [src/app.ts](../../../src/app.ts) | Builds the Express app: `helmet()` → `express.json({ limit: '16kb' })` → `express.static(public/)` → `/api` router → `notFoundHandler` → `errorHandler`. Exported as `createApp()` so tests build a fresh app per file. |
| Process lifecycle | [src/server.ts](../../../src/server.ts) | Reads `PORT` (default 3000, non-numeric falls back to 3000), starts listening, handles SIGINT/SIGTERM with `server.close`. |
| Routing | [src/routes/index.ts](../../../src/routes/index.ts), [src/routes/task.routes.ts](../../../src/routes/task.routes.ts) | URL → function mapping only. No logic lives here. |
| Controllers | [src/controllers/task.controller.ts](../../../src/controllers/task.controller.ts), [src/controllers/health.controller.ts](../../../src/controllers/health.controller.ts) | Translate HTTP ↔ service: parse/validate bodies, map "missing" results to `ApiError(404, ...)`, set status codes (201/204). |
| Business logic + storage | [src/services/task.service.ts](../../../src/services/task.service.ts) | `TaskService` wraps a `Map<string, Task>`: create (UUID + timestamp), partial update, delete, list in insertion order. Exports a module-level `taskService` singleton; `reset()` clears the store (used by tests). No Express imports — unit-testable in isolation. |
| Types | [src/types/task.ts](../../../src/types/task.ts) | The shared `Task` shape (`id`, `title`, `description`, `completed`, `createdAt`) and create/update inputs. Single source of truth for [API payloads](api.md). |
| Validation | [src/middleware/validate.ts](../../../src/middleware/validate.ts) | Whitelist parsing: trims strings, enforces title ≤ 200 / description ≤ 2000 chars, booleans only, drops unknown fields, rejects empty updates. Throws `ApiError(400, ...)` on violation. |
| Error handling | [src/middleware/errorHandler.ts](../../../src/middleware/errorHandler.ts) | `ApiError` with `statusCode`; `notFoundHandler` for unmatched routes; `errorHandler` renders the `{ error: { status, message } }` JSON shape and hides 5xx messages in production. |
| Web UI | [public/index.html](../../../public/index.html), [public/app.js](../../../public/app.js), [public/styles.css](../../../public/styles.css) | Framework-free single page. Component behavior is mapped in [project-components.md](../project-ui-ux/project-components.md); visual system in [layout.md](../project-ui-ux/layout.md). |
| Tests | [tests/tasks.api.test.ts](../../../tests/tasks.api.test.ts), [tests/task.service.test.ts](../../../tests/task.service.test.ts) | 30 tests total. API tests reset the store via `taskService.reset()` in `beforeEach`. |

## Generated and ignored boundaries

- `dist/` — TypeScript build output (`npm run build`), gitignored, never edited by hand. `npm start` runs `dist/server.js`. Static serving keeps working in both modes because [src/app.ts](../../../src/app.ts) resolves `public/` as a sibling of `__dirname` (`src/../public` in dev, `dist/../public` when compiled).
- `node_modules/`, `coverage/` — installed/generated, gitignored.
- `.env` — local config file, gitignored. Only the `PORT` key exists today. Nothing in the codebase loads it (no `dotenv` dependency); see [project-flow.md](project-flow.md).

## Not present in this working copy

The README documents a GitLab CI/CD pipeline (`.gitlab-ci.yml`, `.gitlab/merge_request_templates/Default.md`) and security-scanning includes, but **this working copy contains neither `.gitlab-ci.yml` nor a `.gitlab/` directory**. The pipeline description in the README is reference material for where the project is intended to run, not files that exist here. Everything else in the README (scripts, API, structure) matches the source.
