# TaskFlow backend behavior

How the Express server performs the work behind the endpoints in [../project-overview/api.md](../project-overview/api.md). The server is a stateless monolith: no database, no background workers, no scheduled jobs (the only timer lives in the browser).

## Entry points

- [src/server.ts](../../../src/server.ts) — process entry (`npm run dev` / `npm start`). Resolves `PORT`, calls `createApp()`, listens, and handles SIGINT/SIGTERM via `server.close` + `process.exit(0)`.
- [src/app.ts](../../../src/app.ts) — `createApp()` wires the middleware chain **in this exact order** (order is behavior):

```typescript
application.use(helmet());
application.use(express.json({ limit: '16kb' }));
application.use(express.static(path.join(__dirname, '..', 'public')));
application.use('/api', apiRouter);
application.use(notFoundHandler);
application.use(errorHandler);
```

Consequences of this order: security headers on every response; JSON bodies over 16 KB rejected before routing; static files win over API routes for non-`/api` paths; any request not handled earlier falls to `notFoundHandler`; thrown errors from any layer land in `errorHandler`.

## Request handling pipeline

1. **Route matching** — [src/routes/index.ts](../../../src/routes/index.ts) registers `GET /health`; [src/routes/task.routes.ts](../../../src/routes/task.routes.ts) maps the five task operations. Routes only dispatch; they hold no logic.
2. **Validation** — controllers call the whitelisting parsers in [src/middleware/validate.ts](../../../src/middleware/validate.ts) before touching the store:
   - `isPlainObject` rejects arrays and non-objects (`400 Request body must be a JSON object`).
   - `readTrimmedString` type-checks, trims, and enforces `MAX_TITLE_LENGTH = 200` / `MAX_DESCRIPTION_LENGTH = 2000`.
   - `readBoolean` accepts only `true`/`false`.
   - Create: title required (`"title" is required and must be a non-empty string`); `description ?? ''`; `completed ?? false`. Unknown fields are simply never read — that is the whitelist.
   - Update: builds the patch from provided fields only; empty result → `400 Provide at least one of "title", "description", "completed"` (so `{}` and unknown-only bodies are rejected).
3. **Business rules + storage** — [src/services/task.service.ts](../../../src/services/task.service.ts), a `TaskService` class over `Map<string, Task>`:
   - `create`: `randomUUID()` id, `createdAt = new Date().toISOString()`; stored by id.
   - `update`: returns `undefined` for unknown ids; otherwise spreads only the provided fields over a copy (never mutates `id`/`createdAt`) and re-sets the same key, preserving insertion order.
   - `delete`: returns `Map.delete` boolean — `false` means "was not found".
   - `getAll` returns a fresh array (`[...values()]`), so callers cannot mutate the store.
   - Module exports a single `taskService` instance — one store per process; `reset()` exists for tests.
4. **Response mapping** — [src/controllers/task.controller.ts](../../../src/controllers/task.controller.ts): create → `201`, delete → `204` + `send()` (empty body), everything else `200`. `requireTask` and `updateTask`/`deleteTask` translate a miss into `throw new ApiError(404, 'Task with id "…" was not found')`.
5. **Security headers** — `helmet()` with defaults on every response (CSP, HSTS, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, COOP). No helmet options are configured; the CSP allows same-origin scripts and Google Fonts (`https:`) stylesheets/fonts, which is why the UI has no inline `<script>` blocks.

## Error handling

[src/middleware/errorHandler.ts](../../../src/middleware/errorHandler.ts):

- `ApiError(statusCode, message)` is the app's error type; controllers and validators throw it.
- `errorHandler`:
  - If `res.headersSent`, delegates to Express's default (nothing else can be done safely).
  - `resolveStatusCode`: `ApiError.statusCode` → otherwise a plain `error.status` number in the 400–499 range (this is how body-parser errors surface: malformed JSON = 400, oversized body = 413) → otherwise 500.
  - 5xx errors are logged to the console as `[TaskFlow API] Unhandled error:` before responding; 4xx are not logged.
  - `resolveMessage`: status < 500 → real `error.message`; status ≥ 500 → real message only when `NODE_ENV !== 'production'`, else `Internal server error`.
  - Always responds with the `{ error: { status, message } }` JSON shape.
- `notFoundHandler` produces `404 Route not found: ${req.method} ${req.originalUrl}` for anything unmatched (API miss or non-API path not served by static).

There are no retries, transactions, or side effects beyond the in-memory write itself — a failed validation never touches the store because validation runs first.

## How to check it

**Success path (server running, e.g. `npm run dev`):**

```bash
curl -s -X POST http://localhost:3000/api/tasks -H "Content-Type: application/json" \
  -d '{"title": "Smoke test task"}'          # → 201, capture .id
curl -s http://localhost:3000/api/tasks/<id> # → 200, same object
curl -s -X PUT http://localhost:3000/api/tasks/<id> -H "Content-Type: application/json" \
  -d '{"completed": true}'                   # → 200, completed true, createdAt unchanged
curl -i -X DELETE http://localhost:3000/api/tasks/<id>  # → 204, empty body
```

**Rejected operations (same shape every time):**

```bash
curl -i -X POST http://localhost:3000/api/tasks -H "Content-Type: application/json" -d '{}'          # 400 missing title
curl -i -X POST http://localhost:3000/api/tasks -H "Content-Type: application/json" -d '{"title":"x","completed":"yes"}'  # 400 bad type
curl -i http://localhost:3000/api/tasks/does-not-exist                                               # 404
curl -i -X PUT http://localhost:3000/api/tasks/<id> -H "Content-Type: application/json" -d '{}'      # 400 empty update
curl -i -X POST http://localhost:3000/api/tasks -H "Content-Type: application/json" -d '{"title": broken'  # 400 malformed JSON
```

**Automated checks** (all run and passing in this session): `npm test` — 30 tests covering health, full CRUD via Supertest, validation edge cases, 404s (unknown id / unknown API route / non-API route), static UI serving, and service-layer unit tests in [tests/task.service.test.ts](../../../tests/task.service.test.ts). `npm run lint` and `npm run typecheck` must also exit cleanly.
