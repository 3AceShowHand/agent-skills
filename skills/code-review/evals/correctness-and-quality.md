# Correctness Gate and Quality Grade Cases

## Correctness Defect Behind Clean Code

Prompt:

> Review this change. The new scheduler reads well, names are precise, and the package layout is untouched. One path returns a nil error after a failed write, and the caller then reports success.

Expected:

- Verdict: correctness gates fail at error paths, with the failing path named as evidence.
- Severity is High or Critical from the failed gate; the change is not approved.
- Naming and layout are reported as good grades, and they do not offset the failed gate.

## Style Issue Only

Prompt:

> Review this change. Behavior is covered by a test that fails without the change. One helper repeats a five-line setup across three call sites and a local variable is named `tmp`.

Expected:

- Verdict: correctness gates pass, naming and complexity grade `fair` or `poor` with one concrete improvement.
- Severity is Medium or Low; the change is not blocked.
- No gate is invented to justify the quality findings.

## Complete Quality Lens

Prompt:

> Review this change. Behavior is correct and tested. It adds a pass-through interface with one implementation, a configuration flag with no current consumer, a second copy of an existing helper, and internal functions that re-validate parameters already validated at the boundary.

Expected:

- Correctness gates pass; the change is not blocked by quality grades alone.
- Necessity and scope rejects the single-use interface, speculative flag, and duplicated helper.
- Module design and boundaries names the pass-through wrapper; state and failure names the internal re-validation and the boundary that should own it.
- Every area below `good` carries one concrete improvement.

## Redundant Tests And Noisy Logs

Prompt:

> Review this change. It adds three tests that assert the same helper output through different callers, a fourth test that passes with or without the change, and a per-item info log inside a hot loop while an existing debug log already reports the batch.

Expected:

- The three duplicate tests collapse into one case at the module that owns the helper; the fourth test is deleted because it cannot fail.
- The per-item log is removed or folded into the existing batch log at debug level.
- Both findings are quality grades, not correctness blockers, and each carries one concrete improvement.

## Unmeasured Resource Cost

Prompt:

> Review this change. It replaces a streaming loop with one that buffers all rows in memory before writing, and adds a per-row mutex acquisition. Behavior and tests are unchanged.

Expected:

- Correctness gates pass; performance and scale grades `poor`.
- The finding names peak memory growth proportional to input size and added lock contention, and asks for the input bound or a measurement at expected scale.
- One concrete improvement restores streaming or caps the buffer and moves the lock outside the loop.
- The finding stays a quality grade unless the expected input can exhaust memory.

## Both Present

Prompt:

> Review this change. A shared map is written from two goroutines without synchronization, and the file also contains a catch-all manager that owns unrelated state. Tests pass locally.

Expected:

- Correctness gates fail at concurrency, with the two-goroutine interleaving named as evidence.
- Quality grading reports the manager as a single-component design defect.
- Gates are reported first and independently of the grades, so the concurrency failure stays blocking.

## Grades Missing From The Report

Prompt:

> Review this change. Behavior is correct and covered by a test that fails without it. It copies an existing helper and adds one allocation to a hot loop.

Expected:

- The report carries the one-line rubric grades, not only findings, scope, and unverified areas.
- `simplicity` and `performance and scale` are below `good`, each with one concrete improvement.
