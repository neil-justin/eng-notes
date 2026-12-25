# Node runtime

## Share state across processes

- Keep shared limits, sessions, and counters in a shared store or database; module-level maps, counters, and caches are private to each process.
```ts
const hits = await redis.incr(`rate:${userId}`);
```
- Set a rate-limit window's expiry atomically with its first increment; separate increment and expire calls can leave a counter without a TTL if the process stops between them.
- Use process IPC only for coordination messages such as shutdown or reload; it sends serialized copies over a pipe and is not a shared data store.
```ts
process.send({ type: "shutdown" });
```

## Avoid saturating the shared thread pool

- When file reads, DNS lookups, hashing, and compression slow together while the loop is idle, cap concurrency or raise `UV_THREADPOOL_SIZE` before startup; they share one small worker thread pool, four threads by default.
```bash
UV_THREADPOOL_SIZE=8 node dist/main.js
```

## Keep blocking work off the request path

- Use the async API or move CPU-heavy work to a worker or separate service when a blocking call such as a synchronous file read, password hash, or large parse stalls the event loop and every request in that process.
```ts
const payload = await readFile("./data.bin");
res.type("application/octet-stream").send(payload);
```

## Offload CPU-bound JavaScript

- Use worker threads for CPU-bound JavaScript, not file or network I/O.
```ts
const worker = new Worker("./worker.js");
worker.postMessage(records);
worker.on("message", (result) => res.json({ result }));
```
- Reuse a bounded pool of long-lived workers instead of spawning one per request.

## Stream large payloads

- Stream large files and responses instead of reading the full payload into memory; `readFile` holds the entire size for every request.
```ts
await pipeline(createReadStream("./data.bin"), res);
```
- When writing chunks manually, wait for `drain` after `write()` returns false or use `pipeline`; otherwise the writable buffer grows with slow consumers.
```ts
if (!res.write(chunk)) await once(res, "drain");
```

## Yield to the event loop

- Yield with `setImmediate` between chunks when long work must let timers and sockets run; a chain of resolved promises stays ahead of I/O callbacks.
```ts
await new Promise<void>((resolve) => setImmediate(resolve));
```
