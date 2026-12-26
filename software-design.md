# Software design

## Before coding

- When touching code, name the next likely change and the module that should own it.
- Fix boundary-crossing design problems now instead of leaving local special cases.
- Sketch two materially different interfaces and write caller code for each.
- Pick the interface that puts fewer responsibilities on callers.
- Remove parameters before adding them; derive defaults inside the module or ask only for values that change the outcome.
```ts
const CreateOrder = z.object({
  sku: z.string().min(1), quantity: z.number().int().positive().default(1),
});
```

## Interface design

- Expose one operation when callers would repeat steps or call methods in a fixed order, and own validation and edge cases inside it.
```ts
await prisma.$transaction(async (tx) => {
  const claimed = await tx.inventory.updateMany({ where: { sku, onHand: { gte: quantity } }, data: { onHand: { decrement: quantity } } });
  if (claimed.count === 0) throw new OutOfStockError(sku);
  await tx.order.create({ data: { customerId, sku, quantity } });
});
```
- Put rare options behind separate methods or option objects; the common path works with no flags.
```ts
export const listCustomerOrders = (customerId: string) =>
  prisma.order.findMany({ where: { customerId }, orderBy: { id: "asc" } });
export const listOrdersByStatus = (status: OrderStatus) =>
  prisma.order.findMany({ where: { status }, orderBy: { id: "asc" } });
```
- Keep mutable workflow status behind one transition function; reject illegal moves and let callers observe the new state.
- If two modules know the same format, protocol, or schema, merge that knowledge into one module.
- Split by hidden knowledge, not execution order.
- Extract a helper only if it is understandable without its caller and removes more code than it adds.
- Inline helpers whose parent and child need each other.
- Merge functions or classes when callers always use both or one interface would be simpler.
- Keep special-purpose rules at the edges; push specialized behavior into higher layers or adapters.
- Pass a shared dependency through one owner instead of threading it through every signature.

## Error handling

- Before adding an error branch, see if the contract can absorb the edge case: clamp a range, return empty, or make deletion idempotent.
```ts
const PageQuery = z.object({
  cursor: z.coerce.number().int().min(0).catch(0), limit: z.coerce.number().int().min(1).max(100).catch(50),
});
```
- Treat every thrown error as part of the interface.
- Recover or retry transient failures at the lowest layer that can; do not push recovery choices to every caller.
- Let related failures bubble to one request-level handler.
```ts
app.use((error: unknown, _req: Request, res: Response, _next: NextFunction) => {
  if (error instanceof OutOfStockError) return res.status(409).json({ code: error.message, sku: error.sku });
  return res.status(500).json({ code: "internal_error" });
});
```
- Fail fast on broken invariants and bugs; never return a half-valid result.
- Keep failures visible when callers must act on them.

## Reviewing changes

- In review, ask where this change would force edits in other modules.
- Simplify the boundary when a reviewer cannot predict affected call sites.
- Prove behavior through the public entry point.
```ts
await prisma.inventory.upsert({ where: { sku: "sku-1" }, create: { sku: "sku-1", onHand: 0 }, update: { onHand: 0 } });
const res = await request(app).post("/orders").send({ customerId: "customer-1", sku: "sku-1", quantity: 1 });
expect(res.status).toBe(409);
```
- Search the diff for pass-through wrappers, exposed fields, and caller-specific special cases; remove them or move behavior to its owner.
- If a new module or method needs a long comment or awkward name, revise the design.
- Use one concept per name with obvious booleans.
- Interface comments state behavior, arguments, results, side effects, errors, preconditions, and ownership.
- Implementation comments explain non-obvious intent and units; delete comments that repeat the code.
```ts
/** Captures a payment once; a repeated idempotency key returns the stored receipt. */
export async function capturePayment(orderId: string, key: string): Promise<Receipt> {
  // ...
}
```

## Obviousness and performance checks

- Replace tuples and maps with named fields; model exclusive outcomes as a discriminated union.
```ts
type SearchHit = { userId: string; matchCount: number };
type PaymentState = { status: "pending" }
  | { status: "paid"; paidAt: Date; receiptId: string }
  | { status: "failed"; reason: string };
```
- Build a set or map once before a loop that searches another collection per iteration.
```ts
const blocked = new Set(blockedUserIds);
const visible = posts.filter((post) => !blocked.has(post.authorId));
```
- Keep the performance-critical path minimal, move rare cases behind one guard, and measure before and after.
```ts
if (order.status !== "paid") return handleException(order);
return chargeOrder(order); // common path stays short
```
- Revert optimizations that add complexity without measured gain.
