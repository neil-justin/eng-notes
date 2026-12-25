# Data structures

## Drain an in-process queue

- Do not remove items from the front of a large array.
- Drain with a moving index or a deque so dequeue does not shift every remaining element.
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
- Use an adjacency matrix only when the graph is dense or small and edge checks dominate.

## Keep the extreme k

- For the top k of a large stream, keep a bounded min-heap of k items, replacing the smallest when a larger item arrives.
- Sorting the full input costs more time and memory.

## Combine incompatible access patterns

- When two hot operations need incompatible structures, keep both and update them together.
- A hash map for lookup plus a linked list for recency gives an LRU cache constant-time reads and eviction.

## Prefer contiguous storage for scans

- Prefer arrays for iteration-heavy collections.
- Pointer-chasing linked lists and trees lose cache locality, so use them only when their update or ordering advantage is the hot path.
