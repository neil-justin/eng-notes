# Node runtime

## Share state across processes

- Module-level maps, counters, and caches are private to each process.
- Keep shared limits, sessions, and counters in a shared store or database.
```ts
const hits = await redis.incr(`rate:${userId}`);
```
- Set a rate-limit window's expiry atomically with its first increment; separate calls can lose the TTL.
- Use process IPC only for coordination messages, not shared data.
```ts
process.send({ type: "shutdown" });
```

## Avoid saturating the shared thread pool

- File reads, DNS lookups, hashing, and compression share one small worker pool.
- When they slow together while the loop is idle, cap concurrency or raise `UV_THREADPOOL_SIZE` before startup.
```bash
UV_THREADPOOL_SIZE=8 node dist/main.js
```

## Keep blocking work off the request path

- Use the async API or move CPU-heavy work to a worker or service; a blocking call stalls every request in the process.
```ts
const payload = await readFile("./data.bin");
res.type("application/octet-stream").send(payload);
```

## Offload CPU-bound JavaScript

- Use worker threads for CPU-bound JavaScript, not file or network I/O.
- Reuse a bounded pool of long-lived workers instead of one per request.
```ts
const worker = new Worker("./worker.js");
worker.postMessage(records);
worker.on("message", (result) => res.json({ result }));
```

## Stream large payloads

- Stream large files and responses instead of reading the full payload into memory.
```ts
await pipeline(createReadStream("./data.bin"), res);
```
- When writing chunks manually, respect `drain` after `write()` returns false or use `pipeline`.
```ts
if (!res.write(chunk)) await once(res, "drain");
```

## Yield to the event loop

- Yield with `setImmediate` between chunks of long work; promise chains starve I/O callbacks.
```ts
await new Promise<void>((resolve) => setImmediate(resolve));
```
