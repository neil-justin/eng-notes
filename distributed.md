# Distributed systems: replication and sharding

> **In short:** replication copies data for availability and read scale. Sharding splits data for storage and write scale. Most systems combine both.

## Why distribute

- **Replication:** copies of the same data on multiple nodes. Gives fault tolerance, read capacity, and availability when a node fails.
- **Sharding:** disjoint partitions of data on different nodes. Gives storage and write capacity beyond one node.
- **Combined:** each shard has its own replicas.

## Replication

- **Leader-follower:** writes go to the leader. The leader streams its log to followers, which replay it and can serve reads.
- **Synchronous:** leader waits for follower acknowledgment before confirming a write. A confirmed write survives leader failure. Cost: latency and availability when a follower is down.
- **Asynchronous:** leader confirms immediately and followers catch up later. Recent acknowledged writes can be lost if the leader crashes before replicating them.
- **Replication lag:** delay between a write on the leader and its apply on a follower. Reading a lagging follower returns stale data.

## Consistency

- Strong consistency (linearizability): every read sees the latest committed write.
- **Eventual consistency:** replicas converge once writes stop. Reads before convergence may be stale.
- **Read-your-writes:** a client sees its own writes. Route the client to the leader or track a version position.
- **Quorum:** with N replicas, a write waits for W acknowledgments and a read queries R replicas. If `W + R > N`, a read overlaps at least one replica holding the latest write.

## Failover

- Leader failure promotes a follower. Under async replication, the new leader may lack writes the old leader confirmed.
- **Split-brain:** two nodes both believe they are leader and accept conflicting writes.
- Majority quorum prevents split-brain. Only a majority can elect a leader or commit a write.
- Consensus protocols such as Raft and Paxos agree on one leader and one log order. Committed entries survive leader changes.

## Sharding

- **Shard key:** the value that selects which shard owns a row.
- **Range partitioning:** contiguous key ranges per shard. Narrow range scans stay on one shard. Sequential keys concentrate writes on the last shard.
- **Hash partitioning:** shard is `hash(key) mod N`. Load spreads evenly. Range scans hit many shards.
- Request routing maps a key to a shard through a lookup table or consistent hashing.
- Cross-shard queries and transactions need coordination. A shard key that keeps related rows together avoids most of them.

## Rebalancing

- Adding or removing a shard moves a subset of keys to other shards.
- Consistent hashing places keys and nodes on a ring. Adding a node moves only the range it takes over from its predecessor.
- **Hotspot:** one shard takes disproportionate load, often from a popular key or sequential keys. Split the hot range or change the key.
- Resharding without downtime uses dual writes or copy-and-switch so reads and writes continue during the move.

## Cross-shard operations

- **Two-phase commit:** coordinator asks participants to prepare, then commits if all prepared. Blocks if the coordinator or a participant fails after prepare.
- **Saga:** sequence of local transactions with compensating actions for rollback. Intermediate states are visible to other readers.
- Distributed transactions add latency and failure modes. Keeping related data on one shard avoids most cross-shard operations.
