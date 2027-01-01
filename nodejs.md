# Node.js runtime notes

## Event loop and async order

- Node runs JavaScript on one main thread. The event loop invokes ready callbacks one at a time.
- Synchronous code runs to completion before queued async work starts.
- Microtasks run after the current stack finishes and after each macrotask callback. The queue drains fully before the loop moves on.
- Promise reactions and `queueMicrotask` callbacks are microtasks.
- `process.nextTick` callbacks run before promise microtasks in the same turn.
- `setTimeout`, `setInterval`, `setImmediate`, and most I/O callbacks are macrotasks.
- `setTimeout(fn, 0)` sets a minimum delay. Its callback runs in a later timers phase.
- An endless microtask chain starves the event loop, delaying timers and I/O.
- For `setTimeout(..., 0)`, a resolved promise `.then()`, and a `console.log`, the order is `sync`, `promise`, `timeout`.

## libuv and I/O

- libuv provides the event loop, timers, and cross-platform async I/O.
- JavaScript runs on one thread per isolate. Blocking it blocks every callback in that process.
- The libuv threadpool defaults to 4 threads (`UV_THREADPOOL_SIZE`). File system calls, `dns.lookup`, zlib, and some crypto work use it.
- Network sockets use OS readiness APIs such as `epoll`, `kqueue`, and IOCP. They do not use the threadpool.
- `worker_threads` runs JavaScript in parallel threads inside one process. Threads can share memory with `SharedArrayBuffer`.
- `child_process` starts a separate process. `cluster` forks worker processes that share a listening server port so a server can use multiple cores.

## Modules

- CommonJS uses `require()` and `module.exports`. Loading is synchronous, and modules cache by resolved filename.
- ESM uses `import` and `export`. Loading is asynchronous, supports top-level await, and caches by URL.
- `package.json` `"type": "module"` makes `.js` files ESM. `"type": "commonjs"` or no field makes them CommonJS. `.mjs` is always ESM and `.cjs` is always CommonJS.
- A module runs once per process per resolved path. Importers that mutate a shared exported object see each other's changes.
- `__dirname`, `__filename`, and `require` exist in CommonJS. ESM uses `import.meta.url` and `createRequire`.
- Bare specifiers resolve from `node_modules`. Relative specifiers resolve from the importing file.
- CommonJS cannot synchronously `require()` an ESM module. Dynamic `import()` works from both module systems.
- Importing a CommonJS module from ESM exposes `module.exports` as the default export. Named exports are detected through static analysis.

## Process lifecycle and errors

- `process` exposes `env`, `argv`, `cwd()`, exit code, and signal handlers.
- An uncaught exception or unhandled rejection prints the error and exits with a non-zero code by default.
- A `process.on('uncaughtException')` handler prevents the default exit, but process state may be corrupt. Log the error and exit.
- EventEmitter calls listeners synchronously in registration order. Emitting `'error'` with no listener throws.
- `process.exit()` can cut off pending async writes. Set `process.exitCode` and let the loop drain when cleanup matters.

## Memory, buffers, and streams

- V8 heap holds JavaScript objects. Buffers and native data live in external memory.
- `Buffer` is a fixed-length view of raw bytes.
- Streams process data in chunks instead of loading it all into memory. When `write()` returns `false`, wait for `'drain'` before writing more.
- Common leak sources: growing arrays or maps, listeners and timers never removed, and closures retaining large objects.
- `process.memoryUsage()` reports `rss`, `heapTotal`, `heapUsed`, `external`, and `arrayBuffers`.
- `--max-old-space-size` sets the V8 heap limit.
