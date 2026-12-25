# Testing

## Choose and write tests

- Test observable behavior, not internals; refactoring private code should not require rewriting tests.
- Pick the lowest level that catches the bug: unit for pure rules, integration for real dependencies, end-to-end for a critical journey.
- Keep mostly unit tests, some integration, few e2e.
```ts
it("retries 503 but rejects 400", () => {
  expect(canRetry({ status: 503, idempotent: true })).toBe(true);
  expect(canRetry({ status: 400, idempotent: true })).toBe(false);
});
```
- For a pure rule with a wide edge-rich input space, assert an invariant over generated inputs built from the spec.
- Mock only boundaries you do not own, such as clock, network, or payment.
- Never mock your own types.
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
- Stub query dependencies and assert the returned outcome, not internal call order.
- Keep integration tests independent with their own seeded data and cleanup; never use a shared developer database.
- In end-to-end tests, wait for observable UI or state instead of fixed sleeps.
```ts
await expect(page.getByText("Saved")).toBeVisible();
```
- Fix or quarantine flaky tests; retries mask them.
- For a bug fix, first add a test that fails on the current code.

## Make code testable

- Inject time, randomness, IDs, config, and external clients; construct plain data directly.
```ts
export function isActive(period: { endsAt: Date }, now: Date): boolean {
  return now.getTime() < period.endsAt.getTime();
}
```

## Allocate testing effort

- Allocate tests by risk and change: money paths, auth, destructive operations, dense branching, previously broken code.
- Skip getters and trivial mapping; treat coverage as a diagnostic, not a target.
- Run mutation checks on critical pure modules with fast deterministic coverage.
- Put a short load profile in pull-request CI; move soak and spike profiles to the scheduled workflow with their own thresholds.
