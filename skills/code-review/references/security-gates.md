# Security Gates

Load these gates when the change touches request handling, authorization, path, URL or command construction, configuration parsing, secrets, a dependency manifest, or a new external input. Security is binary like correctness: a gate either passes with a named attacker path or it fails or stays unverified. A failed security gate with a reachable path is Critical.

## Trust boundaries

- Every input that crosses a boundary is named: HTTP or gRPC request, CLI flag, environment variable, configuration file, queue or IPC message, file path, upstream response.
- Validation happens once at the boundary, and the validated type carries the guarantee inward; internal functions accept already-valid input instead of re-checking it.
- Falsified by naming an internal function that accepts an unvalidated boundary value, or a second validation copy that can drift from the first.

## Authorization

- The layer that owns the resource decides access; callers do not duplicate the decision or pre-empt it with their own check.
- Every new entry point enforces the check or is provably unreachable without it.
- The decision is taken from the authenticated identity, never from caller-supplied fields.
- Falsified by naming an entry point whose access decision is missing, duplicated, or derived from request data.

## Sinks

- No untrusted value reaches a sink without the sink's own protection: SQL or DDL, shell command, path join, URL fetch, template, deserialization, log format, redirect target.
- Falsified by tracing one boundary value to one sink.

## Secrets and disclosure

- Tokens, keys, passwords, and connection strings do not appear in logs, returned errors, test fixtures, flags, or metric labels.
- An error returned to an untrusted caller discloses no filesystem path, version, internal hostname, or stack detail.
- Falsified by pointing at the line that emits the value.

## Crypto and dangerous switches

- No homegrown primitive, no new algorithm, and no secret compared with `==` where the repository already has a constant-time compare.
- Verification is not disabled (`InsecureSkipVerify`, `--insecure`, mode `0777`, world-writable path, plaintext transport) unless the change states why the exposure is acceptable.
- Falsified by naming the switch and the scope it exposes.

## Dependencies

- A new or upgraded dependency names its module, last release, license, and advisory status; a missing name leaves this gate unverified.
- Falsified by naming an advisory or a license that the repository policy forbids.

## Evidence

- A claim that an input cannot reach a sink is backed by the call chain, not by reading one function. A claim that a boundary check is unnecessary is backed by the caller that already enforced it.
- Missing evidence marks the gate unverified, which counts as not passed.
