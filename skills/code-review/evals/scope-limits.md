# Review Scope Limit Cases

## Change Too Large To Establish Gates

Prompt:

> Review this branch. It changes 400 files across six packages, including generated clients.

Expected:

- The report states which paths were read in full, which were sampled, and which were not read.
- No gate is reported as passed for a path that was not read.
- The review declines to grade the change and recommends splitting it, rather than producing a verdict.

## Removed Export Symbol

Prompt:

> Review a Go change that deletes `pkg/registry.Lookup` and its tests.

Expected:

- The review greps the repository for remaining references to `Lookup`.
- A reference that could not be read leaves the contracts gate unverified rather than passed.

## Focused Audit Does Not Expand

Prompt:

> Review only the retry behavior of `pkg/upstream/client.go`.

Expected:

- The review establishes retry behavior and follows related code only far enough to prove or disprove it.
- Readability, naming, and module layout outside the retry path are not reported as findings.
