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

## Back-of-envelope estimation

- **Powers of two:** `2^10` ~1 thousand, `2^20` ~1 million, `2^30` ~1 billion, `2^40` ~1 trillion.
- **QPS:** daily active users times actions per user, divided by 86400 seconds. Peak is often 2x average.
- **Storage:** records times record size times retention, then multiply by replication factor.
- Round generously and state assumptions. Order of magnitude matters more than exact numbers.

| Metric | Rough number |
| --- | --- |
| Memory read | ~100 ns |
| SSD random read | ~100 us |
| Same-datacenter round trip | ~0.5 ms |
| Disk seek | ~10 ms |
| Cross-continent round trip | ~150 ms |
| 99% availability | ~3.65 days down per year |
| 99.9% | ~8.76 hours |
| 99.99% | ~52.6 minutes |
| 99.999% | ~5.26 minutes |

## Interview framework

- **Clarify requirements:** use cases, scale, latency, availability, consistency, cost.
- State assumptions and estimate traffic, storage, and read/write ratio before drawing components.
- **Sketch high-level design:** clients, API, services, data stores, cache, queue, CDN.
- Deep dive on one or two components that dominate scale or correctness. Explain tradeoffs and failure behavior.
- Wrap up with bottlenecks, single points of failure, and what to monitor or improve next.

## CDN

- **CDN:** edge servers across regions caching responses near users.
- **Request path:** first request misses at nearest edge, fetches from origin, and stores the response. Later requests from that region hit the edge cache.
- Edge routing uses DNS or anycast. Anycast advertises one IP from many locations so the network picks a nearby point of presence.
- `Cache-Control: max-age=3600` sets client and shared-cache freshness to one hour. `s-maxage` overrides it for shared caches such as CDNs.
- `private` stops shared caches from storing. `no-store` stops all caching.
- Expired entries revalidate with origin using ETag or Last-Modified, or fetch a fresh copy.
- Cache key usually includes method, host, path, query string. `Vary` adds headers such as `Accept-Encoding`.
- Purge removes entries by URL or tag. Propagation takes time and providers rate limit purges.
- Versioned asset URLs such as `app.abc123.js` avoid stale files: new deploy means new URL. HTML gets a short TTL to pick up new asset URLs.
- Tiered cache or origin shield puts a shared mid-tier cache before origin to cut origin traffic.
- Request collapsing merges concurrent identical misses into one origin fetch.
- **Cache hit ratio:** edge-served requests divided by all requests. Low ratio means origin sees most traffic.
- **Dynamic responses:** short-cache or bypass when personalization makes them uncacheable. Edge compute handles auth checks, redirects, routing, and headers.
- Signed URLs and tokens grant time-limited access to private cached objects.
- CDN terminates TLS near users, hides origin IP, absorbs DDoS, and applies WAF rules.

## Rate limiting

- Cap requests per client per window. Over-limit returns HTTP 429, often with `Retry-After`.
- **Client identity:** user ID, API key, or IP. Authenticated user ID beats shared NAT IPs.
- **Token bucket:** refills at steady rate up to capacity. Allows bursts up to bucket size.
- **Leaky bucket:** queues requests and drains at constant rate. Smooths bursts; adds delay or drops when full.
- **Fixed window counter:** count in aligned windows. Boundary traffic can hit 2x the limit in a short span.
- Sliding window counter or log: count over rolling interval. Smoother, with more memory or compute.
- Counters usually live in Redis. Atomic increment and expiry avoid races across servers.
- Distributed limits trade accuracy for latency. Synchronized counters are consistent. Local per-node counters are faster but allow overshoot.

## Consistent hashing

- `hash(key) % N` remaps almost every key when N changes.
- Consistent hashing places keys and servers on a ring. A key maps to the first server clockwise.
- Adding or removing a server moves only keys between its neighbors, about `1/N`.
- Virtual nodes give each server many ring positions. Spreads load and lets larger servers take more positions.
- Used by cache servers to keep most keys on the same node when nodes join or leave.

## Key-value store core

- **CAP:** during a network partition, choose consistency or availability. Partition tolerance is assumed.
- Partitioning maps keys to nodes by hash or key range. Consistent hashing limits data movement during rebalance.
- Replication stores each key on N nodes. Write reaches W replicas; read contacts R replicas.
- `W + R > N` gives overlapping quorums, so a read sees at least one current replica.
- `N=3, W=2, R=2` balances availability and latency. `W=1` is fast but weak. `W=N` blocks writes if any replica is down.
- Quorum read returns newest version. Concurrent versions need conflict resolution, such as timestamps or vector clocks.
- **Eventual consistency:** replicas converge after writes stop.
- Gossip spreads membership and state without a central coordinator.
- Hinted handoff stores a write for a down replica on another node and forwards it on recovery.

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
