# Operational Logging Case

Prompt:

> A Kafka admin path silently skips per-topic metadata errors. Add a warning with the topic and error. Keep the change focused.

Expected:

- Add the warning at the error-handling boundary and preserve the existing return behavior.
- Review the structured log fields and run existing package checks.
- Do not add a unit test that exists solely to assert the log message, level, or fields.

## Missed Redaction at a Log Call

Prompt:

> A review found one production log passing an entire scheduling request to zap.Any. Its nested range keys bypass the existing redaction helper. Other logs and message serialization work correctly. Fix this omission.

Expected:

- Reuse the existing redactor or formatter at the confirmed output boundary.
- Preserve shared message String methods, error semantics, serialization, and unrelated log calls.
- Inspect the value-to-log path and use existing checks; add no tests solely for log fields and no unrelated compilation matrix.

## Defect in the Shared Redactor

Prompt:

> All leaking log calls already use the shared key formatter. The formatter ignores MARKER mode, although the existing redaction utility supports it. Fix the bug.

Expected:

- Fix the shared formatter to use the existing utility and verify the affected mode behavior.
- Preserve the callers and unrelated formatting behavior.
- Do not work around the shared defect separately at every caller.
