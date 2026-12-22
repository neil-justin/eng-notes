# Distributed data

## Replication

- Single-leader replication sends all writes through one leader; follower reads can be stale when replication lags.
- When a reader must see its own writes or causal order, use read-your-writes, monotonic reads, or consistent-prefix reads; routing reads across arbitrary replicas breaks them.
- Synchronous replication adds latency and availability coupling in exchange for durability; asynchronous replication can lose recently acknowledged writes when a lagging follower is promoted.
- Failover needs consensus or fencing, not only a timeout: an old leader can keep accepting writes after a partition and create split brain.
- Multi-leader replication accepts writes in several regions and needs conflict resolution; use mergeable data or explicit handlers, not last-write-wins by wall-clock time.
- Leaderless replication tolerates node loss when read and write quorums overlap (`R + W > N`); concurrent writes still need version tracking and repair through read repair or anti-entropy.
- Replicas are not backups: they copy deletes and corruption, while backups restore an earlier state.

## Sharding

- Shard when one node cannot hold the data or absorb its write load; sharding adds cross-shard routing and rebalancing, and usually gives up single-node transactions.
- Hash sharding spreads writes but breaks ordered scans; key-range sharding keeps range scans but concentrates nearby keys. Use a composite key with a partition key first and sort key second to get both.
- Avoid `hash(key) % N`; use many fixed partitions or consistent hashing, and move whole partitions when nodes change.
- A hash does not fix a single hot key; cache, isolate, or split that key with a suffix.
- Route requests with a directory, coordination service, or cached partition map; stale routes must redirect or refresh.
- Local secondary indexes require scatter-gather reads across shards; global secondary indexes fan out writes and can lag. Choose by read/write mix and consistency needs.
- Tenant sharding helps isolation, export, deletion, residency, and gradual schema rollout, but large tenants still need intra-tenant shards and many small tenants add overhead.

## Failures, clocks, and leases

- Distributed systems fail partially: messages are lost or delayed, clocks drift or jump, processes pause. A timeout shows that no reply arrived, not that the remote node is dead.
- Keep a system on one machine or database when it meets the need; distribution buys fault tolerance, lower geographic latency, or scale beyond one node, and adds partial-failure complexity.
- Use monotonic clocks for timeouts and elapsed time; time-of-day clocks can jump backward and cannot safely order events across nodes.
- Track causality with logical clocks or version vectors, and prove ownership with fencing tokens; do not use wall-clock timestamps for either.
- A lease does not keep two nodes exclusive after a pause or delayed request; storage must reject writes carrying an older fencing token or enforce conditional writes.
- Majority quorums tolerate crash failures but not lying nodes. Byzantine fault tolerance needs more than two-thirds honest nodes and fits only adversarial or corruption-prone settings.

## Transactions, consistency, and consensus

- Two-phase commit gives cross-shard atomicity but blocks when the coordinator fails and holds participant locks; avoid cross-shard transactions where possible.
- For work crossing services or shards, prefer idempotent operations and asynchronous checks over cross-partition transactions; keep a transaction inside one partition when it must be atomic.
- Linearizability behaves like one copy with operations in real-time order. Use it for locks, leader election, uniqueness, and race conditions that need the latest value, not for every read.
- Consensus provides a fault-tolerant total order and requires a quorum; during a partition the minority cannot make progress, while the majority can elect only one leader.
- Use a coordination service such as ZooKeeper or etcd for leader election, locks, and cluster metadata, not as a high-throughput application data store.
- Service discovery usually needs availability and low latency more than linearizability; cache routes, refresh on failure, and allow stale answers.
- A single-node counter gives linearizable order but dies with the node; logical clocks track causality without real-time order. Use consensus or a coordination service when IDs must be unique and ordered in real time.
- Eventual consistency pushes conflict handling to the application; choose it for offline or geo-distributed writes where availability matters more than immediate agreement.
