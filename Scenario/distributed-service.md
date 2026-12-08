# Distributed Systems, Microservices, and Cloud Deployment

## 1. Why Use Distributed Systems?

A single machine may be sufficient when traffic is low and occasional downtime is acceptable.

Two major reasons to distribute a system are:

- **Scalability:** Handle more requests and data.
- **High availability:** Keep serving users when a machine fails.

Distributing components alone does **not** guarantee availability—you also need redundancy and failover.

## 2. Distributed Systems vs. Microservices

- **Distributed system:** Multiple computers communicate and work together.
- **Microservices:** An application is organized into independently deployable services with distinct business responsibilities.

**Microservices typically form a distributed system, but a distributed system does not have to use microservices.** A monolith running across several servers is an example.

## 3. How to Implement Them

- **Distributed monolith:** Run multiple copies of one application behind a load balancer.
- **Microservices:** Build separate applications—for example, product, order, and payment services—that communicate through APIs or messages.

Common technologies include Spring Boot, PostgreSQL, Nginx, Docker, and optionally Kubernetes or messaging tools.

## 4. IaaS, PaaS, and SaaS

| Model | Main idea |
|---|---|
| **IaaS — Infrastructure as a Service** | Rent infrastructure; manage the application environment yourself |
| **PaaS — Platform as a Service** | Deploy your application; the provider manages much of the underlying platform |
| **SaaS — Software as a Service** | Use a ready-made application |

IaaS and PaaS can both host distributed systems and microservices.

## 5. Deployment and Scaling

- **With PaaS:** Deployment and scaling may be one command or a UI action.
- **Without PaaS:** You provision servers, deploy applications, configure routing, and check health yourself—or automate these tasks.

**Without PaaS does not mean without automation.** Tools such as Terraform, Ansible, CI/CD, and Kubernetes can help.

## 6. Cost Considerations

PaaS may have a higher cloud bill than basic servers, but it can reduce engineering and operations work.

**Compare total cost and equivalent availability—not just server prices.**

A middle-ground approach is:

> Cloud servers + managed database + cloud load balancer.

## 7. Docker and Image Storage

Docker does **not** require a paid image registry.

You can:

- Build images directly on the server.
- Transfer image files manually.
- Use a registry for convenient distribution.

A **Git repository stores source code**; a **container registry stores images**. Images still consume storage and may incur transfer costs.

## Main Takeaway

You can achieve scalability and high availability without immediately adopting microservices, Kubernetes, or a full PaaS platform.
