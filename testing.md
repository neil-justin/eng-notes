# Testing

## Choose and write tests

- Test observable behavior, not internals; refactoring private code should not require rewriting tests.
- Pick the lowest test level that catches the bug: unit for pure rules (milliseconds), integration for real dependencies (seconds), and end-to-end for a critical full journey (minutes). Keep mostly fast unit tests, some integration tests, and few end-to-end tests.
- For a pure rule with a wide or edge-rich input space, assert an invariant over generated inputs instead of fixed examples; state the rule (ordering, range membership, exactly-one), supply generators for the edge shapes, and build the oracle from the spec rather than the implementation. Keep it in the fast unit suite.
```ts
it("retries 503 but rejects 400", () => {
  expect(canRetry({ status: 503, idempotent: true })).toBe(true);
  expect(canRetry({ status: 400, idempotent: true })).toBe(false);
});
```
- Mock only boundaries you do not own, such as clock, network, or payment; never mock your own types.
```ts
vi.useFakeTimers();
vi.setSystemTime(new Date("2026-12-23T00:00:00Z"));
expect(isExpired(token)).toBe(true);
```
- For schema, constraint, or query bugs, use the real database in a container with the same image locally and in CI.
```ts
await prisma.user.create({ data: { email: "a@example.com" } });
await expect(prisma.user.create({ data: { email: "a@example.com" } })).rejects.toMatchObject({ code: "P2002" });
```
- Stub query dependencies and assert on the returned outcome; mock only command boundaries whose side effect must happen, and avoid asserting internal call order that couples tests to implementation.
- Add an integration test when a database-backed rule exists; add an end-to-end test when an HTTP journey must never break.
- Keep integration tests independent: each seeds its own data and cleans up with truncate/reset or a rolled-back transaction; never point tests at a shared developer database.
- In end-to-end tests, wait for observable UI or state instead of fixed sleeps, and fix or quarantine flaky tests rather than masking them with retries.
```ts
await expect(page.getByText("Saved")).toBeVisible();
```
- Test config audits and operational scripts through their CLI or boundary with a fake HTTP server and temporary config files, asserting exit status and failure messages; keep them credential-free so CI runs them on every pull request.
- For a bug fix, first add a test that fails on the current code, then make it pass.

## Make code testable

- Construct dependencies outside the code under test and inject time, randomness, IDs, config, and external clients; construct plain data directly.
```ts
export function isActive(period: { endsAt: Date }, now: Date): boolean {
  return now.getTime() < period.endsAt.getTime();
}
```

## Allocate testing effort

- Allocate tests by risk and change: money paths, auth, destructive operations, dense branching, and previously broken code; skip getters and trivial mapping.
- Treat line and branch coverage as a diagnostic for unexecuted code, not a target; run mutation checks on critical pure modules that already have fast deterministic unit coverage, and skip integration-bound, generated, or timing-only code. Record surviving mutants as accepted gaps instead of adding flaky wall-clock assertions.
- Put a short load profile in pull-request CI and move soak and spike profiles to the scheduled workflow: soak exposes latency drift or leaks over time, spike exposes queue and rejection behavior; give each profile its own thresholds.
