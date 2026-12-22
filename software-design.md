# Software design

## Before coding

- When touching code, name the next likely change and the module that should own it; fix boundary-crossing design problems now instead of leaving local special cases for later.
- Sketch two materially different interfaces for any major module and write representative caller code for each; pick the one that puts fewer responsibilities on callers.
```text
for each candidate interface:
  write representative caller code
pick interface with fewer caller responsibilities
```
- Remove parameters before adding them: derive defaults inside the module, or ask only for values that change the outcome.
```text
create_order(sku, quantity = 1):
  require sku is not empty
  require quantity is a positive integer
```

## Interface design

- Expose one operation when callers would otherwise repeat steps or call methods in a fixed order; inside it, own validation, conversions, and edge cases.
```text
place_order(customer_id, sku, quantity):
  atomically:
    stock ← inventory.find(sku)
    if stock.on_hand < quantity: fail out_of_stock(sku)
    inventory.decrement(sku, quantity)
    return orders.create(customer_id, sku, quantity)
```
- Put rare options behind separate methods or explicit option objects; make the common path work with no flags.
```text
list_customer_orders(customer_id):
  return orders.where(customer_id = customer_id)

list_orders_by_status(status):
  return orders.where(status = status)
```
- If two modules both know a format, protocol, or schema, move that knowledge into one module or merge them; split by hidden knowledge, not execution order.
```text
if module A and module B both parse format F:
  move F knowledge into one module, or merge them
```
- Extract a helper only if it can be understood without its caller and removes more code than it adds; if parent and child require reading each other, inline it.
```text
extract_helper(parent, child) only if:
  child understood without parent
  removed code > added code
otherwise inline it
```
- Merge functions or classes when callers always use both or one interface would be simpler; do not keep both just to keep files short.
- Keep special-purpose rules at the edges; move shared modules toward the general case, and push specialized behavior into higher layers or adapters.
- Pass a shared dependency through one owner instead of threading it through every intermediate signature.
```text
construct shared dependency once in its owner
pass it only to modules that need it
do not thread through intermediate signatures
```

## Error handling

- Before adding an error branch, check whether the contract can absorb the edge case: clamp a range, return an empty result, or make deletion idempotent.
```text
parse_page(cursor, limit):
  cursor ← max(0, integer(cursor or 0))
  limit ← clamp(integer(limit or 50), 1, 100)
  return cursor, limit
```
- Treat every thrown error as part of the interface; if the module cannot decide how to recover, do not push that choice to every caller.
- Recover or retry transient failures at the lowest layer that can; let related failures bubble to one request-level handler instead of per-call handlers.
```text
on request error:
  if error is OutOfStockError: return 409 { code: "out_of_stock", sku: error.sku }
  return 500 { code: "internal_error" }
```
- Fail fast on broken invariants and bugs; never return a half-valid result, but keep failures visible when callers must act on them, such as lost messages or failed writes.

## Reviewing changes

- In review, ask where this change would force edits in other modules; if the reviewer cannot predict the affected call sites, simplify the boundary before merging, and prove the behavior through the public entry point.
```text
test "returns 409 when stock is exhausted":
  set inventory sku-1 on_hand to 0
  res ← POST /orders { customer_id: "customer-1", sku: "sku-1", quantity: 1 }
  expect res.status = 409
  expect res.body = { code: "out_of_stock", sku: "sku-1" }
```
- Search the diff for pass-through wrappers, pass-through arguments, exposed fields or getters, and caller-specific special cases; remove them or move the behavior to its owner.
- If a new module or method needs a long comment or an awkward name, revise the design before writing the comment; otherwise use one concept per name and make boolean meaning obvious.
- Check comments against the code: interface comments state behavior, arguments, results, side effects, errors, preconditions, and ownership; implementation comments explain non-obvious intent and units, not lines.
```text
comment on capture_payment:
  captures a payment once; a repeated idempotency key returns the stored receipt
  precondition: order exists and is unpaid
  errors: AlreadyCapturedError
```
- Delete comments that repeat the code or declaration name; add only what a first-time reader cannot infer.
- Follow existing conventions in the surrounding code; change one only by migrating every use in the same change.

## Obviousness and performance checks

- Replace generic pairs, tuples, or maps with named fields when readers would need to remember field positions or meanings.
```text
SearchResult = [text, count]          # caller must remember positions
SearchHit = { user_id, match_count }  # named fields explain themselves
```
- Model exclusive outcomes as a discriminated union so impossible fields never appear together.
```text
PaymentState = pending
             | paid { paid_at, receipt_id }
             | failed { reason }
```
- Make similar things look similar and different things look different; do not force a pattern where it does not fit.
- Keep the performance-critical path minimal: move rare cases behind one guard, then measure before and after; revert an optimization that adds complexity without a measured gain.
```text
on charge(order):
  if order.status != "paid": return handle_exception(order)
  return charge_order(order)  # common path stays short
```
- Simplicity and speed usually align: fewer wrapper calls and fewer special cases leave less work on the hot path.
