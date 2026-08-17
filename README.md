# Hi, I'm Nikolay 👋

**Software engineer — backend-focused. Recently working on payment systems & distributed backends.**

I'm a software engineer focused on **backend systems**. Most recently I've gone deep on **payment
systems**: idempotent flows, event-driven processing, and the tooling to run and observe them in
production. What I care about across all of it: **correctness under concurrency** — locking, retries,
exactly-once, and graceful failure. I also work full-stack when a project calls for it.

```text
Kotlin · Java · Spring Boot · Kafka · Redis · PostgreSQL · MongoDB · Docker · Kubernetes · Go
```

<p>
  <img alt="Kotlin"     src="https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white">
  <img alt="Java"       src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white">
  <img alt="Spring"     src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white">
  <img alt="Kafka"      src="https://img.shields.io/badge/Apache_Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white">
  <img alt="Redis"      src="https://img.shields.io/badge/Redis-FF4438?style=for-the-badge&logo=redis&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white">
  <img alt="Docker"     src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white">
  <img alt="Kubernetes" src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white">
  <img alt="Go"         src="https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white">
</p>

---

## 🚀 Featured projects

Only 6 repos fit in the pinned section, so here's the fuller picture — grouped by what they demonstrate.

### 💳 Backend & payment systems

| Project | What it shows |
| --- | --- |
| **[payflow](https://github.com/nstoqnov/payflow)** | Kotlin/Spring Boot payments backend. Idempotency, a payment **state machine**, optimistic locking, coroutine-based external calls, and a **transactional outbox → Kafka → idempotent ledger consumer** pipeline. Docker + CI. |
| **[event-store](https://github.com/nstoqnov/event-store)** | Append-only event / audit store on MongoDB. A **unique compound index on `(aggregateId, sequence)`** acts as the concurrency guard — racing duplicate appends get a `409`. |
| **[currency-converter](https://github.com/nstoqnov/currency-converter)** | Kotlin/Spring Boot service integrating an external exchange-rate API: clean layering, a caching decorator, a **Resilience4j circuit breaker with stale-fallback**, and tests at every layer. |

### 🌐 Distributed systems & infrastructure

*Classic system-design building blocks, built and tested rather than just whiteboarded.*

| Project | What it shows |
| --- | --- |
| **[ratelimiter](https://github.com/nstoqnov/ratelimiter)** | Distributed sliding-window rate limiter backed by Redis, using an **atomic Lua script** over a sorted set. Returns `429 + Retry-After`. |
| **[ratelimiter-k8s](https://github.com/nstoqnov/ratelimiter-k8s)** | **Helm chart** deploying the rate limiter + Redis to Kubernetes — liveness/readiness probes, resource limits, ConfigMap, and an HPA. Limit holds across replicas via shared Redis. |
| **[loadbalancer](https://github.com/nstoqnov/loadbalancer)** | Layer-7 reverse proxy / load balancer built from scratch in **Go**'s standard library. Round-robin routing, async TCP health checks, lock-free routing via `sync/atomic`. |
| **[observability-demo](https://github.com/nstoqnov/observability-demo)** | Micrometer custom metrics → **Prometheus → Grafana** dashboard for a payments service. The monitoring side of running services in production. |

### 🧩 Full-stack

| Project | What it shows |
| --- | --- |
| **[auction-platform](https://github.com/nstoqnov/auction-platform)** | Full-stack auction platform (**Spring Boot + React**). Spring Boot backend with JWT + **Google OAuth2**, **Stripe** payment integration, real-time bidding over **WebSockets**, and `@Version` optimistic concurrency. Features shipped end-to-end, front to back. |

---

## 🧰 Tech I reach for

- **Languages:** Java, Kotlin, Go, TypeScript
- **Backend:** Spring Boot, Spring Data, coroutines, REST, WebSockets
- **Frontend:** React, Node.js
- **Data & messaging:** PostgreSQL, MongoDB, Redis, Apache Kafka
- **Infra & ops:** Docker, Kubernetes (Helm), Prometheus, Grafana, GitHub Actions
- **Practices:** idempotency, optimistic locking, transactional outbox, circuit breakers, Testcontainers

---

## 📫 Reach me

- 📧 [stoqnov2n@gmail.com](mailto:stoqnov2n@gmail.com)
- 💼 [LinkedIn](https://www.linkedin.com/in/nikolay-stoyanov-25b845134/)

<sub>Backend systems — full-stack when it helps. Always shipping something.</sub>
