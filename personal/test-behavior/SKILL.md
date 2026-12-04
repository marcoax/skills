---
name: test-behavior
description: Review eraCms tests as KEEP, REWRITE, or DELETE, and guide meaningful test changes. Use for test-suite cleanup or weak regression coverage; assess observable behavior and concrete defects rather than implementation details or assertion counts.
---

# Test behavior

Keep tests that protect a useful contract against a realistic regression. This skill is self-contained and requires no other skills or particular MCP server.

## Review scope

Start with the requested directory, module, or change. Read applicable repository instructions, the production behavior, and nearby tests. For a whole-suite request, review in coherent batches and state which batches are complete; do not present a sample as a full audit.

A review is read-only by default. **DELETE** is a recommendation, not permission to remove a test. Apply cleanup when the user has authorized it; existing authorization does not need to be requested again.

## Evaluate each test

Identify the contract, the production entry point exercised, the observed outcome, and one realistic defect that should make the test fail. Expected results should come from the requirement or independently chosen examples, not from recomputing the result with the same implementation.

For eraCms, useful outcomes include rendered content and links, access decisions, JSON payloads, persisted state, visibility, order totals, and externally meaningful side effects. An internal function can also have a meaningful contract; prefer the smallest boundary that proves it.

Watch for assertions that only check method existence, implementation text, internal call order, copied constants, fixture data, or values computed by the subject itself. These are investigation signals, not automatic deletion rules. A smoke test, empty result, exception, schema constraint, or security denial can protect a real contract.

Start from the null baseline: a test is honest only if it goes red when every function under test returns an empty or default value and performs no effect. Then ask whether a plausible error would leave it green. When uncertain and worthwhile, verify this with a temporary, isolated change or reproduction, restore it, and report the result. Treat an unexecuted counterexample as reasoning, not measured evidence.

Use mocks at external boundaries when necessary. Check meaningful payloads or effects; avoid replacing the behavior under test with mocks. Negative cases should demonstrate why the operation is denied or absent, and verify no forbidden effect occurs. When the expected result is empty or a denial, add a positive companion case that goes red under the null baseline; it distinguishes correct denial from a path that never works.

## Classify

| Decision | Criteria |
| --- | --- |
| **KEEP** | Protects an observable contract or meaningful invariant against a concrete regression, at proportionate cost. |
| **REWRITE** | The contract matters, but weak assertions, excessive mocking, or coupling leave it poorly protected. Propose a concrete input, result, and appropriate boundary. |
| **DELETE** | Exercises no useful behavior, protects an obsolete contract, or duplicates coverage without a distinct failure mode. Identify replacement coverage or explain why none is needed. |

Simple tests can be valuable. Security and historical regression tests deserve attention to the failure they prevent. Different inputs are not duplicates when they cover distinct edge cases. Preserve tests enforcing supported public values or data integrity when those values are themselves the contract.

## Move or remove coverage

For each move or duplicate removal, name the test that remains and the failure modes it must catch, at the smallest boundary that exposes them: a PHPUnit data provider for input combinations that run without Laravel; a Feature test for route wiring, middleware, request validation, or policy enforcement; a database test for query boundaries, constraints, or locks.

## Measure performance when it matters

When speed motivates the cleanup or the change alters fixture or app setup costs, profile to find the costly setup, then time the same affected group before and after with the same environment and runner options; for a suite-wide change, the full suite with its test count. Speed gains keep per-test data isolated. Report measurements you could not take.

## Report and authorized cleanup

List reviewed tests by file and test name, with classification, protected behavior, rationale, and any proposed rewrite or replacement coverage. Mark unresolved cases as provisional and state what evidence would settle them. Summarize coverage gaps and the smallest useful cleanup plan.

When cleanup is authorized, preserve the required failure modes, make focused edits, and run affected tests. Before moving or removing a test, prove its replacement goes red: in an isolated working copy, introduce a plausible regression for each failure mode that would lose its current test, confirm the replacement fails for that reason, restore, and confirm it passes. Reuse an existing replacement that already goes red; add or strengthen one only where coverage is missing. A failure mode you cannot verify keeps its current test and is reported as a gap. If a REWRITE has no honest form at a practical cost, reclassify it as DELETE and report the uncovered contract as a gap. Broaden validation for shared behavior and follow repository-required checks; for suite-wide cleanup, run the full suite. Report actual results and blockers. Optimize regression protection and maintenance cost, not test count or coverage percentage alone.
