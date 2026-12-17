# TaskFlow UI layout

How the interface is organized and how it should look and respond. Everything here lives in [public/styles.css](../../../public/styles.css) (581 lines, custom CSS, no framework); the markup it styles is in [public/index.html](../../../public/index.html), interaction ownership in [project-components.md](project-components.md).

## Visual identity: "work order board"

The theme imitates an industrial paper work-order system: warm paper background, hard 2px ink borders, offset hard shadows, mono-uppercase labels, a hazard-stripe divider, and a green "Done" stamp on completed cards. No CSS framework; all styles are hand-rolled.

## Design tokens (`:root` in styles.css)

| Token | Value | Used for |
| --- | --- | --- |
| `--paper` | `#e8e9e3` | Page background |
| `--card` | `#f8f8f3` | Panels, masthead, footer, cards |
| `--card-raised` | `#fdfdf9` | Inputs, buttons, ticket chip |
| `--ink` | `#1d2023` | Primary text, borders, active filter background |
| `--ink-soft` | `#565b5e` | Secondary text (labels, meta, placeholders area) |
| `--line` | `#26292c` | Strong borders (2px) |
| `--signal` | `#ffc400` | Signal yellow — primary buttons, wordmark accent, checked checkbox |
| `--signal-deep` | `#e0ac00` | Primary button hover, focus ring |
| `--danger` | `#c6362c` | Form errors, delete hover/confirm |
| `--ok` | `#2e7d4f` | Status lamp, Done stamp |
| `--radius` | `4px` | Panels/cards |
| `--shadow-tag` | `3px 3px 0 rgba(29,32,35,.14)` | Offset hard shadow on panels/cards |
| `--font-body` / `--font-display` | `"Archivo", "Segoe UI", system-ui, sans-serif` | Text and headings (Google Fonts, variable width axis) |
| `--font-mono` | `"IBM Plex Mono", ui-monospace, …` | Labels, buttons, meta, error banner, ticket numbers |

Fonts load from Google Fonts (`Archivo` with `wdth,wght@125,400..900` axis, `IBM Plex Mono` 400–600) via `<link>` in index.html; system fallbacks cover offline use.

## Layout hierarchy

```text
body (paper background, 16px/1.5 Archivo)
├── #api-banner            full-width ink bar (mono 13px) when visible
├── header.masthead        card background, 2px bottom border
│   └── .masthead-inner    max-width 780px, centered, 30px/20px padding
│       ├── .eyebrow       mono 12px uppercase, letter-spacing .14em
│       ├── .masthead-row  flex baseline: wordmark ↔ api-status lamp
│       └── .board-meta    mono 13px summary line
│   └── .hazard            9px diagonal stripe (ink/signal, repeating-linear-gradient 45deg)
├── main.layout            max-width 780px centered, 30px top / 60px bottom padding
│   ├── .issue-panel       card panel: heading + form (labels above full-width inputs)
│   └── .board (34px top margin)
│       ├── .board-toolbar flex → .filters segmented control
│       ├── .task-list     CSS grid, 16px gap, list-style none
│       │   └── li.tag-card  card w/ hole punch (::before circle at left), 16px padding
│       └── #empty-state   dashed-border mono message
└── footer.footer          card background, 2px top border, mono 12px caption
```

Single-column, no sidebars, no fixed/sticky elements. Card internals: `.tag-head` (checkbox · ticket chip · title · delete) → optional `.task-description` → `.tag-foot` (dashed top border: issued timestamp ↔ actions), indented 44px to clear the checkbox column.

Signature details:

- **Wordmark** — `.wordmark` at `font-stretch: 125%`, weight 900, `clamp(40px, 8vw, 64px)`, uppercase; `FLOW` sits in a signal-yellow block (`.wordmark-accent`).
- **Hazard stripe** — `.hazard` 45° ink/yellow stripes between 2px borders, under the masthead.
- **Cards** — 2px `--line` border, `--shadow-tag` offset shadow, punched hole (`.tag-card::before`) suggesting clipboard tags; done cards get `#f1f1ea` background and the rotated **Done** stamp.
- **Stamp** — `.stamp` absolutely positioned top-right, `rotate(-8deg)`, 2.5px `--ok` border, `stamp-in` scale animation.
- **Buttons** — `.btn` mono uppercase; hover lifts `translate(-1px,-1px)` with a hard shadow; variants `.btn-primary` (signal yellow), `.btn-mini`, `.btn-quiet`, `.btn-danger`.
- **Filters** — segmented control; active button (`aria-pressed="true"`) is ink with signal text.
- **Custom checkbox** — `.task-check` 20px, checked = signal background + mono `✓`.
- **Lamp** — `.lamp` 11px dot; `data-state="live"` turns it green with a slow `lamp-pulse` glow. (`data-state="offline"` is styled red but never set by app.js — see [project-components.md](project-components.md#ui-states).)

## Responsive behavior

One breakpoint, evidenced in styles.css:

- **`@media (max-width: 560px)`** — `.task-description`, `.tag-foot`, and `.edit-fields` drop their 44px left indent; the card hole punch is hidden; `.tag-foot` wraps. The layout is inherently fluid (max-width 780px column, `flex-wrap` on masthead row / banner / toolbar), so this breakpoint is about clearing the checkbox gutter on narrow phones.
- **Type scaling** — the wordmark uses `clamp(40px, 8vw, 64px)`; everything else is fixed-size and flows.
- Verified down to phone width per the README; no tablet-specific rules exist.

## <a id="a11y-and-motion"></a>Accessibility and motion

- **Focus** — global `:focus-visible` ring: 3px solid `--signal-deep`, offset 2px. All controls are real `<button>`/`<input>` elements with `aria-label`s (details in [project-components.md](project-components.md#accessibility-notes)).
- **Reduced motion** — `@media (prefers-reduced-motion: reduce)` disables the lamp pulse, the stamp animation, and button transitions.
- **Errors** — form error is a `role=alert` panel with a 4px `--danger` left border on a light red background; edit-card errors are inline red text.
- **Contrast** — ink-on-paper palette; active-filter and banner combinations were designed for mono terminal-style text.

## Platform constraints

- Helmet's default CSP (set by [src/app.ts](../../../src/app.ts)) allows only same-origin scripts — the page must never gain inline `<script>` handlers or `innerHTML` rendering; styles from `https:` and fonts from `https:` are allowed, which is why Google Fonts works.
- `[hidden] { display: none !important; }` guarantees that JS toggling `hidden` always wins over display rules.

## Visual checks

1. `npm run dev`, open `http://localhost:3000`.
2. Confirm the hazard stripe, wordmark accent block, and green `API LIVE` lamp.
3. Create a task → card shows ticket chip, indented description area, dashed foot; complete it → yellow checkbox + rotated Done stamp and grayed text.
4. Click Delete → label flips to `SURE?` (danger background on second click) and reverts after ~2.5 s.
5. Resize below 560px → indent gone, hole punch hidden, foot wraps; check the focus ring with Tab and reduced-motion behavior at the OS level.
6. Automated regression for serving: the "web UI (monolith)" block in [tests/tasks.api.test.ts](../../../tests/tasks.api.test.ts) verifies `/`, `/styles.css`, and `/app.js` (content types only — visual behavior is manual).
