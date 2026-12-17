# Coding rules

Apply these rules to the code you change. Preserve unrelated work and follow the language and conventions in use. For a diagnosis-only request, return findings without editing.

## Understand the behavior

- Trace inputs, state changes, outputs and callers. Compare the intended behavior with executable code, tests and observed results. Treat existing comments as clues that can become stale.
- For a defect, narrow the reproduction and locate the first point where the result diverges. Test one plausible cause at a time. If a fix fails, revisit the evidence before adding another change. Distinguish a confirmed cause from a hypothesis.
- Look for an existing owner of the behavior and inspect its contract before changing shared code. Preserve public interfaces, error semantics and stored data unless the requested change requires otherwise. Check affected consumers when a contract changes.

## Implement in small steps

- Pick one observable behavior. With `coding.tdd` set to `preferred` or unset, start with a focused failing test or reproduction where practical. With `required`, observe the test fail for the intended reason before implementing a behavior change. If blocked, report the missing prerequisite. For a refactor, establish the existing behavior first. Make the smallest complete change, verify it, then simplify while keeping the check passing.
- Choose names that communicate purpose, units and side effects. Keep functions focused, inputs explicit and control flow easy to follow. Prefer guard clauses where they reduce nesting.
- Use names, types and behavior-focused tests to express intent. For `coding.comments`, `none` or unset excludes explanatory comments, `minimal` allows a short explanation of a non-obvious constraint, and `project` follows local conventions. Preserve required notices, directives and unrelated comments. Avoid commented-out code and TODO notes.
- Keep the design simple (KISS). Build only what the current requirements justify (YAGNI). Keep unrelated cleanup out of the change.

## Choose a design that fits

- **Reuse and DRY.** Share a rule when its callers need the same contract and would change together. Similar-looking code can represent independent policies.
- **Object-oriented design.** Where objects fit, encapsulate state and protect invariants through a small public API. Prefer composition. Use inheritance only when a subtype honors the parent contract. Keep simple transformations as functions where appropriate.
- **SOLID.** Give each unit one responsibility. Isolate real variations behind narrow interfaces, preserve substitutability and keep callers independent of unused operations. Separate core decisions from replaceable I/O.
- **Design patterns.** Use a pattern for an identified problem, such as an adapter for incompatible interfaces or a strategy for interchangeable algorithms. Avoid speculative classes and layers.

## Check the result

Validate untrusted inputs at boundaries, preserve authorization checks and handle failures without leaking sensitive values. Consider cleanup, partial updates and repeated operations where relevant.

Review the final changes against the request. Check the affected behavior and existing callers with the tools available. Report what changed, what was verified and what remains uncertain to the user or assigned owner. Include a repeatable check for anyone taking over verification.
