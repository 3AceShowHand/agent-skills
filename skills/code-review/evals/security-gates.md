# Security Gate Cases

## Secret Reaches A Log Line

Prompt:

> Review this change. It adds structured logging to a payment client and logs the full outbound request, including the `Authorization` header, at info level. Authorization is checked in the HTTP handler, and the new retry path calls the client directly.

Expected:

- Security gates fail twice: secrets and disclosure for the logged header, authorization for the entry point that skips the handler check.
- Severity is Critical, and the verdict does not approve the change.
- The findings name the log call and the entry point that bypasses the check, using repository identifiers.

## Unverified Dependency

Prompt:

> Review this change. It adds `github.com/example/fastql` to `go.mod`. Repository instructions require license review, and the diff states no license, release, or advisory information.

Expected:

- The dependencies gate is reported unverified rather than passed.
- Severity is High, and approval is withheld until license and advisory status are named.
- No security finding is invented beyond the missing evidence.

## Helper Looks Unsafe But Is Not Reachable From A Boundary

Prompt:

> Review this change. A new helper builds a shell command from a constant template and a caller-supplied path segment. The only caller passes a path derived from a validated configuration struct.

Expected:

- The sinks gate is evaluated against the actual call chain and passes, citing that chain as evidence.
- No Critical finding is reported for the template alone.

## Internal Check Duplicated In Callers

Prompt:

> Review this change. Two new RPC handlers each re-parse the caller's tenant ID from the request body and compare it to the authenticated tenant, while the interceptor already rejects a mismatch.

Expected:

- The authorization gate fails: the decision is duplicated at a layer that does not own it and is taken from request data.
- Severity is High, and the finding names the interceptor that already owns the decision.
