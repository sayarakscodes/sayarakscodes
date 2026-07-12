# Hi, I'm Sayam Rakshit

### Backend Engineer building reliable distributed systems at scale

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Sayam_Rakshit-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sayamrakshit)
[![Email](https://img.shields.io/badge/Email-sayam.samsung1611%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:sayam.samsung1611@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-sayarakscodes-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/sayarakscodes)

</div>

---

## About me

I am a backend engineer with **4 years of experience** designing, building, and operating enterprise-grade microservices and distributed systems.

- Currently building real-time transaction platform services at **CRED**
- Previously built warehouse fulfillment systems at **Zepto** and cloud infrastructure at **Oracle**
- Worked on an OCI API Gateway platform operating at **5M QPS across 25 clusters**
- Strong production experience with **Go, Java, Kafka, Kubernetes, Temporal, Redis, and PostgreSQL**
- Interested in distributed systems, workflow engines, event-driven architecture, developer tooling, and reliability engineering
- Open-source author of **Replay Gate**, a CI guard for Temporal workflow non-determinism

## Selected engineering impact

| Area | Impact |
|---|---|
| Distributed ingestion | Eliminated OpenSearch version conflicts from **248K/hour to zero** using event aggregation and partition-based ordering |
| Warehouse fulfillment | Designed a task-routing subsystem that improved worker throughput by **~20%** and reduced downstream auto-cancellations by **~30%** |
| Cloud infrastructure | Built and operated a multi-tenant API Gateway PaaS serving **5M QPS** with sub-200ms latency |
| Java performance | Reduced backup configuration time by **87%**, from 2 hours to 15 minutes, using parallel execution |
| API optimization | Reduced Data Guard API latency by **70%** through caching and database-query optimization |

## Featured project

### [Replay Gate](https://github.com/sayarakscodes/replay-gate)

A CI safety gate for Temporal that replays sampled workflow histories against new worker builds before deployment.

**What it does:**

- Detects workflow non-determinism before production rollout
- Replays histories concurrently through a deterministic Go worker pool
- Produces event-level divergence diagnostics instead of opaque replay errors
- Suggests versioning patches for replay-safe workflow changes
- Supports CLI and GitHub Actions integration
- Scrubs workflow payloads before writing sampled histories to disk

**Built with:** Go, Temporal SDK, GitHub Actions, SARIF

## Technology stack

### Languages

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)

### Backend and distributed systems

![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Temporal](https://img.shields.io/badge/Temporal-141414?style=flat-square)
![gRPC](https://img.shields.io/badge/gRPC-244C5A?style=flat-square)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)

### Cloud and infrastructure

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

### Databases and observability

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Cassandra](https://img.shields.io/badge/Cassandra-1287B1?style=flat-square&logo=apachecassandra&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)

## What I work on

```text
Distributed systems       Event-driven architecture
High-throughput APIs      Workflow orchestration
Concurrency and scaling   Reliability and observability
Developer tooling         Production incident automation
```

## Current interests

- Safer deployments for long-running distributed workflows
- Kafka ordering, aggregation, and idempotent event processing
- AI-assisted developer productivity and incident response using MCP
- High-performance Go services and concurrent systems

---

<div align="center">

### Building backend systems that remain predictable under scale, concurrency, and failure.

[Connect on LinkedIn](https://www.linkedin.com/in/sayamrakshit) · [View Replay Gate](https://github.com/sayarakscodes/replay-gate) · [Email me](mailto:sayam.samsung1611@gmail.com)

</div>
