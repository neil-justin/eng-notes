# Distributed systems: replication and sharding notes

## Why distribute

- Replication keeps copies of the same data on several nodes. It provides fault tolerance, availability, and more read capacity.
- Sharding splits data into disjoint partitions across nodes. It provides storage and write capacity beyond one node.
- Systems often combine both: each shard has its own replicas.

## Replication basics

- Leader-follower replication: writes go to the leader. The leader sends its log to followers. Followers replay the log and can serve reads.
- Synchronous replication: the leader waits for follower acknowledgment before confirming a write. Slower, but a confirmed write survives leader failure.
- Asynchronous replication: the leader confirms immediately and followers catch up later. Faster, but a leader crash can lose recently acknowledged writes.
- Replication lag is the delay between a leader write and its appearance on followers. Reading from a lagging follower returns stale data.

## Consistency models

- Strong consistency (linearizable): every read sees the latest committed write, as if there were one copy.
- Eventual consistency: replicas stop accepting writes and converge. Reads may see stale data in the meantime.
- Read-your-writes: a client sees its own writes. Common implementation routes that client to the leader or tracks a version.
- Quorum: with N replicas, a write must be acknowledged by W replicas and a read queries R replicas. If W + R > N, every read overlaps the latest write's replicas.

## Failover and split-brain

- When the leader dies, a follower is promoted. With asynchronous replication, writes the old leader confirmed but had not replicated can be lost.
- Split-brain: two nodes both believe they are leader and accept conflicting writes.
- A majority quorum (more than half of replicas) is needed to elect a leader, so two leaders cannot both hold a majority in the same term.
- Consensus protocols such as Raft and Paxos agree on one leader and one log order across replicas.

## Sharding basics

- The shard key is the value that determines which shard owns a row.
- Range sharding assigns contiguous key ranges to shards. Range scans stay on one shard when the range is narrow. Sequential keys concentrate writes on the last shard.
- Hash sharding assigns shards by hash(key) mod number of shards. Load spreads evenly, but range scans and ordered queries hit many shards.
- Request routing maps each key to its shard through a lookup table or consistent hashing.
- Cross-shard queries and transactions need extra coordination. Choosing a shard key that keeps related rows together avoids most of them.

## Rebalancing and cross-shard work

- Adding or removing a shard moves some keys to other shards.
- Consistent hashing places nodes on a ring and maps keys to the next node. Adding or removing a node moves only its neighboring keys, not all keys.
- A hotspot is one shard taking disproportionate load, often from a popular key or sequential keys. Splitting the range or changing the key spreads load.
- Two-phase commit coordinates atomic writes across shards: prepare on all participants, then commit if all prepared. It blocks when a participant is unreachable.
- A saga splits a cross-shard operation into local transactions with compensating actions for rollback. It avoids blocking but exposes intermediate states.
