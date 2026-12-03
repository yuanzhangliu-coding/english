# System Quality Attributes

Five key system quality attributes and common approaches to implementing them.

## 1. Fault Tolerance

**Goal:** Continue operating even when part of the system fails.

| Implementation | Description |
| --- | --- |
| Multi-node redundancy / Backup | If one node goes down, another takes over. |
| Primary-replica failover | Automatically switch to a replica when the primary node fails. |
| Multiple data replicas | Systems such as Kafka and HDFS store multiple copies of data to reduce the risk of data loss. |
| Circuit breaker | Temporarily stop requests to a failing downstream service to help prevent cascading failures. |
| Bulkhead isolation | Use separate resource pools for different services so that a failure in one does not exhaust resources used by others. |

## 2. Resilience

**Goal:** Recover quickly after a failure occurs.

| Implementation | Description |
| --- | --- |
| Auto-restart / Self-healing | Kubernetes can restart crashed containers and replace failed Pods. |
| Retry mechanism | Retry transient failures with backoff and bounded attempts. |
| Fast rollback | Use CI/CD to quickly roll back a faulty deployment to a previous version. |
| Health checks + Auto-recovery | Detect unhealthy instances and automatically isolate or replace them. |
| Chaos engineering | Deliberately inject controlled failures to test recovery capabilities, using tools such as Netflix Chaos Monkey. |

## 3. Availability

**Goal:** Keep the system accessible when users need it.

| Implementation | Description |
| --- | --- |
| Load balancer | Distribute requests across healthy servers so that one server failure does not make the entire service unavailable. |
| Multi-AZ / Multi-region deployment | Deploy across availability zones to tolerate zone failures; use multiple regions when regional fault tolerance is required. |
| CDN | Serve cached content from nearby edge locations, reducing load on the origin and improving reachability. |
| Blue-green / Rolling deployment | Update the system with minimal or no downtime when configured appropriately. |
| SLA / SLO monitoring and alerting | Monitor availability against service-level objectives and agreements, and alert when thresholds are breached. |

## 4. Reliability

**Goal:** Consistently and correctly complete tasks over the long term.

| Implementation | Description |
| --- | --- |
| Comprehensive testing | Use unit, integration, and end-to-end (E2E) tests to verify functional correctness. |
| Idempotent design | Ensure repeated equivalent requests have the same effect as a single request, avoiding unintended duplicate writes. |
| Transactions / Data consistency | Use transactions for atomic operations and appropriate consistency guarantees to preserve data correctness. |
| Monitoring and alerting | Detect anomalies early so teams can intervene proactively. |
| Canary / Gradual release | Validate new versions with a small subset of users or traffic before wider rollout. |

## 5. Stability

**Goal:** Maintain predictable behavior and consistent response times.

| Implementation | Description |
| --- | --- |
| Rate limiting | Control request rates to prevent the system from being overwhelmed. |
| Graceful degradation | Disable non-critical features during peak load to protect core functionality. |
| Caching | Reduce database load and improve response-time consistency. |
| Connection pool / Thread pool tuning | Prevent resource exhaustion that can cause response-time spikes. |
| Load testing | Identify bottlenecks under high concurrency before they affect production. |
| JVM tuning / GC optimization | Reduce garbage collection (GC) pauses that can cause latency spikes in Java applications. |

## Summary

| Attribute | Key Question | Common Approaches |
| --- | --- | --- |
| **Fault tolerance** | Can the system keep working when components fail? | Redundancy, circuit breakers, bulkhead isolation |
| **Resilience** | Can the system recover quickly after a failure? | Retries, self-healing, rollback |
| **Availability** | Is the system accessible when needed? | Load balancing, multi-AZ / multi-region deployment |
| **Reliability** | Does the system work correctly over time? | Testing, idempotency, monitoring |
| **Stability** | Does the system behave consistently? | Rate limiting, graceful degradation, caching |

