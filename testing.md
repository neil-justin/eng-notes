# Testing

## Choose and write tests

- Test observable behavior, not internals; refactoring private code should not require rewriting tests.
- Pick the lowest test level that catches the bug: unit for pure rules (milliseconds), integration for real dependencies (seconds), and end-to-end for a critical full journey (minutes). Keep mostly fast unit tests, some integration tests, and few end-to-end tests.
```ts
it("retries 503 but rejects 400", () => {
  expect(canRetry({ status: 503, idempotent: true })).toBe(true);
  expect(canRetry({ status: 429, idempotent: true })).toBe(true);
  expect(canRetry({ status: 400, idempotent: true })).toBe(false);
  expect(canRetry({ status: 500, idempotent: false })).toBe(false);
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
await expect(prisma.user.create({ data: { email: "a@example.com" } }))
  .rejects.toMatchObject({ code: "P2002" });
```
- Add an integration test when a database-backed rule exists; add an end-to-end test when an HTTP journey must never break.
- For a bug fix, first add a test that fails on the current code, then make it pass.
```ts
const res = await request(app).post("/orders").send({ sku: "sku-1", quantity: 1 });
expect(res.status).toBe(201);
expect(res.body).toHaveProperty("id");
```
