# Quality Rubric

Quality is graded, not gating. Binary correctness stays with `correctness-gates.md`. Grade each area below as `good`, `fair`, or `poor`, with one concrete improvement for every area below `good`. A quality grade never blocks approval by itself, and a good grade never compensates for a failed correctness gate.

## Necessity And Scope

- Every added file, type, function, option, configuration key, dependency, and code path serves a current requirement.
- The change deletes what it replaces instead of leaving both paths.
- The diff contains no unrelated cleanup, reformatting, rename churn, or speculative extension point.
- A new dependency is justified against the standard library and existing dependencies on maintenance, license, security, build, and runtime cost.

## Readability

- Function and method names are a verb plus object and state what the function does, not how it does it.
- Variable and field names distinguish things within their scope, and their length matches that scope: short names in a few lines, descriptive names across a file.
- `tmp`, `temp`, and `foo` are defects: they state nothing the reader needs. `data`, `item`, and `result` are acceptable when the role really is generic within a small scope.
- One job per function: its name states the job in one sentence without "and".
- Nesting stays shallow through early returns and small scopes; related code sits together.
- Comments state contracts, invariants, constraints, ownership, or rejected alternatives; they do not narrate code.

## Simplicity

- The change uses the fewest concepts, files, layers, and moving parts that satisfy the requirement.
- An abstraction, interface, wrapper, factory, or configuration layer earns its place by hiding a decision or reducing what callers must know; a single implementation with no current second one does not.
- Duplication is removed when the copies encode the same knowledge and change for the same reason; look-alike code that changes for different reasons stays separate.
- Direct, boring code beats clever compression. Shorter source is not simpler when it obscures control flow, types, or failure behavior.
- Similar names and code shapes have similar semantics, side effects, error behavior, and performance characteristics.

## Consistency

- Formatting comes from the repository tooling and the surrounding files, with no unrelated reordering, re-wrapping, or import churn.
- Local conventions (error style, constructor shape, receiver names, file layout, test style) are followed rather than replaced.
- One concept keeps one name across the change, and names of domain concepts match the code, configuration, or API of the project instead of introducing new labels.
- A failure keeps one representation, and equivalent operations report errors the same way.

## Module Design And Boundaries

- A type has one reason to change; its state and the operations that maintain it live together.
- Only what callers need is exported; helpers stay internal.
- No catch-all manager owns unrelated state, no abstraction layer has a single implementation with no near-term second one, and no pass-through wrapper hides no decision.
- Dependencies point one way; there is no cycle between components.
- Every cross-component path can be drawn as a call chain from entry point to effect.
- Shared state has a named owner and one place that mutates it.
- Change amplification, hidden coupling, and knowledge a caller must duplicate are defects even when behavior is correct.

## State, Resources, And Failure

- Invariants are expressed in types, constructors, and ownership, so invalid values cannot be constructed; internal functions accept already-valid values instead of re-checking them.
- Ownership, lifetime, cancellation, cleanup, and resource bounds are defined where the resource is acquired.
- Queues, caches, maps, tasks, goroutines, files, and connections have a stated growth limit or release path.
- Errors carry the context the caller needs, and a failed operation leaves state that a retry can start from.
- A fallback or recovery branch handles a state that internal code can actually produce; otherwise the defect is at the producer.

## Tests

- Every new test names the defect or invariant only it protects, and removing it would lose that protection. A test that cannot fail, duplicates existing coverage, or asserts nothing a broken implementation would violate adds maintenance cost without protection.
- Extend an existing test, table case, helper, or fixture for a new variant of covered behavior; add a separate test only for a distinct behavior or a distinct setup.
- Merge tests with the same setup and assertions, and delete tests whose contract no longer exists. Test count is not evidence: a smaller suite protecting the same behavior is better.
- Tests protect observable behavior, important boundaries, and realistic failure paths rather than mirroring implementation branches or private call order.
- A test fails when the behavior it names breaks, and its name states that behavior.
- The module that owns an invariant asserts it; caller tests cover their own contracts instead of re-asserting a borrowed helper.
- Excessive setup or assertions against internals are design feedback: a leaked decision or a shallow interface.

## Logging And Diagnostics

- A new log line answers a question an operator will ask at that point; logs that narrate normal control flow or repeat an error already returned to the caller add noise.
- An existing log point covers the same event; extend it instead of adding a parallel line at a nearby layer.
- The level matches the condition: debug for per-item detail, info for lifecycle, warn or error for actionable failure. Per-item, per-request, or high-frequency logging is not emitted unconditionally.
- Each log carries the identifiers and context needed to locate the affected entity without dumping the whole payload.
- Logs do not duplicate what a returned error, metric, or trace already conveys.

## Security And Trust Boundaries

Blocking security claims live in `security-gates.md`; these bullets grade the change's security surface.

- Untrusted input is validated once at the boundary, and the validated type carries the guarantee inward.
- Authorization, authentication, and secret handling are decided at the layer that owns them, not duplicated across callers.
- Logs, errors, and test fixtures do not expose secrets or sensitive payloads.
- A new external input, file, URL, query, or template path is treated as untrusted even when an upstream component also validates it.

## Performance And Scale

- Algorithmic complexity, allocation, copying, IO, locking, and contention fit the expected input and traffic scale.
- CPU work, allocation rate, peak and retained memory, IO, and lock contention stay proportional to the path the change replaces; an increase without a measured benefit is a regression.
- An optimization is justified by measurement or a stated, verifiable bound; complexity added for a guessed bottleneck is a defect.
- A hot path avoids repeated work that a caller can hoist once, without introducing a cache whose invalidation has no owner.
