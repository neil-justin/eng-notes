# API design

## Model resources and URLs

- Name URLs after resources and put the action in the HTTP method: plural collection paths, item paths with an opaque ID, and filters in the query string.
```ts
app.get("/orders/:id", async (req, res) => res.json(await prisma.order.findUniqueOrThrow({ where: { id: req.params.id } })));
```
- Nest child resources at most one level and only when the child cannot exist without the parent; use a flat collection with a filter when the child is independently addressable.
- Turn non-CRUD operations into noun sub-resources such as `POST /orders/:id/cancellation`; never let `GET` change state.
- Use opaque surrogate IDs in URLs; do not expose emails or usernames that can change.

## Version, validate, and publish contracts

- Put breaking changes under a new path version with its own OpenAPI document, and validate request bodies with a schema before the handler.
```ts
const CreatePayment = z.object({ amountCents: z.number().int().positive(), currency: z.literal("USD") });
const parsed = CreatePayment.safeParse(req.body);
if (!parsed.success) return res.status(400).json({ code: "invalid_request" });
```
- Generate the API description from route and DTO declarations; annotate request and response schemas and statuses, or the generated contract is weaker than the API.
- Serve one OpenAPI JSON file per version as the contract; keep interactive explorers out of production.
```ts
const openapiV2 = JSON.parse(readFileSync(new URL("./openapi.v2.json", import.meta.url), "utf8"));
app.get("/openapi/v2.json", (_req, res) => res.json(openapiV2));
```
- Test the generated contract in CI for paths, statuses, and schemas; hand-written contract docs drift.
```ts
const { body } = await request(app).get("/openapi/v2.json");
expect(body.paths["/payments"].post.responses).toHaveProperty("201");
```
- Keep a committed OpenAPI baseline and run a breaking-change diff against the current document on every pull request; update the baseline deliberately when a versioned change is accepted.
```yaml
- run: oasdiff breaking baseline.json current.json --fail-on ERR
```

## Idempotent mutations

- Require `Idempotency-Key` on retryable writes; replay the stored response for the same body hash and return `409` for a different body.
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
- When the client can name the resource, accept a client-supplied unique ID through `PUT` and let a unique constraint make retries idempotent instead of adding an idempotency store.

## Return precise HTTP outcomes

- Return `201` with a `Location` header when a request creates a resource, and `204` with no body when a delete succeeds.
```ts
const order = await prisma.order.create({ data: parsed.data });
res.status(201).location(`/orders/${order.id}`).json(order);
```
- Keep GET and HEAD read-only; use PUT to replace a whole resource, PATCH for a partial update, and DELETE for removal.
- Use `ETag` and `If-None-Match` to answer unchanged reads with `304`, and keep authenticated responses `private` or `no-store`.
```ts
if (req.header("If-None-Match") === `"${order.version}"`) return res.status(304).end();
res.set("ETag", `"${order.version}"`).json(order);
```
- Return `429` when a caller exceeds its rate limit and `503` when the service has no capacity; add `Retry-After` in seconds so a client can wait instead of retrying immediately.
```http
HTTP/1.1 429 Too Many Requests
Retry-After: 30
```

## Paginate and map errors

- Sort by a unique tiebreaker, cap `limit`, and use cursor pagination with `take: limit + 1`.
```ts
const limit = Math.min(Number(req.query.limit ?? 50), 100);
const cursor = req.query.cursor ? { cursor: { id: String(req.query.cursor) }, skip: 1 } : {};
const rows = await prisma.payment.findMany({ take: limit + 1, orderBy: { id: "asc" }, ...cursor });
const nextCursor = rows.length > limit ? rows[limit - 1].id : null;
```
- Let database constraints and conditional updates arbitrate concurrent claims; map constraint violations to `409`.
```ts
if (error instanceof Prisma.PrismaClientKnownRequestError && error.code === "P2002")
  return res.status(409).json({ code: "conflict", requestId: res.locals.requestId });
```
- Return one error body shape with a stable machine-readable code; never leak stack traces or raw database errors.
```ts
return res.status(500).json({ code: "internal_error", requestId: res.locals.requestId });
```
