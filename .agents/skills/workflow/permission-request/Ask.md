# Decide whether to wait for approval

Immediately after [Tell](Tell.md), read `require_approval` from the workspace [configuration](../../../config.md#repository-settings) for each new, revised or resumed plan. Only the unquoted YAML boolean `false` allows automatic continuation. Treat an absent, unreadable or invalid setting as `true`.

- **`true`** — Ask whether to implement the summarized scope and wait for explicit approval before assigning a writer or editing code. Silence, elapsed time and peer agreement never count. If the user has already explicitly approved this exact plan, including a direct instruction to implement it, proceed without asking twice.
- **`false`** — Continue directly to [Implementation](../implementation/touch.md) in the same run. Do not ask for confirmation or wait for a reply.

Honor an explicit instruction to stop at the plan, a refusal or a withdrawal of approval under either setting. Return the summary and leave code untouched. If the user requests changes to the scope, return to [scope confirmation](../planning/scope-ensurement.md) and repeat Tell and Ask for the new proposal.

Once authorized, pass the plan, scope and authorization decision to [Implementation](../implementation/touch.md). Tool permissions and publication remain separate.
