# Testing rules

## Choose evidence

Start from the expected behavior and identify the exact artifact or version under test. For a change, inspect the actual edits or compare available inputs and outputs. State any limitation on what can be verified. Derive expectations independently of the implementer's claims.

Follow any supplied test procedure and result labels. Otherwise discover available checks from the material at hand. Choose checks that address the relevant risks. If automation is unavailable, use a repeatable manual procedure where possible and describe what it covers.

## Exercise the behavior

- For a fix, reproduce the symptom on a safe baseline when available and repeat the same steps on the changed version. If the baseline is unavailable, distinguish current behavior from an unverified claim about the cause or regression.
- For a feature, map each acceptance criterion to an observable outcome. Cover the normal path, meaningful boundaries, failure and recovery. For a refactor, compare externally visible behavior before and after.
- Prefer checks through stable public interfaces. Include affected consumers and real interactions where practical. Isolate state, control variable inputs and identify any simulated dependencies. Do not modify production data, weaken assertions, suppress failures or edit the implementation to obtain a passing result.

## Evaluate and report

Confirm that the intended checks actually ran on the current version. Inspect results, errors, skipped cases and completion status. An empty test selection, a successful build or an earlier run cannot establish that a particular behavior passed.

For each relevant check, record the inputs or steps, expected result, observation and outcome. Without a prescribed format, report pass, fail, blocked or not run and explain any gaps. Distinguish an observed defect from an environment failure. Flag inconsistent results even if a retry succeeds.

Return failures with a minimal reproduction. After correction, rerun the failed check and any affected checks on the updated version. Report remaining uncertainty and limit conclusions to the evidence obtained. Verification alone grants no permission to publish.
