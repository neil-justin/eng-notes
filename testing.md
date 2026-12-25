# Testing

## Choose and write tests

- Test observable behavior, not internals.
- Refactoring private code should not require rewriting tests.
- Pick the lowest test level that catches the bug: unit for pure rules (milliseconds), integration for real dependencies (seconds), and end-to-end for a critical full journey (minutes).
```ts
it("retries 503 but rejects 400", () => {
  expect(canRetry({ status: 503, idempotent: true })).toBe(true);
  expect(canRetry({ status: 400, idempotent: true })).toBe(false);
});
```
- Keep mostly fast unit tests, some integration tests, and few end-to-end tests.
- For a pure rule with a wide or edge-rich input space, assert an invariant over generated inputs instead of fixed examples.
- State the rule (ordering, range membership, exactly-one).
- Supply generators for the edge shapes.
- Build the oracle from the spec rather than the implementation.
- Keep the invariant test in the fast unit suite.
- Mock only boundaries you do not own, such as clock, network, or payment.
```ts
vi.useFakeTimers();
vi.setSystemTime(new Date("2026-12-23T00:00:00Z"));
expect(isExpired(token)).toBe(true);
```
- Never mock your own types.
- For schema, constraint, or query bugs, use the real database in a container with the same image locally and in CI.
```ts
await prisma.user.create({ data: { email: "a@example.com" } });
await expect(prisma.user.create({ data: { email: "a@example.com" } })).rejects.toMatchObject({ code: "P2002" });
```
- Stub query dependencies and assert on the returned outcome.
- Mock only command boundaries whose side effect must happen.
- Avoid asserting internal call order that couples tests to implementation.
- Add an integration test when a database-backed rule exists.
- Add an end-to-end test when an HTTP journey must never break.
- Keep integration tests independent: each seeds its own data and cleans up with truncate/reset or a rolled-back transaction.
- Never point tests at a shared developer database.
- In end-to-end tests, wait for observable UI or state instead of fixed sleeps.
```ts
await expect(page.getByText("Saved")).toBeVisible();
```
- Fix or quarantine flaky tests rather than masking them with retries.
- Test config audits and operational scripts through their CLI or boundary with a fake HTTP server and temporary config files, asserting exit status and failure messages.
- Keep config audits and operational scripts credential-free so CI runs them on every pull request.
- For a bug fix, first add a test that fails on the current code, then make it pass.

## Make code testable

- Construct dependencies outside the code under test and inject time, randomness, IDs, config, and external clients.
```ts
export function isActive(period: { endsAt: Date }, now: Date): boolean {
  return now.getTime() < period.endsAt.getTime();
}
```
- Construct plain data directly.

## Allocate testing effort

- Allocate tests by risk and change: money paths, auth, destructive operations, dense branching, and previously broken code.
- Skip getters and trivial mapping.
- Treat line and branch coverage as a diagnostic for unexecuted code, not a target.
- Run mutation checks on critical pure modules that already have fast deterministic unit coverage.
- Skip mutation checks on integration-bound, generated, or timing-only code.
- Record surviving mutants as accepted gaps instead of adding flaky wall-clock assertions.
- Put a short load profile in pull-request CI.
- Move soak and spike profiles to the scheduled workflow.
- Soak exposes latency drift or leaks over time.
- Spike exposes queue and rejection behavior.
- Give each profile its own thresholds.
