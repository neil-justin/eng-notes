# Node.js runtime

> **In short:** one JavaScript thread runs callbacks to completion. Microtasks run between callbacks; blocking work belongs in the threadpool, worker threads, or child processes.

## Event loop and async order

```js
setTimeout(() => console.log("timeout"), 0);
Promise.resolve().then(() => console.log("promise"));
console.log("sync");
// output: sync, promise, timeout
```

- Synchronous code runs to completion before queued async work.
- Microtasks run after the current stack and after each macrotask callback. The queue drains fully before the loop moves on.
- Promise reactions and `queueMicrotask` callbacks are microtasks.
- `process.nextTick` callbacks run before promise microtasks in the same turn.
- `setTimeout`, `setInterval`, `setImmediate`, and most I/O callbacks are macrotasks.
- `setTimeout(fn, 0)` sets a minimum delay. The callback runs in a later timers phase.
- Endless microtasks starve the event loop and delay timers and I/O.

## libuv and I/O

- libuv provides the event loop, timers, and cross-platform async I/O.
- JavaScript runs on one thread per isolate. Blocking it blocks every callback in that process.
- libuv threadpool defaults to 4 threads (`UV_THREADPOOL_SIZE`). It handles file system calls, `dns.lookup`, zlib, and some crypto.
- Network sockets use OS readiness APIs such as `epoll`, `kqueue`, and IOCP, not the threadpool.
- `worker_threads` runs JavaScript in parallel threads in one process. Threads can share memory through `SharedArrayBuffer`.
- `child_process` starts a separate process. `cluster` forks worker processes that share a server port so a server can use multiple cores.

## Modules

- **CommonJS:** `require()` and `module.exports`. Synchronous loading. Cached by resolved filename.
- **ESM:** `import` and `export`. Asynchronous loading, top-level await, cached by URL.
- `package.json` `"type": "module"` makes `.js` ESM. `"commonjs"` or no field makes it CommonJS. `.mjs` is ESM, `.cjs` is CommonJS.
- A module runs once per process per resolved path. Importers that mutate a shared exported object see each other's changes.
- `__dirname`, `__filename`, and `require` exist in CommonJS. ESM uses `import.meta.url` and `createRequire`.
- Bare specifiers resolve from `node_modules`. Relative specifiers resolve from the importing file.
- CommonJS cannot synchronously `require()` an ESM module. Dynamic `import()` works from both systems.
- Importing CommonJS from ESM exposes `module.exports` as the default export. Named exports come from static analysis.

## Process lifecycle and errors

- `process` exposes `env`, `argv`, `cwd()`, exit code, and signal handlers.
- Uncaught exceptions and unhandled rejections print the error and exit non-zero by default.
- `process.on('uncaughtException')` prevents the default exit. State may be corrupt: log the error and exit.
- EventEmitter calls listeners synchronously in registration order. Emitting `'error'` with no listener throws.
- `process.exit()` can cut off pending async writes. Set `process.exitCode` and let the loop drain when cleanup matters.

## Memory, buffers, and streams

- V8 heap holds JavaScript objects. Buffers and native data live in external memory.
- `Buffer` is a fixed-length view of raw bytes.
- Streams process data in chunks instead of loading it all into memory. When `write()` returns `false`, wait for `'drain'` before writing more.
- **Common leaks:** growing arrays or maps, listeners and timers never removed, closures retaining large objects.
- `process.memoryUsage()` reports `rss`, `heapTotal`, `heapUsed`, `external`, and `arrayBuffers`.
- `--max-old-space-size` sets the V8 heap limit.
