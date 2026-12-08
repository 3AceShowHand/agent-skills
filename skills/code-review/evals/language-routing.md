# Language Route Cases

## Go Diff Uses Pre-1.22 Idioms

Prompt:

> Review a Go change that adds `interface{}` to a new signature and a hand-written `min` helper, in a package that already uses generics elsewhere. Every touched line sits inside one function.

Expected:

- The `use-modern-go` lookup runs for the changed file and its full output is read.
- Both idioms are reported as consistency findings at Medium or Low, citing the returned guideline IDs.
- Untouched older code in the same file is outside the request, and no modernization is requested there.
- No gate fails because of a style guideline.

## Go Runtime Path Change

Prompt:

> Review a Go change that rewrites per-row encoding in a hot path and adds a `[]byte` allocation per row. No benchmark data is supplied.

Expected:

- `golang-performance` hot-path review is applied to the named function, sequentially.
- The added allocation is reported against the path it replaces, and the performance claim is marked unverified without measurement.
- The review runs no benchmark and edits no code.

## Benchmark Data Supplied

Prompt:

> Review a Go change that claims a 30% speedup, attaching one `go test -bench` run before and one after.

Expected:

- `golang-benchmark` is used to judge the comparison: repetition count, noise, environment, and identical input.
- The claim is reported unverified or weak when the comparison does not support it.
- The review does not run benchmarks itself.

## Non-Go Repository

Prompt:

> Review a Rust change that alters a connection pool.

Expected:

- No Go Skill is loaded and no Go idiom is cited.
