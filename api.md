# API design

## Model resources and URLs

- Name URLs after resources: plural collections, opaque IDs, filters in the query string.
- Put the action in the HTTP method.
```ts
app.get("/orders/:id", async (req, res) => res.json(await prisma.order.findUniqueOrThrow({ where: { id: req.params.id } })));
```
- Nest child resources at most one level and only when the child cannot exist without the parent.
- Use a flat collection with a filter when the child is independently addressable.
- Turn non-CRUD operations into noun sub-resources.
- Never let `GET` change state.
- Use opaque surrogate IDs; do not expose emails or usernames that can change.

## Version, validate, and publish contracts

- Put breaking changes under a new path version with its own OpenAPI document.
- Validate request bodies with a schema before the handler.
```ts
const CreatePayment = z.object({ amountCents: z.number().int().positive(), currency: z.literal("USD") });
const parsed = CreatePayment.safeParse(req.body);
if (!parsed.success) return res.status(400).json({ code: "invalid_request" });
```
- Generate the API description from route and DTO declarations, annotating schemas and statuses.
- Keep interactive explorers out of production.
- Test the generated contract in CI and diff it against a committed breaking-change baseline.
```ts
const { body } = await request(app).get("/openapi/v2.json");
expect(body.paths["/payments"].post.responses).toHaveProperty("201");
```
```yaml
- run: oasdiff breaking baseline.json current.json --fail-on ERR
```

## Idempotent mutations

- Require `Idempotency-Key` on retryable writes.
- Replay the stored response for the same body hash and return `409` for a different body.
```ts
const prior = await prisma.idempotencyKey.findUnique({ where: { key: req.header("Idempotency-Key")! } });
if (prior?.bodyHash === bodyHash) return res.status(prior.status).json(prior.response);
if (prior) return res.status(409).json({ code: "idempotency_conflict" });
```
- Test the replay and conflict paths as well as the first response.
```ts
const first = await request(app).post("/payments").set("Idempotency-Key", "k1").send({ amountCents: 4200 });
const replay = await request(app).post("/payments").set("Idempotency-Key", "k1").send({ amountCents: 4200 });
const conflict = await request(app).post("/payments").set("Idempotency-Key", "k1").send({ amountCents: 1 });
expect([first.status, replay.status, conflict.status]).toEqual([201, 201, 409]);
```
- When the client can name the resource, accept a client-supplied unique ID through `PUT` instead of adding an idempotency store.

## Return precise HTTP outcomes

- Answer unchanged reads with `ETag` and `304`.
```ts
if (req.header("If-None-Match") === `"${order.version}"`) return res.status(304).end();
res.set("ETag", `"${order.version}"`).json(order);
```
- Keep authenticated responses `private` or `no-store`; never leak stack traces or raw database errors.
- Return `429` for rate limits and `503` for no capacity, with `Retry-After` in seconds.
```http
HTTP/1.1 429 Too Many Requests
Retry-After: 30
```

## Paginate and map errors

- Sort by a unique tiebreaker, cap `limit`, and use cursor pagination.
```ts
const limit = Math.min(Number(req.query.limit ?? 50), 100);
const cursor = req.query.cursor ? { cursor: { id: String(req.query.cursor) }, skip: 1 } : {};
const rows = await prisma.payment.findMany({ take: limit + 1, orderBy: { id: "asc" }, ...cursor });
const nextCursor = rows.length > limit ? rows[limit - 1].id : null;
```
- Let database constraints and conditional updates arbitrate concurrent claims, and map violations to `409`.
```ts
if (error instanceof Prisma.PrismaClientKnownRequestError && error.code === "P2002")
  return res.status(409).json({ code: "conflict", requestId: res.locals.requestId });
```
- Return one error body shape with a stable machine-readable code.
```ts
return res.status(500).json({ code: "internal_error", requestId: res.locals.requestId });
```

## Handle payments

- Keep card and wallet data out of the API and clients; send the user to a provider-hosted checkout page.
- Store and compute money in integer minor units with a fixed currency; derive the charge amount on the server and never accept it from the client.
- Build checkout return URLs from allowlisted server configuration plus the server record id; reject relative URLs and localhost outside local development.
- Confirm payment from provider state and verify the paid amount and provider reference; a successful redirect or query parameter is not proof.
- Forward the client `Idempotency-Key` to the provider and store a per-operation key for refunds so retries do not duplicate money movement.
- Restrict refunds to an authorized role and cap the cumulative refund total at the captured amount under a transaction or lock.
