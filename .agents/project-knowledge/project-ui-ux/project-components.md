# TaskFlow UI components

Which part of the screen owns which interaction. The UI is a single framework-free page served at `/` by `express.static` from [public/index.html](../../../public/index.html); all logic is vanilla JS in [public/app.js](../../../public/app.js), styled by [public/styles.css](../../../public/styles.css) (visual system: [layout.md](layout.md)). There are no routes — one screen, no client-side navigation.

## Screen anatomy (index.html)

| Region | Root element | Purpose |
| --- | --- | --- |
| API banner | `#api-banner` (hidden by default) | Server-unreachable alerts with Retry / Dismiss buttons (`#api-retry`, `#api-dismiss`) |
| Masthead | `.masthead` | Eyebrow line, `TASKFLOW` wordmark, API status lamp (`#api-status` + `#api-status-label`), live board summary (`#board-meta`), hazard stripe |
| Issue panel | `section.issue-panel` | Create form `#new-task-form` (`novalidate`): title input `#new-title` (`maxlength=200`), notes input `#new-description` (`maxlength=2000`), inline error `#form-error` (`role=alert`), submit button "Issue order" |
| Board | `section.board` | Filter group `#filters` (built by JS), task list `#task-list`, empty-state text `#empty-state` |
| Footer | `.footer` | Static caption only |

## State ownership (app.js)

All UI state lives in one module-level object in [public/app.js](../../../public/app.js):

```javascript
const state = { tasks: [], filter: 'all', editingId: null, health: null };
```

- `tasks` — the server's array, re-fetched after every mutation; the DOM is always rebuilt from it (`render()`), never patched incrementally.
- `filter` — `'all' | 'active' | 'done'`; set by filter buttons, applied by `visibleTasks()`.
- `editingId` — id of the task whose card is swapped for an inline edit form (`buildEditCard`), or `null`.
- `health` — latest `/api/health` payload or `null` (drives the status lamp and uptime display).

Derived values: ticket numbers are the first 4 chars of the task UUID uppercased (`#A1B2`, `ticketNumber()`); the board summary in `renderMeta()` shows total/open/done counts plus server uptime as `hh:mm:ss`.

## Interactions and their owners

| Interaction | Owner | Flow |
| --- | --- | --- |
| Create task | `#new-task-form` submit → `handleCreate` | Client check (empty trimmed title → `#form-error` + focus, no API call) → `POST /api/tasks` → on API rejection the server message goes to `#form-error`; on success the form resets, focus returns to the title, `loadTasks()` re-renders |
| Toggle done | checkbox `change` on `#task-list` → `handleToggle` | `PUT /api/tasks/:id { completed }` then `loadTasks()`; server failure still triggers a refresh (checkbox state corrected on render) |
| Edit inline | card button `[data-action=edit]` → sets `state.editingId`, `render()` swaps in `buildEditCard` | Edit card has its own title/notes inputs (same maxlengths, `aria-label`s), local error `<p>` (`data-edit=error`), Save (`save-edit`) and Cancel (`cancel-edit`). Save validates the trimmed title client-side, then `PUT`; validation errors render inside the card; success clears `editingId` and reloads |
| Delete | card button `[data-action=delete]` → `armDelete` two-click confirm | First click arms: label changes to `SURE?` for 2.5 s (`CONFIRM_DELETE_MS`), then disarms itself. Second click within the window sends `DELETE /api/tasks/:id`, clears `editingId` if needed, reloads |
| Filter | `#filters` click → sets `state.filter`, `render()` | Buttons show live counts; `aria-pressed` marks the active one |
| Retry / Dismiss banner | `#api-retry` → `refreshAll()` (health + tasks in parallel); `#api-dismiss` → hide banner | Retry is shown only for "server unreachable" errors (`error.unavailable`); API validation errors never produce a banner |

Event handling is delegated: one `click` listener and one `change` listener on `#task-list` dispatch on `[data-action]` values (`toggle`, `delete`, `edit`, `cancel-edit`, `save-edit`), resolving the task id from the closest `[data-id]` card. Re-rendering replaces the whole list (`replaceChildren`), so listeners survive card rebuilds.

## Data dependencies and polling

- On load: `refreshAll()` runs `GET /api/health` and `GET /api/tasks` in parallel.
- `GET /api/health` is re-polled every 15 s (`HEALTH_POLL_MS`) — no backoff; it drives the lamp and the uptime in `#board-meta`.
- After every mutation the UI re-reads `GET /api/tasks` — it never assumes the mutation's result locally.
- The API wrapper `api()` (app.js): network failures throw with `unavailable: true` (banner-worthy); non-OK responses surface `body.error.message` from the server envelope; `204` returns `null`.

## UI states

| State | Where | What is shown |
| --- | --- | --- |
| Loading / connecting | `#board-meta` | `Connecting to the API…` (initial HTML), lamp `CHECKING…` (`data-state="unknown"`) |
| Healthy | lamp + `#board-meta` | `API LIVE` (`data-state="live"`), summary `N on the board · X open · Y done · uptime hh:mm:ss` |
| Server unreachable | `#api-banner` | `Cannot reach the TaskFlow API. Is the server running?` with Retry + Dismiss; board keeps last data |
| Board empty | `#empty-state` | `The board is clear. Issue your first work order above.` |
| Filter empty | `#empty-state` | `Nothing stamped done yet.` (done filter) or `No open work orders. Everything is done.` (active filter) |
| Create validation error | `#form-error` | Client: `A work order needs a title.`; server messages passed through verbatim |
| Edit validation error | card `[data-edit=error]` | Same client message or the server's 400/404 message, scoped to the card |
| Completed task | `.tag-card.is-done` | Grayed title/description + rotated `Done` stamp (CSS: [layout.md](layout.md)) |

Note: `styles.css` defines a lamp style for `data-state="offline"`, but `renderStatus()` only ever sets `unknown` or `live` — the offline style is currently unused dead CSS.

## Accessibility notes

- `role=alert` on `#form-error`; `aria-pressed` on filter buttons; `aria-label`s on each checkbox (dynamic: `Mark #XXXX done` / `Reopen #XXXX`), delete button (`Delete #XXXX`), and edit inputs (`Title for #XXXX` / `Notes for #XXXX`).
- Form uses `novalidate` — validation is custom (consistent styling and messages) instead of native browser bubbles.
- Focus rings and reduced-motion behavior are documented in [layout.md](layout.md#a11y-and-motion).

## Security-relevant rendering rule

Task content is rendered exclusively via `textContent` / `createTextNode` — never `innerHTML`. Combined with Helmet's CSP (no inline scripts), stored XSS through task titles/notes is not possible. Any new rendering code must keep this property.

## Check

UI serving is covered by tests in [tests/tasks.api.test.ts](../../../tests/tasks.api.test.ts) (`/` returns HTML containing "TaskFlow", `/styles.css` and `/app.js` served with correct content types). For behavior, start the server (`npm run dev`), open `http://localhost:3000`, and walk one mutation of each type (create → toggle → edit → delete) plus an empty-title submit to see the inline error.
