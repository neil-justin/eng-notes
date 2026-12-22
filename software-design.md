# Software design

## Before coding

- When touching code, name the next likely change and the module that should own it; fix boundary-crossing design problems now instead of leaving local special cases for later.
- Sketch two materially different interfaces for any major module and write representative caller code for each; pick the one that puts fewer responsibilities on callers.
- Remove parameters before adding them: derive defaults inside the module, or ask only for values that change the outcome.
```ts
const CreateOrder = z.object({
  sku: z.string().min(1),
  quantity: z.number().int().positive().default(1),
});
```

## Interface design

- Expose one operation when callers would otherwise repeat steps or call methods in a fixed order; inside it, own validation, conversions, and edge cases.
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
- Put rare options behind separate methods or explicit option objects; make the common path work with no flags.
```ts
export function listCustomerOrders(customerId: string) {
  return prisma.order.findMany({ where: { customerId }, orderBy: { id: "asc" } });
}
export function listOrdersByStatus(status: OrderStatus) {
  return prisma.order.findMany({ where: { status }, orderBy: { id: "asc" } });
}
```
- If two modules both know a format, protocol, or schema, move that knowledge into one module or merge them; split by hidden knowledge, not execution order.
- Extract a helper only if it can be understood without its caller and removes more code than it adds; if parent and child require reading each other, inline it.
- Merge functions or classes when callers always use both or one interface would be simpler; do not keep both just to keep files short.
- Keep special-purpose rules at the edges; move shared modules toward the general case, and push specialized behavior into higher layers or adapters.
- Pass a shared dependency through one owner instead of threading it through every intermediate signature.

## Error handling

- Before adding an error branch, check whether the contract can absorb the edge case: clamp a range, return an empty result, or make deletion idempotent.
```ts
const PageQuery = z.object({
  cursor: z.coerce.number().int().min(0).catch(0),
  limit: z.coerce.number().int().min(1).max(100).catch(50),
});
type PageQuery = z.infer<typeof PageQuery>;
```
- Treat every thrown error as part of the interface; if the module cannot decide how to recover, do not push that choice to every caller.
- Recover or retry transient failures at the lowest layer that can; let related failures bubble to one request-level handler instead of per-call handlers.
```ts
app.use((error: unknown, _req: Request, res: Response, _next: NextFunction) => {
  if (error instanceof OutOfStockError) return res.status(409).json({ code: error.message, sku: error.sku });
  return res.status(500).json({ code: "internal_error" });
});
```
- Fail fast on broken invariants and bugs; never return a half-valid result, but keep failures visible when callers must act on them, such as lost messages or failed writes.

## Reviewing changes

- In review, ask where this change would force edits in other modules; if the reviewer cannot predict the affected call sites, simplify the boundary before merging, and prove the behavior through the public entry point.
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
- Search the diff for pass-through wrappers, pass-through arguments, exposed fields or getters, and caller-specific special cases; remove them or move the behavior to its owner.
- If a new module or method needs a long comment or an awkward name, revise the design before writing the comment; otherwise use one concept per name and make boolean meaning obvious.
- Check comments against the code: interface comments state behavior, arguments, results, side effects, errors, preconditions, and ownership; implementation comments explain non-obvious intent and units, not lines.
```ts
/** Captures a payment once; a repeated idempotency key returns the stored receipt. */
export async function capturePayment(orderId: string, key: string): Promise<Receipt> {
  // ...
}
```
- Delete comments that repeat the code or declaration name; add only what a first-time reader cannot infer.
- Follow existing conventions in the surrounding code; change one only by migrating every use in the same change.

## Obviousness and performance checks

- Replace generic pairs, tuples, or maps with named fields when readers would need to remember field positions or meanings.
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
- Make similar things look similar and different things look different; do not force a pattern where it does not fit.
- Keep the performance-critical path minimal: move rare cases behind one guard, then measure before and after; revert an optimization that adds complexity without a measured gain.
```ts
if (order.status !== "paid") return handleException(order);
return chargeOrder(order); // common path stays short
```
- Simplicity and speed usually align: fewer wrapper calls and fewer special cases leave less work on the hot path.
