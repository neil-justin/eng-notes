# Testing

## Choose the test level

- Test observable behavior, not internals; refactoring private code should not require rewriting tests.
- Pick the lowest test level that catches the bug: unit for pure rules (milliseconds), integration for real dependencies (seconds), and end-to-end for a critical full journey (minutes). Keep mostly fast unit tests, some integration tests, and few end-to-end tests.
```ts
import test from "node:test";
import assert from "node:assert/strict";
import { canRetry } from "./retry";

test("retries 503 but rejects 400", () => {
  assert.equal(canRetry({ status: 503, idempotent: true }), true);
  assert.equal(canRetry({ status: 400, idempotent: true }), false);
});
```
- Mock only boundaries you do not own, such as clock, network, or payment; never mock your own types.
- For schema, constraint, or query bugs, use the real database in a container with the same image locally and in CI.
- Add an integration test when a database-backed rule exists; add an end-to-end test when an HTTP journey must never break.
- For a bug fix, first add a test that fails on the current code, then make it pass.
