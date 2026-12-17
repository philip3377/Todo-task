# Make the scoped change

Enter only after [Ask](../permission-request/Ask.md) allows implementation. Resolve `implementation_mode` and `implementer` from the workspace settings. In single mode, give one writer the full plan, the scope decision, source context and acceptance checks. The writer starts here without launching another planning round.

Apply the [coding rules](../../rules/coding/coder.md) before editing, including on a resumed plan or a fix returned by the tester.

Use the authorized implementation plan to edit the owning code and the necessary dependent files. Preserve unrelated workspace edits and stay within the identified files, symbols, and behavior boundaries.

If a dependency exposes a materially different change, return to [Scope confirmation](../planning/scope-ensurement.md) and resolve authorization for the revised scope. Once the diff implements the approved change, pass the plan, actual diff, acceptance checks and relevant decisions to the configured [tester](../testing/test.md).
