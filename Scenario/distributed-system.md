# Distributed Services and Systems

## 1. Review and Refine Your Understanding

Your understanding is mostly correct. The main refinement is: **a distributed service does not necessarily use a load balancer, and distribution does not automatically guarantee scalability or high availability.**

### Definition

Your idea is right: components run on different computers, communicate over a network, and work together to provide a service.

A more precise version:

> A distributed service is a service whose work is performed by multiple processes running on different computers. These processes communicate over a network and cooperate to provide functionality to users or other services.

A load balancer is common when multiple instances handle incoming requests, but it is **not required**. Components might communicate directly or through a message queue.

Also, “distributed” does not necessarily mean “microservices.” A single application replicated across several machines can be distributed too.

### Problems It Tries to Solve

Your two points are correct, with some conditions:

- **Scalability:** One machine has limited CPU, memory, storage, and network capacity. Multiple machines can share the workload.
- **High availability:** If one instance fails, another can continue serving requests—**provided that redundancy and failover are properly designed**.

### Problems It Introduces

Your point about complexity is correct. More specifically:

> Managing multiple services and nodes increases operational complexity. Network communication also introduces latency, partial failures, and challenges in keeping data consistent.

## 2. What Problems Does Distribution Try to Solve?

| Problem | How distribution can help |
|---|---|
| One machine cannot handle enough traffic | Spread requests across multiple machines |
| One machine cannot store or process enough data | Partition data and processing across machines |
| A machine failure stops the service | Maintain redundant instances and fail over |
| Users are far from the server | Deploy services closer to users |
| Different components have different workloads | Scale those components independently |

**Important:** Adding machines helps only if the work can be divided effectively. A shared database, for example, may remain the bottleneck.

## 3. What New Problems Does It Bring?

### A. Partial Failures and Uncertain Outcomes

In a distributed system, one component can fail while others remain healthy.

Suppose service A sends a payment request to service B and gets a timeout. A cannot immediately know whether:

- B never received the request;
- B received it but failed;
- B completed the payment, but the response was lost.

Retrying blindly could charge the customer twice. This is why **idempotency**—making repeated requests have the same effect as one request—is important.

### B. Network Latency and Communication Failures

A network call is slower and less reliable than a local function call.

You need timeouts, carefully controlled retries, and often circuit breakers. Excessive retries can make an overloaded service even worse.

### C. Data Consistency and Coordination

If several machines hold copies of the same data, those copies may temporarily disagree.

For example:

> A customer updates their address, but another server still returns the old address.

You must decide how much temporary inconsistency is acceptable and how updates should propagate. Transactions across multiple services are also harder to manage.

### D. Operational Complexity

You now need to manage:

- Deployment and compatible versions
- Service discovery and configuration
- Logs, metrics, and distributed tracing
- Network security and authentication
- Capacity, infrastructure costs, and recovery

A request that once stayed inside one process may now cross several services, making debugging harder.

## 4. An Example

Start with an online store running on one machine:

```text
Users → Application → Database
```

To handle more traffic and tolerate application-instance failures:

```text
                   ┌→ Application A ─┐
Users → Load balancer                 ├→ Database
                   └→ Application B ─┘
```

This distributes application traffic, but **the database is still a potential bottleneck and single point of failure**.

Adding database replicas or partitioning can help—but introduces replication, consistency, and failover challenges.

## 5. A Polished Version of Your Answer

### What Is a Distributed Service?

A distributed service runs across multiple computers. Its components communicate over a network and work together to serve users or other services. A load balancer may distribute requests among service instances.

### What Problems Does It Try to Solve?

It can improve scalability by distributing workloads beyond the capacity of a single machine. It can also improve availability through redundancy and failover.

### What New Problems Does It Introduce?

It increases development and operational complexity. It also introduces network latency, partial failures, data consistency challenges, and more difficult debugging.

## 6. Problems by Distributed Architecture

The problems depend on how services, data, and communication are distributed. The following patterns can be combined; they are not mutually exclusive.

### A. Multiple Instances of One Service with a Shared Database

