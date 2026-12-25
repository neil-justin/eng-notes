# Data structures

## Drain an in-process queue

- Do not remove items from the front of a large array; drain with a moving index or deque.
```ts
const pending = await prisma.job.findMany({ where: { status: "pending" } });
let head = 0;
while (head < pending.length) await prisma.job.update({ where: { id: pending[head++].id }, data: { status: "done" } });
```

## Store sparse relationships

- Represent sparse relationships as adjacency lists or maps.
```ts
const links = new Map<string, Set<string>>();
links.set("node-a", new Set(["node-b", "node-c"]));
```
- Use an adjacency matrix only for dense, small graphs where edge checks dominate.

## Keep the extreme k

- For top k of a large stream, keep a bounded min-heap; sorting everything costs more.

## Combine incompatible access patterns

- When two hot operations need incompatible structures, keep both and update them together.

## Prefer contiguous storage for scans

- Prefer arrays for iteration-heavy collections; pointer-chasing loses cache locality.
