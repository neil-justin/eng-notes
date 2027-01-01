# System design notes

## Scaling basics

- Vertical scaling adds CPU, memory, or disk to one server. Limit is hardware size; one machine remains a single point of failure.
- Horizontal scaling adds more servers behind a load balancer. Needs a stateless app tier so any server can handle any request.
- Load balancer spreads traffic across servers and can route around failed ones. Active-passive keeps a standby; active-active uses all nodes.
- Stateless web tier keeps session data out of app memory. Store sessions in a shared cache or database, or in a signed client token.
- Database replication sends writes to a primary and reads to replicas. Replication lag makes replicas serve stale data for a short time.
- Sharding splits data across databases by key. A request can serve from one shard, but cross-shard queries and resharding add work.
- Caching stores frequent responses or query results in memory to cut latency and database load. TTL limits staleness.
- Message queue buffers work between producers and consumers. Smooths traffic spikes and lets slow jobs run asynchronously.
- Multi-region deployment puts servers near users. Requires replicating data and deciding how writes resolve across regions.
- Logging, metrics, and alerts show health and failures. Centralize logs and track latency, error rate, and saturation.

## Back-of-envelope estimation

- 2^10 is about one thousand, 2^20 about one million, 2^30 about one billion, 2^40 about one trillion.
- Latency scale: memory read about 100 ns, SSD random read about 100 us, same-datacenter round trip about 0.5 ms, disk seek about 10 ms, cross-continent round trip about 150 ms.
- Availability nines: 99% allows about 3.65 days down per year, 99.9% about 8.76 hours, 99.99% about 52.6 minutes, 99.999% about 5.26 minutes.
- QPS estimate: daily active users times actions per user divided by 86400 seconds. Peak is often 2x average.
- Storage estimate: records times record size times retention, then multiply by replication factor.
- Round generously and state assumptions. Exact numbers matter less than the order of magnitude.

## Interview framework

- Clarify requirements: functional use cases, scale, latency, availability, consistency, and cost constraints.
- State assumptions and estimate traffic, storage, and read/write ratio before drawing components.
- Sketch high-level design: clients, API, services, data stores, cache, queue, and CDN.
- Deep dive on the one or two components that dominate scale or correctness. Explain tradeoffs and failure behavior.
- Wrap up with bottlenecks, single points of failure, and what to monitor or improve next.

## CDN

- CDN is a group of edge servers across regions caching responses close to users.
- First request reaches the nearest edge, misses cache, fetches from origin, and stores the response. Later requests from that region hit the edge and skip the origin round trip.
- Edge routing uses DNS or anycast. Anycast advertises the same IP from many locations so the network picks a nearby point of presence.
- `Cache-Control: max-age=3600` lets clients and shared caches reuse a response for one hour. `s-maxage` sets shared cache freshness and overrides `max-age` for CDNs.
- `private` stops shared caches from storing a response. `no-store` stops all caching.
- Expired entries revalidate with the origin using ETag or Last-Modified, or fetch a fresh copy.
- Cache key usually includes method, host, path, and query string. `Vary` adds request headers such as `Accept-Encoding` to the key.
- Purge removes entries by URL or tag. Propagation takes time and providers rate limit purges.
- Versioned asset URLs such as `app.abc123.js` avoid stale files: a deploy changes the URL, so clients fetch the new asset. HTML gets a short TTL to pick up new asset URLs.
- Tiered cache or origin shield routes misses through a shared mid-tier cache, reducing origin traffic from many edges.
- Request collapsing merges concurrent identical misses into one origin fetch.
- Cache hit ratio is edge-served requests divided by all requests. Low ratio means origin sees most traffic.
- Dynamic responses can be short-cached or bypassed when personalization makes them uncacheable. Edge compute handles auth checks, redirects, routing, and header changes.
- Signed URLs and tokens grant time-limited access to private cached objects.
- CDN terminates TLS near the user, hides the origin IP, absorbs DDoS traffic, and can apply WAF rules.

## Rate limiting

- Rate limiter caps requests per client per time window. Exceeded requests get HTTP 429, often with `Retry-After`.
- Client identity can be user ID, API key, or IP address. Authenticated user ID is more accurate than shared NAT IPs.
- Token bucket refills tokens at a steady rate up to bucket capacity. Allows bursts up to bucket size while enforcing average rate.
- Leaky bucket queues requests and drains them at a constant rate. Smooths bursts but adds delay or drops when queue fills.
- Fixed window counter counts requests in aligned windows. Traffic near a window boundary can hit 2x the limit in a short span.
- Sliding window counter or sliding window log counts requests over a rolling interval. Smoother limit, more memory or compute.
- Counters usually live in Redis. Atomic increment and expiry avoid race conditions when several servers check the same client.
- Distributed rate limits trade accuracy against latency. Synchronized counters are consistent; local per-node counters are faster but allow overshoot.

## Consistent hashing

- Plain `hash(key) % N` maps keys to N servers. Adding or removing one server changes N and remaps almost every key.
- Consistent hashing places keys and servers on a hash ring. A key maps to the first server clockwise from its hash position.
- Adding or removing a server moves only keys between its neighbors on the ring, about 1/N of keys.
- Virtual nodes give each physical server many ring positions. Spreads load evenly and lets larger servers take more positions.
- Cache servers use it to keep most cached keys on the same node when nodes join or leave.

## Key-value store core

- CAP: during a network partition a system chooses consistency or availability. Partition tolerance is assumed for distributed stores.
- Partitioning maps keys to nodes by hash or key range. Consistent hashing spreads keys and limits data movement during rebalancing.
- Replication stores each key on N nodes. A write must reach W replicas and a read contacts R replicas.
- `W + R > N` gives overlapping read and write quorums, so a read sees at least one current replica.
- `N=3, W=2, R=2` balances availability and latency. `W=1` is fast but weak; `W=N` blocks writes if any replica is down.
- Quorum read returns the newest version among replicas. Concurrent versions need conflict resolution, such as timestamps or vector clocks.
- Eventual consistency: after writes stop, replicas converge to the same value.
- Gossip spreads cluster membership and state between nodes without a central coordinator.
- Hinted handoff stores a write for a temporarily down replica on another node and forwards it when the replica recovers.

## News feed

- Fanout on write pushes each new post ID into every follower's feed cache at post time. Reads are fast; writes cost one update per follower.
- Fanout on read pulls recent posts from followees when the feed opens. Writes are cheap; reads do more work and repeat the merge.
- Hybrid fanout pushes posts for normal users and pulls posts for celebrity accounts. Posts from accounts with very large follower counts stay out of write fanout.
- Hotkey problem: a celebrity post or popular feed key lands on one cache shard and overloads it. Hybrid fanout and per-user feed caching spread the load.
- Store feed as a list of post IDs in memory or a wide-column store; fetch post bodies from a post cache or database.

## Chat

- Polling repeats a request on a timer. Simple, but wastes requests and adds latency up to the poll interval.
- Long polling keeps the request open until a message arrives or a timeout fires. Near real time, with reconnects per message.
- WebSocket keeps one persistent bidirectional connection, and the server pushes messages immediately. Typical transport for chat.
- Presence service tracks which gateway holds each online user. Message service looks up the recipient gateway and forwards the message; offline users get queued storage and a push notification.
- Message sync uses a per-conversation sequence number. Client fetches messages after its last seen sequence to avoid gaps and duplicates.
- Store messages by conversation key and sequence or timestamp, keeping recent history in a cache and older messages in a wide-column database.
