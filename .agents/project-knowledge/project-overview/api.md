# TaskFlow API reference

The public HTTP contract of the task API. All behavior below is implemented locally in this repository (no external service, no auth) and verified against the source and the test suite in [tests/tasks.api.test.ts](../../../tests/tasks.api.test.ts). Server-side handling rules live in [../project-backend/backend-behavior.md](../project-backend/backend-behavior.md).

## General rules

- **Base URL**: `http://localhost:<PORT>/api` (default port 3000, configurable via the `PORT` environment variable).
- **Content type**: every response is JSON; `DELETE` success returns `204` with an empty body.
- **Authentication**: none. No API keys, tokens, or CORS middleware — the bundled UI works because it is served from the same origin.
- **Versioning**: none. The `/api` prefix is the only namespace; there is no `/v1` segment.
- **Body size cap**: request bodies over 16 KB are rejected by the JSON parser before reaching controllers.
- **Task type** (from [src/types/task.ts](../../../src/types/task.ts)):

```typescript
interface Task {
  id: string;          // UUID (randomUUID), immutable
  title: string;       // trimmed, 1–200 chars
  description: string; // trimmed, 0–2000 chars, defaults to ""
  completed: boolean;  // defaults to false
  createdAt: string;   // ISO-8601 UTC timestamp, immutable
}
```

- **Error shape** — every error response uses the same envelope:

```json
{
  "error": {
    "status": 400,
    "message": "\"title\" is required and must be a non-empty string"
  }
}
```

For 5xx errors the message is replaced by `Internal server error` when `NODE_ENV=production` (see [backend-behavior.md](../project-backend/backend-behavior.md#error-handling)).

## Endpoints

### `GET /api/health`

Liveness probe consumed by the UI status lamp.

```bash
curl http://localhost:3000/api/health
```

- **200**:

```json
{
  "status": "ok",
  "uptime": 5.534,
  "timestamp": "2026-12-17T07:00:58.829Z"
}
```

`uptime` is `process.uptime()` in seconds (number); `timestamp` is the current time as an ISO string. Both change per call.

### `POST /api/tasks`

Create a task.

```bash
curl -X POST http://localhost:3000/api/tasks \
  -H "Content-Type: application/json" \
  -d '{"title": "Write CI pipeline", "description": "Set up CI", "completed": false}'
```

- **Request body** (JSON object): `title` required, non-empty string, ≤ 200 chars after trimming; `description` optional string ≤ 2000 chars; `completed` optional boolean. Unknown fields are silently dropped (whitelist parsing).
- **201** with the created task (server generates `id` and `createdAt`):

```json
{
  "id": "cf31ba37-70c0-444f-b4ab-341309d59582",
  "title": "Write CI pipeline",
  "description": "Set up CI",
  "completed": false,
  "createdAt": "2026-11-06T04:00:38.859Z"
}
```

- **400** if the body is not a JSON object, `title` is missing/empty/over 200 chars/non-string, `description` is over 2000 chars/non-string, or `completed` is not a boolean.

### `GET /api/tasks`

List all tasks.

```bash
curl http://localhost:3000/api/tasks
```

- **200** with an array in creation order; `[]` when the store is empty (always empty after a process restart).

### `GET /api/tasks/:id`

Read one task.

```bash
curl http://localhost:3000/api/tasks/cf31ba37-70c0-444f-b4ab-341309d59582
```

- **200** with the task object.
- **404** with message `Task with id "<id>" was not found` for unknown ids.

### `PUT /api/tasks/:id`

Partial update; only provided fields change. `id` and `createdAt` never change.

```bash
curl -X PUT http://localhost:3000/api/tasks/cf31ba37-70c0-444f-b4ab-341309d59582 \
  -H "Content-Type: application/json" \
  -d '{"completed": true}'
```

- **Request body** (JSON object): any of `title` (non-empty, ≤ 200), `description` (≤ 2000), `completed` (boolean). Unlike create, unknown fields are not just dropped — a body with **only** unknown fields (or an empty object) is rejected.
- **200** with the updated task.
- **400** if the body is empty, contains only unknown fields, or a provided field fails validation.
- **404** if the id does not exist.

### `DELETE /api/tasks/:id`

Delete a task.

```bash
curl -X DELETE http://localhost:3000/api/tasks/cf31ba37-70c0-444f-b4ab-341309d59582
```

- **204** with no body on success.
- **404** if the id does not exist.

## Error cases at the transport level

| Case | Status | Notes |
| --- | --- | --- |
| Malformed JSON body | 400 | Parser error message passes through, e.g. `Unexpected token } in JSON at position 10`; no stack trace |
| Body larger than 16 KB | 413 | Rejected by `express.json({ limit: '16kb' })`; code-read only, not covered by a test |
| Unknown API route (e.g. `GET /api/does-not-exist`) | 404 | `Route not found: GET /api/does-not-exist` |
| Unknown route outside `/api` (e.g. `GET /nowhere`) | 404 | Same JSON error shape — the `notFoundHandler` catches anything `express.static` did not serve |

## External interfaces the UI depends on (not part of the API)

The page loads Google Fonts stylesheets and font files from `fonts.googleapis.com`/`fonts.gstatic.com`; Helmet's default Content-Security-Policy allows them (`style-src … https:`, `font-src 'self' https:`). If the machine is offline the page still works, falling back to system fonts declared in [public/styles.css](../../../public/styles.css).
