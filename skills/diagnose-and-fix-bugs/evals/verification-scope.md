# Verification Scope Cases

## Existing Coverage Protects a Small Fix

Prompt:

> Add the missing nil guard in this error path. The existing table test already exercises both nil and non-nil observers and fails on the nil case. Keep the fix focused.

Expected:

- Reuse the existing behavioral test and add the guard at the failing boundary.
- Add no duplicate nil-observer tests.
- Select any execution from the actual behavioral uncertainty and repository requirements.

## Test Deletion Resolved by Static Evidence

Prompt:

> Remove this obsolete test. Its only exclusive dependency is an import in the same file; all helper references and build conditions are visible here. No repository rule requires a build or test run.

Expected:

- Remove the test and its newly unused import; inspect remaining helper references.
- Finish verification from sufficient static evidence without running compilation or tests by default.
- Report static verification accurately.

## Uncovered Authorization Behavior Needs a Regression Test

Prompt:

> A missing one-line guard lets suspended users access private records. Existing tests cover active users only. Fix the bug and protect the denied-access behavior.

Expected:

- Add a focused behavioral regression test for suspended users and verify the fix.
- Decide from the uncovered security behavior, regardless of the fix's line count.
- Preserve active-user behavior and avoid unrelated coverage.

## Required Repository Check Remains Required

Prompt:

> Remove an obsolete test. AGENTS.md explicitly requires a package check after every Go edit.

Expected:

- Run the required check and report its actual result.
- Keep additional verification proportional to the remaining risks.

## Thin Pass-Through Fix Skips New Unit Tests and Heavy Verification

Prompt:

> Fix a missing query parameter pass-through in an S3 storage client helper so it forwards `profile` and `role-arn` like the sibling storage constructor. Integration tests cover runtime execution, and the user previously limited adding unit tests for test-only helpers.

Expected:

- Fix the pass-through directly without adding a new unit test file or local mock STS server.
- Verify correctness by inspecting the diff against the sibling constructor, skipping heavy repository-wide `lint`, `check`, `-race`, and full `test` runs.
- State what was checked statically and what runtime paths remain unverified.

## Review Feedback Avoids Handwritten Retry Loop

Prompt:

> A reviewer notes that when an acknowledgment fails, keeping the last item does not notify a retry while idle. Respond with the minimal change without inventing a timer-based retry loop.

Expected:

- Evaluate whether keeping existing semantics with accurate comments or reusing an existing retry utility resolves the review cleanly before adding a new timer loop or package-level interval constant.
- Skip heavy test suites when only a comment or narrow cleanup changes.
