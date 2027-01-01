# System design

> **In short:** estimate load, pick components for the bottleneck, then check tradeoffs and failure behavior.

## Scaling basics

- **Vertical scaling:** add CPU, memory, or disk to one server. Hardware caps it and leaves one point of failure.
- **Horizontal scaling:** add servers behind a load balancer. Needs a stateless app tier.
- **Load balancer:** spreads traffic and routes around failed servers. Active-passive keeps a standby; active-active uses all nodes.
- **Stateless web tier:** keep sessions out of app memory. Use a shared cache, database, or signed client token.
- **Database replication:** writes go to primary, reads to replicas. Lag causes stale reads.
- **Sharding:** split data by key across databases. Cross-shard queries and resharding add work.
- **Caching:** keep frequent responses or query results in memory. TTL limits staleness.
- **Message queue:** buffer work between producers and consumers. Smooths spikes and moves slow jobs async.
- **Multi-region:** put servers near users. Requires data replication and write-conflict rules.
- **Observability:** centralize logs and track latency, error rate, and saturation.

## CDN

- **CDN:** edge servers across regions caching responses near users.
- **Request path:** first request misses at nearest edge, fetches from origin, and stores the response. Later requests from that region hit the edge cache.
- `Cache-Control: max-age=3600` sets client and shared-cache freshness to one hour. `s-maxage` overrides it for shared caches such as CDNs.
- `private` stops shared caches from storing. `no-store` stops all caching.
- Expired entries revalidate with origin using ETag or Last-Modified, or fetch a fresh copy.
- Cache key usually includes method, host, path, query string. `Vary` adds headers such as `Accept-Encoding`.
- Purge removes entries by URL or tag. Propagation takes time and providers rate limit purges.
- Versioned asset URLs such as `app.abc123.js` avoid stale files: new deploy means new URL. HTML gets a short TTL to pick up new asset URLs.
- **Cache hit ratio:** edge-served requests divided by all requests. Low ratio means origin sees most traffic.

## Rate limiting

- Cap requests per client per window. Over-limit returns HTTP 429, often with `Retry-After`.
- **Client identity:** user ID, API key, or IP. Authenticated user ID beats shared NAT IPs.
- Counters usually live in Redis. Atomic increment and expiry avoid races across servers.
- Distributed limits trade accuracy for latency. Synchronized counters are consistent. Local per-node counters are faster but allow overshoot.

## News feed

- **Fanout on write:** push each new post ID into every follower's feed cache. Fast reads, expensive writes.
- **Fanout on read:** pull recent posts from followees when the feed opens. Cheap writes, more read work and repeated merges.
- **Hybrid fanout:** push for normal users, pull for celebrity accounts.
- **Hotkey problem:** a celebrity post or popular feed key overloads one cache shard. Hybrid fanout and per-user feed caching spread load.
- Store feed as post IDs in memory or a wide-column store. Fetch post bodies from a post cache or database.

## Chat

- **Polling:** repeat request on timer. Simple, wastes requests, adds up to one interval of latency.
- **Long polling:** hold request until a message or timeout. Near real time; reconnects per message.
- **WebSocket:** one persistent bidirectional connection. Server pushes immediately. Typical chat transport.
- Presence service tracks which gateway holds each online user. Message service finds recipient gateway. Offline users get queued storage and a push notification.
- Message sync uses a per-conversation sequence number. Client fetches messages after its last seen sequence to avoid gaps and duplicates.
- Store messages by conversation key and sequence or timestamp. Recent history in cache, older messages in a wide-column database.
