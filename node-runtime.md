# Node runtime

## Share state across processes

- In a multi-process deployment, module-level maps, counters, and caches are private to each process; keep shared limits, sessions, and counters in Redis or the database.
```ts
const hits = await redis.incr(`rate:${userId}`);
```

## Keep blocking work off the request path

- Blocking calls such as a synchronous file read, password hash, or large parse stall the event loop and every request in that process; use the async API or move CPU-heavy work to a worker or separate service.
```ts
const report = await readFile("./report.pdf");
res.type("application/pdf").send(report);
```
