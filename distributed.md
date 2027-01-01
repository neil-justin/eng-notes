# Distributed systems: replication and sharding notes

## Why distribute

- Replication keeps copies of the same data on multiple nodes. It provides fault tolerance, read capacity, and availability when a node fails.
- Sharding splits data into disjoint partitions on different nodes. It provides storage and write capacity beyond one node.
- Replication and sharding combine in most systems: each shard has its own replicas.

## Replication

- Leader-follower: writes go to the leader. The leader streams its log to followers, which replay it and can serve reads.
- Synchronous replication: the leader waits for follower acknowledgment before confirming a write. A confirmed write survives leader failure, at the cost of latency and availability if a follower is down.
- Asynchronous replication: the leader confirms immediately and followers catch up later. Recent acknowledged writes can be lost if the leader crashes before replicating them.
- Replication lag is the delay between a write on the leader and its apply on a follower. Reading from a lagging follower returns stale data.

## Consistency

- Strong consistency (linearizability): every read sees the latest committed write.
- Eventual consistency: replicas converge once writes stop. Reads before convergence may return stale data.
- Read-your-writes: a client sees its own writes. Implementations route the client to the leader or track a version position.
- Quorum replication: with N replicas, writes wait for W acknowledgments and reads query R replicas. When W + R > N, a read overlaps at least one replica holding the latest write.

## Failover

- When the leader fails, a follower is promoted. Under asynchronous replication, the new leader may lack writes the old leader already confirmed.
- Split-brain: two nodes both believe they are leader and accept conflicting writes.
- Majority quorum prevents split-brain: only a majority of replicas can elect a leader or commit a write.
- Consensus protocols such as Raft and Paxos agree on one leader and one log order across replicas. Committed log entries survive leader changes.

## Sharding

- The shard key is the value that selects which shard owns a row.
- Range partitioning assigns contiguous key ranges to shards. Narrow range scans stay on one shard, while sequential keys concentrate writes on the last shard.
- Hash partitioning assigns a shard by hash(key) mod N. Load spreads evenly, while range scans hit many shards.
- Request routing maps each key to a shard using a lookup table or consistent hashing.
- Cross-shard queries and transactions need coordination. Choosing a shard key that keeps related rows together avoids most of them.

## Rebalancing

- Adding or removing a shard moves a subset of keys to other shards.
- Consistent hashing places keys and nodes on a ring. Adding a node moves only the key range it takes over from its predecessor.
- A hotspot is one shard taking disproportionate load, often from a single popular key or sequential keys. Splitting the hot range or changing the key spreads the load.
- Resharding without downtime uses dual writes or copy-and-switch so reads and writes continue during the move.

## Cross-shard operations

- Two-phase commit: a coordinator asks participants to prepare, then commits if all prepared. It blocks when the coordinator or a participant fails after prepare.
- A saga is a sequence of local transactions with compensating actions for rollback. Intermediate states are visible, so other readers can see partial work.
- Distributed transactions add latency and failure modes. Keeping related data on one shard avoids most cross-shard operations.
