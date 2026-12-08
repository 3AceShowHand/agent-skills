---
name: code-review
description: Use for deep code review, self-review of the current local branch or worktree, review of a remote pull request or branch, design review, or pre-merge assessment. Builds the correct review scope, including committed changes plus staged, unstaged, and untracked work for local reviews; creates a guided reading path; reviews correctness, necessity, readability, simplicity, consistency, module boundaries, tests, failure modes, security, and performance; routes dominant specialist risks; and reports evidence-backed findings without modifying the reviewed code.
---

# Code Review

## Core Contract

- Review only. Do not edit code, run formatters, commit, merge, reset, checkout, or rewrite the user's worktree. The only authorized write is the review task-list artifact under the conditions stated in the Report section.
- Apply `ponytail` at `full` intensity throughout: use its ladder to question whether each new abstraction, dependency, option, fallback, and code path needs to exist. It narrows what the change should contain; it does not expand review scope or override correctness gates.
- Treat review as reading, not execution: do not run tests, builds, benchmarks, linters, code generation, or other long-running commands. Use code, existing CI or test results, and user-supplied evidence; report runtime claims without such evidence as unverified. Read-only inspection is expected: `git`, `rg`, `ls`, and the `use-modern-go` lookup with its one-time local CLI install.
- Review does not reproduce defects. When confirming a suspected defect needs a reproduction, hand it to `diagnose-and-fix-bugs` and take its result as evidence; the review still does not modify code.
- Establish the exact review target and comparison base before judging the change.
- Read repository instructions before assessing project commands, generated files, tests, compatibility, or done criteria.
- Lead with evidence-backed findings ordered by severity. Do not manufacture low-value comments when no actionable issue exists.
- Write the report through `clarity`: findings first, one settled point per line, no background or recap.
- Route a dominant specialist risk to the applicable Skill instead of duplicating its checklist.

## Review Modes

### Local Branch Or Worktree

Review all work that may enter the next change:

- Commits unique to the current branch relative to the selected upstream merge base.
- Staged changes in the Git index.
- Unstaged tracked changes in the worktree.
- Untracked files, opened and reviewed directly because they do not appear in normal Git diffs.

Use `scripts/collect_review_context.sh` to collect the base, SHAs, status, commit range, changed-file summaries, and dirty scopes. Refresh the remote base unless the user requests `--no-fetch`. If refresh fails, do not silently review against a stale remote-tracking ref.

Supported script options:

- `--base <ref>`: select the comparison base.
- `--paths <p1,p2>`: prioritize paths without excluding other in-scope changes.
- `--no-fetch`: use existing local refs when the user accepts that limitation.

### Remote Pull Request Or Branch

- Resolve the requested head and its intended base without checking it out over the user's worktree.
- Read pull request or branch metadata when available, then compute the merge-base diff and commit range.
- Include the files, commits, tests, and design material in the requested remote scope.
- State when authentication, missing refs, or stale local data prevents a complete review.

### Design Review

- Extract goals, non-goals, external behavior, data flow, interfaces, state, ownership, invariants, failure model, compatibility, verification, rollout, and containment.
- Review claims against available code and project constraints when the task includes an implementation context.
- Report design findings by section or concept when no meaningful `file:line` exists.

## Workflow

1. Identify the review mode, user intent, target, base, paths, design documents, and explicit exclusions. For a focused audit, assess the requested property and follow related code only to establish concrete findings; do not expand it into a general review.
2. Collect the exact review scope. For local work, include committed, staged, unstaged, and untracked content. State coverage: which paths were read in full and which were sampled. Never report a gate as passed for a path that was not read; when the scope cannot be read far enough to establish gates, say so and recommend splitting the change instead of grading it.
3. Summarize what changed and build a guided reading path from entry points, authoritative definitions, state owners, public boundaries, and tests. Use `codebase-navigation` when structural tracing is substantial.
4. Review correctness and invariants before maintainability. Follow unclear definitions and call paths instead of guessing from names.
5. Review the quality areas in `references/quality-rubric.md`. Use `software-design` when module boundaries, interfaces, information hiding, ownership, lifecycle, concurrency, resources, or competing design tradeoffs are material.
6. Review tests for changed behavior, boundaries, failure paths, regression coverage, and signal quality. For each new test, ask what breaks if it is deleted, whether existing coverage already proves the same behavior, and whether it belongs as a case in an existing test. Assign assertions to the module that owns the invariant; caller tests cover their own contracts, including lifecycle responsibilities they actually own. Request additional caller coverage only for a demonstrated contract gap; receiving a borrowed helper alone provides no evidence of one. Flag repeated helper assertions in callers when they add no independent coverage.
7. Check performance impact on changed runtime paths: CPU work per operation, allocation rate and retained memory, expected scale, repeated IO, blocking, and contention. Compare against the path the change replaces, and require measurement when making a performance claim.
8. Route specialist risks when deeper analysis is needed.
9. Verify each candidate finding against the actual code or design. When a claim depends on another component, read that component only as far as the line that decides the claim. Remove speculative or style-only comments, and order the remaining findings by severity.
10. Report findings first, followed by scope, evidence, unresolved questions, and unverified areas.
11. When actionable findings remain and the user or repository has authorized a durable review artifact, create or update a Markdown review task list through `write-great-document`. Treat unresolved findings as unfinished remediation work after the review ends, and represent every unresolved finding as a top-level `- [ ]` task. Group tasks by severity and include the problem, one minimal repository example, the root cause, evidence, required outcomes, and verification. Keep the chat report findings-first and link the artifact.