```text
                  ┌→ Service instance A ─┐
Load balancer ────┤                      ├→ Shared database
                  └→ Service instance B ─┘
```

**Goal:** Handle more requests and survive an application-instance failure.

**Main problems:**

- The database can remain a bottleneck and, without redundancy, a single point of failure.
- Concurrent requests can conflict—for example, two requests trying to buy the last item.
- State stored only in one instance, such as a local session or cache, is not automatically available to other instances.
- Database connections can be slow or fail; a timeout may leave a transaction's outcome uncertain.

**Typical approaches:** Database transactions, constraints and appropriate locking; external session storage or stateless instances; database redundancy; safe retries.

**Important distinction:** Multiple application instances do not automatically create multiple copies of database data. A shared database simplifies consistency, but it does not eliminate concurrency problems.

### B. Different Services with a Shared Database

```text
Order service ────┐
                 ├→ Shared database
Payment service ─┘
```

**Goal:** Separate application responsibilities while keeping data centralized.

**Main problems:**

- Services become coupled through tables and schema changes.
- If multiple services write the same data, ownership and business rules can become unclear.
- Heavy queries or locks from one service can affect the others.
- A database outage can affect every service that depends on it.

**Typical approaches:** Clear table ownership, backward-compatible schema changes, controlled database access, and query and capacity management.

**Transaction boundary:** One database transaction can cover multiple tables when one transaction owner performs the work. Separate service calls do not automatically share that transaction, even when the services use the same database.

### C. Different Services with Their Own Databases

```text
Order service   → Order database
      ↕ network
Payment service → Payment database
```

**Goal:** Give services independent data ownership, deployment, and scaling.

**Main problems:**

- Business operations span separate transactions: payment might succeed while the order update fails.
- Copies of information across services may become temporarily inconsistent.
- Cross-service queries and reporting are harder.
- Synchronous calls introduce latency and can propagate failures.

**Typical approaches:** Sagas and compensating actions, transactional outboxes, idempotency, reconciliation, and carefully designed timeouts and retries.

### D. Services Communicating Through Messages or Events

```text
Order service → Message broker → Inventory service
                              → Notification service
```

**Goal:** Decouple services, buffer traffic spikes, and process work asynchronously.

**Main problems:**

- Messages may be delivered more than once, depending on delivery guarantees.
- Ordering is not necessarily guaranteed across all messages.
- Consumers may fall behind, so business state updates are delayed.
- Updating a database and publishing an event can fail independently.
- Failed messages need recovery, and event formats must evolve safely.

**Typical approaches:** Idempotent consumers, transactional outboxes, ordering within a key or partition, retries, dead-letter queues, and backlog monitoring.

### E. Replicated or Sharded Databases

**Replication** copies data across nodes for availability or read scaling. **Sharding** splits data across nodes for storage and workload scaling.

**Main problems:**

- Replication can introduce stale reads, failover complexity, and coordination during network partitions.
- Sharding introduces uneven load, difficult cross-shard queries and transactions, and data movement during rebalancing.

**Typical approaches:** Choose consistency guarantees deliberately; use the database's supported replication, failover, and transaction mechanisms; design shard keys carefully.

### How to Analyze Any Model

Ask these questions:

1. Where is the data, and who owns it?
2. Where does a transaction begin and end?
3. Which operations cross a network boundary?
4. What happens if one component fails or a response is lost?
5. What is the bottleneck or single point of failure?

## Key Takeaway

> Distributed systems introduce two core technical challenges: maintaining consistency across machines and handling slow or unreliable network communication. They also increase operational complexity.

**The central trade-off:** distribution can provide greater capacity and resilience, but you must manage unreliable communication and coordination between machines.


Instead of running everything on one server, work is spread across many nodes. This provides:

Scalability — add more nodes to handle more load
Fault tolerance — if one node fails, others continue
High availability — no single point of failure
Performance — requests can be handled in parallel


What does belong in a distributed systems discussion:

Node coordination & communication
CAP theorem & consistency models
Fault tolerance & replication
Consensus algorithms (Raft, Paxos)
Distributed transactions
Clock synchronization & ordering of events