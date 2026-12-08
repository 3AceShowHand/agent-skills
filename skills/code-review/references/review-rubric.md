# Review Rubric

## Severity

Severity follows the standard that owns the issue, and the standards do not trade against each other:

- Critical: a failed gate from `correctness-gates.md` or `security-gates.md` with data loss, security, availability, or severe compatibility impact.
- High: any other failed or unverified gate from either gate file. Blocking.
- Medium: a quality grade below `good` from `quality-rubric.md` that costs maintainability, on a change whose gates pass.
- Low: isolated clarity or cleanup issue. Never blocking on its own.

## Verdict

State the outcome as three separate results:

- Correctness gates: passed, failed, or unverified, naming each gate and its evidence.
- Security gates: passed, failed, or unverified, naming each gate and its evidence, when a trust boundary is in scope.
- Quality grades: `good`, `fair`, or `poor` per area with one improvement for anything below `good`.

Do not compute a total score, and do not let a good quality grade compensate for a failed gate or an unverified behavior claim.

## Finding Format

Use this shape when reporting issues:

- Area or gate, severity, and location as `path:line`.
- Problem: the faulty mechanism, named with the identifiers the code uses such as a function, field, or config key. Do not coin a label for it.
- Example: one minimal instance built from repository names and values — a call path, an input, or a message and DDL sequence. Keep it short enough to check against the code.
- Root cause: the assumption, missing contract, or interface limitation that produced the behavior, and whether the reviewed change introduced it.
- Impact: the wrong result, the consumer that receives it, and how it surfaces.
- Evidence: the decisive line, quoted or cited.
- Fix or investigation direction.

Build the example from the code under review rather than a paraphrase of the defect, and name the wrong result in the impact.

## Review Areas

- User intent and externally visible behavior.
- Correctness and invariants.
- Data structures and expected scale.
- Ownership, lifecycle, cancellation, and cleanup.
- Error handling and retry behavior.
- Concurrency and ordering.
- Compatibility and migrations.
- Tests and regression coverage.
- Security and trust boundaries.
- Observability and operator diagnosis.
- Performance evidence when performance matters.

## Avoid

- Pure style comments unless style affects maintainability or consistency.
- Reporting a quality grade as a blocker, or a failed gate as a style note.
- Broad rewrites as review suggestions unless complexity or risk justifies them.
- Findings without evidence.
- Repeating project rules without applying them to the change.
- Filling the report with low-value suggestions when no actionable issue exists.
