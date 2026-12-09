## Distributed Systems — Learning Roadmap

Totally understandable. The subject is genuinely wide and deep. The key is to learn it **in dependency order** — each stage builds on the previous one.

---

### How to Read This Map

```
[ Stage ] → depends on the stage above it
★ = we already covered this
```

---

### Stage 0 — Prerequisites
> Before anything else. If these are shaky, distributed systems will feel like magic.

- [ ] How the network works (TCP/IP, what a packet is, latency vs bandwidth)
- [ ] What a process is, what a thread is
- [ ] Basic concurrency — race conditions, locks, deadlocks (single machine first)

---

### Stage 1 — What Is a Distributed System ★
> The "why does this exist and what makes it different" stage.

- [x] Definition & fundamental properties (no shared memory, no global clock, partial failure)
- [x] Why it's hard — the Two Generals Problem
- [x] Partial failure vs total failure

---

### Stage 2 — Node Communication ★
> How nodes talk to each other. Everything else depends on this.

- [x] Synchronous vs asynchronous communication
- [x] RPC — what it is, why it's deceptive
- [x] Communication patterns (request-reply, pub-sub, fire-and-forget)
- [x] Failure detection & heartbeats

---

### Stage 3 — Time & Event Ordering
> Without a shared clock, how do you know what happened first?

- [ ] Why physical clocks are unreliable across nodes
- [ ] Lamport clocks — logical ordering of events
- [ ] Vector clocks — causal ordering
- [ ] "Happened-before" relationship

---

### Stage 4 — Consistency & the CAP Theorem
> The most important theoretical foundation. Everything in data systems traces back here.

- [ ] What consistency means in a distributed context
- [ ] CAP theorem — the core trade-off
- [ ] Consistency models: strong → causal → eventual
- [ ] Real-world examples of each trade-off

---

### Stage 5 — Replication & Fault Tolerance
> How systems survive node failures.

- [ ] Why we replicate data
- [ ] Replication strategies: synchronous vs asynchronous
- [ ] Leader-Follower replication
- [ ] Quorum reads & writes
- [ ] What happens when a replica falls behind (replication lag)

---

### Stage 6 — Consensus Algorithms
> How a group of nodes agrees on something despite failures. The hardest topic — save it for here.

- [ ] The consensus problem — why it's hard
- [ ] Paxos — the original algorithm (conceptual understanding)
- [ ] Raft — the readable alternative (understand this one in detail)
- [ ] How consensus powers leader election & replicated logs

---

### Stage 7 — Distributed Transactions
> How you atomically write to data on multiple nodes.

- [ ] Why single-node ACID doesn't cross node boundaries
- [ ] Two-Phase Commit (2PC)
- [ ] Its failure modes (blocking on coordinator crash)
- [ ] Three-Phase Commit (3PC) as an improvement
- [ ] When to avoid distributed transactions entirely

---

### Stage 8 — Coordination Patterns
> Practical primitives built on top of consensus.

- [ ] Distributed locks
- [ ] Leader election in practice
- [ ] Barrier synchronization
- [ ] Coordination services: ZooKeeper & etcd

---

### Stage 9 — Observability in Distributed Systems
> How you understand what's happening across nodes.

- [ ] Why single-node logging is not enough
- [ ] Distributed tracing — trace IDs, spans
- [ ] Metrics & health signals
- [ ] Tools: OpenTelemetry, Jaeger (conceptual)

---

### Stage 10 — Real Systems (Apply Everything)
> See how real systems make the trade-offs you've learned.

- [ ] A distributed database (e.g. Cassandra — AP system)
- [ ] A consensus-based store (e.g. etcd / ZooKeeper — CP system)
- [ ] A distributed log (e.g. Kafka — ordering, replication, fault tolerance)
- [ ] How k8s itself is a distributed system

---

## Visual Overview

```
Stage 0: Network & Concurrency basics
    ↓
Stage 1: What is a distributed system ★
    ↓
Stage 2: Node Communication ★
    ↓
Stage 3: Time & Event Ordering
    ↓
Stage 4: CAP Theorem & Consistency
    ↓
Stage 5: Replication & Fault Tolerance
    ↓
Stage 6: Consensus (Raft / Paxos)
    ↓
Stage 7: Distributed Transactions
    ↓
Stage 8: Coordination Patterns
    ↓
Stage 9: Observability
    ↓
Stage 10: Real Systems
```

---

## Where You Are Now

You have completed **Stage 1 and Stage 2**. The natural next step is **Stage 3 — Time & Event Ordering**, which directly flows from the communication problems we just discussed.

Want to continue there?