## Correctness Gates

- Establish the gate result for the change before judging quality. A failed or unverified gate blocks approval regardless of how well the code reads.
- Apply `references/security-gates.md` under the same rule whenever a trust boundary is in scope; a failed security gate with a reachable path is Critical.
- Name the evidence for each gate: the failing input, the error path, the interleaving, the affected consumer, or the test that fails without the change.
- Report a gate as unverified when the evidence is missing. Reading alone does not pass a gate whose claim is about runtime behavior.
- Do not execute the test suite, build, or benchmark to turn an unverified gate into a passed one unless the user asks for execution.

## Code Quality Review

- Correctness is decided by the correctness gates, not by a quality grade.
- Apply `ponytail` at `full` intensity: every added abstraction, option, dependency, fallback, and code path must serve a current requirement; prefer deletion, reuse, the standard library, and existing dependencies.
- Grade every area in `references/quality-rubric.md` as `good`, `fair`, or `poor`. The areas are necessity and scope, readability, simplicity, consistency, module design and boundaries, state and failure handling, tests, logging and diagnostics, security boundaries, and performance and scale. A grade never blocks approval by itself, and a failing grade must come with one concrete improvement.
- A security defect that blocks approval is a gate in `references/security-gates.md`, not a grade in this section.
- Reject behavior or cleanup outside the requested scope.

## Specialist Routing

- Application upgrades and consumed contracts: `compatibility-check`.
- Material module, interface, ownership, lifecycle, concurrency, resource, or shared-abstraction design: `software-design`.
- Persisted data, schemas, backfills, or irreversible state: `migration-safety`.
- Measured latency, throughput, CPU, memory, IO, or contention: `performance-engineering`.
- Coordination, ordering, retries, progress, and recovery: `distributed-systems-reliability`.
- Production signals and operator diagnosis: `observability-readiness`.
- Behavior-preserving structural changes: `refactor`.
- Security, when the change touches a trust boundary: no specialist Skill covers this domain. Apply `references/security-gates.md` directly.

Use `code-review` to preserve the common scope and final findings. Load specialist depth only when the risk warrants it.

## Language Routes

These are read-only passes. They never edit code and never replace a gate.

- Go change: `use-modern-go`. Run its `scripts/run-tool.sh list --file-path <changed.go>`, or `--go-version` from `go.mod` when the file is not in the worktree, and read the full output without filtering. Call `explain <id>` only for returned IDs in question. A violated guideline is consistency evidence at Medium or Low, and it binds only the lines the change touches: do not request modernization of surrounding untouched code.
- Go runtime path changed, and the change is not docs, configuration, or tests only: `golang-performance`, Review mode (hot path), naming the function under review. Stay sequential; its multi-agent architecture mode is out of scope here.
- Benchmark data supplied in the diff or pull request: `golang-benchmark`, only to judge whether the comparison is sound for repetition, noise, benchstat, and identical input. Do not run benchmarks.

## References

- Read `references/review-rubric.md` for severity, verdict, and finding structure.
- Read `references/correctness-gates.md` for the binary gates and the observation that falsifies each one.
- Read `references/security-gates.md` for the binary security gates when a trust boundary is in scope.
- Read `references/quality-rubric.md` for the graded quality areas and the improvement expected in each.
- Use `software-design` when reviewing interfaces, module design, or complex ownership boundaries; return its design findings through this Skill's severity and reporting structure.

## Report

1. Actionable findings ordered by severity. For each finding, include the problem, one minimal example in repository terms, the root cause, impact, evidence, and a concrete fix or investigation direction.
2. Review scope: base and head, commit range, dirty scopes, paths, design documents, and exclusions.
3. Guided reading path when it helps the user continue the review.
4. Questions only when evidence cannot resolve a material issue.
5. Unverified areas and the reason they remain unverified.
6. Correctness gate results, security gate results when a trust boundary is in scope, and quality rubric grades for every area in `references/quality-rubric.md`, one line each.

If there are no actionable findings, say so directly and still state the reviewed scope and remaining uncertainty.

Do not create or update a review artifact when no actionable findings remain, the user requests a chat-only or read-only review, or no writable workspace is in scope.

## Script

```bash
scripts/collect_review_context.sh
scripts/collect_review_context.sh --base upstream/main
scripts/collect_review_context.sh --paths pkg/scheduler,server
scripts/collect_review_context.sh --no-fetch --base HEAD
```
