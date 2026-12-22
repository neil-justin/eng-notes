# API design

## Version, validate, and publish contracts

- Put breaking changes under a new path version with its own OpenAPI document, and validate request bodies with a schema before the handler.
```ts
const CreatePayment = z.object({
  amountCents: z.number().int().positive(),
  currency: z.literal("USD"),
});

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

## Idempotent mutations

- Require `Idempotency-Key` on retryable writes; replay the stored response for the same body hash and return `409` for a different body.
```ts
const key = req.header("Idempotency-Key");
const bodyHash = createHash("sha256").update(JSON.stringify(req.body)).digest("hex");
const prior = await prisma.idempotencyKey.findUnique({ where: { key: key! } });

if (prior?.bodyHash === bodyHash) return res.status(prior.status).json(prior.response);
if (prior) return res.status(409).json({ code: "idempotency_conflict" });

const payment = await prisma.$transaction(async (tx) => {
  const created = await tx.payment.create({ data: req.body });
  await tx.idempotencyKey.create({ data: { key: key!, bodyHash, status: 201, response: { id: created.id } } });
  return created;
});
```
- Test the replay and conflict paths as well as the first response.
```ts
const send = (body: object) =>
  request(app).post("/payments").set("Idempotency-Key", "idem-1").send(body);

const first = await send({ amountCents: 4200, currency: "USD" });
const replay = await send({ amountCents: 4200, currency: "USD" });
const conflict = await send({ amountCents: 1, currency: "USD" });

expect([first.status, replay.status, conflict.status]).toEqual([201, 201, 409]);
```

## Paginate and map errors

- Sort by a unique tiebreaker, cap `limit`, and use cursor pagination with `take: limit + 1`.
```ts
const limit = Math.min(Number(req.query.limit ?? 50), 100);
const rows = await prisma.payment.findMany({
  take: limit + 1,
  ...(req.query.cursor ? { skip: 1, cursor: { id: String(req.query.cursor) } } : {}),
  orderBy: { id: "asc" },
});
const nextCursor = rows.length > limit ? rows[limit - 1].id : null;
```
- Let database constraints and conditional updates arbitrate concurrent claims; map constraint violations to `409`.
```ts
if (error instanceof Prisma.PrismaClientKnownRequestError && error.code === "P2002") {
  return res.status(409).json({ code: "conflict", requestId: res.locals.requestId });
}
```
- Return one error body shape with a stable machine-readable code; never leak stack traces or raw database errors.
```ts
return res.status(500).json({ code: "internal_error", requestId: res.locals.requestId });
```
