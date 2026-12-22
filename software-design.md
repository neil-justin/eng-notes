# Software design

## Give callers one operation

- Move repeated call order, validation, and invariants behind one operation; callers should not have to know the steps.
```ts
export async function placeOrder(customerId: string, input: { sku: string; quantity: number }) {
  return prisma.$transaction(async (tx) => {
    const stock = await tx.inventory.findUniqueOrThrow({ where: { sku: input.sku } });
    if (stock.onHand < input.quantity) throw new OutOfStockError(input.sku);
    await tx.inventory.update({ where: { sku: input.sku }, data: { onHand: { decrement: input.quantity } } });
    return tx.order.create({ data: { customerId, sku: input.sku, quantity: input.quantity } });
  });
}
```
- Keep rare behavior on a separate operation instead of adding flags that every caller must pass.
```ts
export function listCustomerOrders(customerId: string) {
  return prisma.order.findMany({ where: { customerId }, orderBy: { id: "asc" } });
}
export function listOrdersByStatus(status: OrderStatus) {
  return prisma.order.findMany({ where: { status }, orderBy: { id: "asc" } });
}
```

## Put invariants in types and schemas

- Let a Zod schema absorb absent or malformed page input instead of repeating guards in every handler.
```ts
const PageQuery = z.object({
  cursor: z.coerce.number().int().min(0).catch(0),
  limit: z.coerce.number().int().min(1).max(100).catch(50),
});
type PageQuery = z.infer<typeof PageQuery>;
```
- Use named fields when callers would otherwise remember tuple positions or generic keys.
```ts
type SearchResult = [string, number]; // callers must remember slot meaning
type SearchHit = { userId: string; matchCount: number }; // self-describing
```
- Model exclusive outcomes as a discriminated union so impossible fields never appear together.
```ts
type PaymentState =
  | { status: "pending" }
  | { status: "paid"; paidAt: Date; receiptId: string }
  | { status: "failed"; reason: string };
```

## Fail at the boundary

- Throw a domain error that carries only safe fields, then map it once in Express error middleware.
```ts
app.use((error: unknown, _req: Request, res: Response, _next: NextFunction) => {
  if (error instanceof OutOfStockError) return res.status(409).json({ code: error.message, sku: error.sku });
  return res.status(500).json({ code: "internal_error" });
});
```

## Test public behavior

- Exercise the operation through its HTTP entry point so refactoring internal modules does not break the test.
```ts
await prisma.inventory.upsert({
  where: { sku: "sku-1" },
  create: { sku: "sku-1", onHand: 0 },
  update: { onHand: 0 },
});
const res = await request(app).post("/orders").send({ customerId: "customer-1", sku: "sku-1", quantity: 1 });
expect(res.status).toBe(409);
expect(res.body).toEqual({ code: "out_of_stock", sku: "sku-1" });
```
