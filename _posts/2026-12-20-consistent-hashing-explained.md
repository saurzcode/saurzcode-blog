---
layout: post
title: "Consistent Hashing: Add a Server, Move Almost Nothing"
date: 2026-12-20
categories: [System-Design, Scalability]
tags: [consistent hashing, distributed systems, sharding, load balancing, system design interviews, scalability]
description: "Why hash(key) % N breaks when servers change, and how a hash ring with virtual nodes moves only 1/N of keys. With a worked example and the interview angle."
---

## The Problem in One Line

**You hash a key to pick a server. Then you add one server — and nearly every key moves.**

- **Naive hashing:** `server = hash(key) % N`. Change N and the answer changes for almost every key.
- **The cost:** caches go cold, shards rebalance for hours, and your "scale-out" becomes an outage.
- **Consistent hashing:** servers and keys live on the same ring; a key belongs to the next server clockwise. Add a server and only the keys in its arc move — about 1/N of them.

Concept 1 of *One Concept a Day* — a byte-size scalability concept, one worked example, one interview angle.

<!--more-->

## 1. Why Modulo Hashing Explodes

Four servers, keys hashed to numbers. `hash(key) % 4` spreads keys evenly. Now add a fifth server:

```
key hash:    101   205   307   412   518   623   729   834
% 4 →         S1    S1    S3    S0    S2    S3    S1    S2
% 5 →         S1    S0    S2    S2    S3    S3    S4    S4
moved?         .     X     X     X     X     .     X     X
```

Six of eight keys changed owner. In general, going from N to N+1 servers remaps roughly **N/(N+1)** of all keys. For a cache, that is a near-total flush. For a sharded database, it is a full data migration — triggered by the routine act of adding capacity.

## 2. The Ring

Put servers and keys on a circle of hash values (say 0 to 2^32 − 1). A key is owned by the **first server clockwise** from the key's position:

```
              S1 (hash 100)
           /                \
   key 950                   key 150 → S2
        |                        |
   S4 (900)                  S2 (300)
        |                        |
   key 450 → S3              key 700 → S4
           \                /
              S3 (500)
```

Add a new server S5 at position 200. Only keys between 100 and 200 change owner (they move from S2 to S5). Every other key keeps its server. Expected movement: **1/(N+1)** of keys — the theoretical minimum, since the new server must take its fair share and nothing more.

Removing a server is symmetric: its arc's keys slide clockwise to the next server. No other keys move.

## 3. Virtual Nodes: Fixing the Lumpy Ring

With one point per server, arcs are uneven — one server can own twice the ring of another, and a dead server dumps its whole load on a single neighbour. The fix: each physical server owns **many points** on the ring (100–200 is typical), called virtual nodes or vnodes.

- **Balance:** with 150 vnodes per server, load imbalance drops to a few percent by the law of large numbers.
- **Failure spread:** a dead server's arcs scatter across all survivors, not one.
- **Weighted capacity:** a bigger server simply gets more vnodes.

## 4. Where You've Seen This

- **Amazon Dynamo (2007 paper):** the ring + vnodes design that made consistent hashing famous; DynamoDB's partitioning descends from it.
- **Apache Cassandra:** token ring with vnodes; adding a node streams only the ranges it now owns.
- **Memcached clients, CDNs, load balancers:** consistent hashing keeps cache affinity when the backend pool changes.

## The Interview Angle

When an interviewer asks "how do you shard X?", the expected arc is: naive modulo → remapping catastrophe → ring → vnodes → "and what happens when a node dies mid-rebalance?" Have the numbers ready: modulo moves ~N/(N+1) of keys; the ring moves ~1/(N+1). That single contrast is the concept.

Three self-checks:

1. With 10 servers, roughly what fraction of keys move when an 11th joins — under modulo hashing, and under consistent hashing? *(~91% vs ~9%.)*
2. Why do vnodes help when a server dies, beyond just balancing load? *(Its ranges spread across many survivors instead of crushing one neighbour.)*
3. Your ring has 3 servers and one is twice as powerful. How do you reflect that? *(Give it roughly twice the vnodes.)*

## The One-Sentence Version

Consistent hashing puts servers and keys on one ring so that adding or removing a server remaps only the keys in one small arc — about 1/N — instead of nearly everything.

Tomorrow's concept: quorum reads and writes — why R + W > N is the whole of tunable consistency.

---

*One Concept a Day: a byte-size scalability or system-design concept, one worked example, one interview angle. Built to be re-read before interviews.*

## References

- DeCandia et al., "Dynamo: Amazon's Highly Available Key-value Store" (SOSP 2007)
- Karger et al., "Consistent Hashing and Random Trees" (STOC 1997)
- Apache Cassandra documentation — token ring and virtual nodes
