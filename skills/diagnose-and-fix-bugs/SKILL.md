---
name: diagnose-and-fix-bugs
description: Use when diagnosing or fixing functional bugs, flaky tests, regressions, crashes, data corruption symptoms, production incidents, or unexplained incorrect behavior. Builds a tight feedback loop, reproduces and minimizes the failure, tests falsifiable hypotheses, isolates root cause, applies a minimal fix, adds regression coverage only when the changed behavior needs it, cleans up instrumentation, and reports remaining uncertainty. Use performance-engineering instead when latency, throughput, memory, CPU, IO, or contention is the dominant symptom.
---

# Diagnose and Fix Bugs

## Core Contract

- Start with the narrowest reliable pass/fail signal that exercises the reported symptom.
- Before proposing a code-level cause, locate the relevant implementation in the exact version that ran and trace the entry point, call path, state or data changes, and effective configuration that can produce the symptom. Use logs and metrics to test that code mechanism, not replace source inspection.
- Scale rigor to difficulty: one strong hypothesis may be enough for an obvious bug; hard bugs need a tighter loop, minimization, and ranked hypotheses.
- Do not make a speculative fix when the failure cannot be reproduced or supported by evidence.
- Fix root cause with the smallest safe change and verify the changed invariant with sufficient evidence.
- When responding to review feedback or cross-repository rollout risks, evaluate the simplest resolution first (tighten comments, reuse existing libraries, narrow scope, or sequence rollouts). Do not add handwritten retry loops, fallback branches, or compatibility shims unless simpler alternatives fail.

## Workflow

1. State observed and expected behavior.
2. Build a feedback loop: a test, CLI command, request script, browser check, trace replay, harness, differential run, or human-guided script that can catch this exact failure.
3. Reproduce the issue and minimize the scenario. For flaky bugs, raise and measure the reproduction rate rather than waiting for a perfect repro.
4. Locate the relevant code in the exact executed version. Trace from the runtime entry point through callers, callees, state or data transformations, and effective configuration to the observed behavior.
5. Map logs, metrics, traces, inputs, tests, environment, versions, and recent changes to that code path.
6. Form falsifiable hypotheses. For hard bugs, rank 3–5 and state what observation would confirm or reject each one.
7. Test one variable at a time. Prefer debugger inspection or targeted, uniquely tagged logs; do not log everything.
8. If evidence shows that performance is the dominant problem rather than functional correctness, hand the reproduction, source path, and evidence to `performance-engineering` before changing code.
9. Identify uncovered behavioral invariants before adding a regression test. Honor explicit user limits on unit tests. Skip unit tests—and never introduce test-only abstractions or mock servers—for thin SDK or configuration pass-throughs, trivial wiring, runtime or end-to-end covered paths, internal panic assertions, or operational logging changes; add focused coverage only when an uncovered core correctness invariant warrants it.
10. Apply the smallest root-cause fix. For missed log redaction, reuse existing formatters or redactors at confirmed leaking output boundaries. Change a shared `String`/`Error` method or expand to other log calls only when the reported leak requires it; preserve unaffected diagnostics and serialization. Avoid unrelated cleanup.
11. Select verification proportional to the diff and unresolved risk. For lightweight edits (small local fixes, comment or config adjustments, local renames, or standalone test deletions), verify by reading the diff, bindings, imports, and callers, and skip heavy `lint`, `check`, `build`, and `test` runs. When runtime proof is needed, run only the narrowest targeted test or command; do not run package-wide, multi-package, `-race`, failpoint, or full-suite targets unless explicitly requested or mandated by repository rules. Repeat earlier commands only when new edits invalidate them.
12. Remove temporary instrumentation and harnesses. Record the supported root cause, remaining uncertainty, and any architectural gap that prevented good coverage.

## Feedback Loop Standard

For difficult bugs, the loop should be:

- **Specific:** fails on the user's symptom, not a nearby error.
- **Deterministic enough:** repeated runs give a useful verdict; pin time, randomness, network, and filesystem state when possible.
- **Fast:** narrow setup and skip unrelated initialization.
- **Agent-runnable:** automate it; use `scripts/hitl-loop.template.sh` only when human interaction is unavoidable.

If no useful loop can be built, list what was tried and request the missing environment, trace, log, recording, or permission for temporary instrumentation.

## References

- Read `references/debugging-playbook.md` for feedback-loop options, hard-bug branches, instrumentation, and cleanup.
- Read `references/regression-test-checklist.md` before adding regression coverage.
- Use `scripts/hitl-loop.template.sh` only when reproduction requires human actions that cannot be automated.

## Stop Conditions

- The issue cannot be reproduced and the proposed fix is speculative.
- Evidence points to unrelated failures outside the requested scope.
- A fix would change public behavior, data, compatibility, or security without explicit user approval.

## Output Rules

- Separate observed facts, hypotheses, and assumptions.
- Do not claim root cause unless evidence supports it.
- Report the verification evidence and remaining uncertainty. Distinguish static conclusions from commands actually run and their results.
