# Node.js runtime notes

## Event loop and async order

- Node runs JavaScript on one main thread. The event loop runs ready callbacks one at a time.
- Synchronous code runs to completion first. Then queued microtasks drain before the next event loop phase.
- Promise reactions and `queueMicrotask` are microtasks. The microtask queue drains fully after each callback before the loop moves on.
- `process.nextTick` callbacks run before promise microtasks.
- `setTimeout`, `setInterval`, `setImmediate`, and most I/O callbacks are macrotasks.
- `setTimeout(fn, 0)` is a minimum delay. The callback runs in a later timers phase.
- Endless microtasks starve the event loop. A promise chain that keeps queueing work stalls I/O and timers.
- For `setTimeout(..., 0)`, `Promise.resolve().then(...)`, `console.log`: output is `sync`, `promise`, `timeout`.

## libuv and I/O

- libuv provides the event loop, timers, and cross-platform async I/O.
- JavaScript execution is single-threaded. Waiting happens through non-blocking OS APIs or libuv's threadpool.
- The libuv threadpool defaults to 4 threads (`UV_THREADPOOL_SIZE`). File system operations, DNS lookup (`dns.lookup`), zlib, and some crypto work use it.
- Network sockets use OS readiness APIs (`epoll`, `kqueue`, IOCP), not the threadpool.
- CPU-heavy JavaScript blocks the main thread and delays all callbacks. Move it to `worker_threads` (threads in one process) or `child_process` (separate processes).
- `cluster` forks multiple processes that share a server port, letting a server use multiple CPU cores.
- `worker_threads` can share memory with `SharedArrayBuffer`. Cluster processes have separate memory.

## Modules

- CommonJS uses `require()` and `module.exports`. Loading is synchronous, and modules are cached by resolved filename.
- ESM uses `import` and `export`. Loading is asynchronous, and modules are cached by URL.
- `package.json` `"type": "module"` makes `.js` files ESM. `"type": "commonjs"` or no field makes `.js` files CommonJS.
- `.mjs` is always ESM. `.cjs` is always CommonJS.
- A module runs once per process per resolved path. Sharing a mutable exported object shares that state.
- `__dirname`, `__filename`, and `require` exist in CommonJS, not ESM. ESM uses `import.meta.url` and `createRequire`.
- Bare specifiers resolve from `node_modules`. Relative specifiers resolve from the importing file.

## Process, errors, and memory

- `process` exposes `env`, `argv`, `cwd()`, `exit()`, and exit code.
- An uncaught exception or unhandled rejection prints the error and exits with a non-zero code by default.
- A `process.on('uncaughtException')` handler lets the process continue, but state may be corrupt. Log the error and exit.
- EventEmitter listeners run synchronously in registration order. An `'error'` event with no listener throws.
- V8 heap holds JavaScript objects. Buffers and some native data live in external memory outside the heap.
- The `Buffer` type is raw bytes with fixed length.
- Streams process data in chunks instead of loading it all into memory. When `write()` returns `false`, wait for `'drain'` before writing more.
- `process.memoryUsage()` reports `rss`, `heapTotal`, `heapUsed`, `external`, and `arrayBuffers`.
- Common leak sources: growing arrays or maps, listeners never removed, live timers, and closures retaining large objects.
- `--max-old-space-size` sets the V8 heap limit.
