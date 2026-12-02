<p align="center">
  <img src="assets/icon.svg" width="120" alt="Microservice Architecture icon"/>
</p>

<h1 align="center">🧩 Microservice Architecture Training</h1>

<p align="center">
  <em>Training notes and reference material on designing, building, deploying and monitoring microservices with Spring Boot, Spring Cloud, Angular, GitLab and Jenkins.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Architecture-Microservices-0ea5e9" alt="Architecture"/>
  <img src="https://img.shields.io/badge/Spring%20Boot-2.x-6db33f?logo=springboot&logoColor=white" alt="Spring Boot"/>
  <img src="https://img.shields.io/badge/Spring%20Cloud-Config%20%7C%20Eureka%20%7C%20Gateway-6db33f?logo=spring&logoColor=white" alt="Spring Cloud"/>
  <img src="https://img.shields.io/badge/Angular-11-dd0031?logo=angular&logoColor=white" alt="Angular"/>
  <img src="https://img.shields.io/badge/Java-11-007396?logo=openjdk&logoColor=white" alt="Java"/>
  <img src="https://img.shields.io/badge/PostgreSQL-database-4169e1?logo=postgresql&logoColor=white" alt="PostgreSQL"/>
  <img src="https://img.shields.io/badge/Jenkins-CI%2FCD-d24939?logo=jenkins&logoColor=white" alt="Jenkins"/>
  <img src="https://img.shields.io/badge/Prometheus-monitoring-e6522c?logo=prometheus&logoColor=white" alt="Prometheus"/>
  <img src="https://img.shields.io/badge/Grafana-dashboards-f46800?logo=grafana&logoColor=white" alt="Grafana"/>
</p>

---

## 📖 Table of Contents

- [About](#-about)
- [Course Materials](#-course-materials)
- [Curriculum](#-curriculum)
- [Architecture Overview](#-architecture-overview)
- [Service Discovery Patterns](#-service-discovery-patterns)
- [Technology Stack](#-technology-stack)
- [Branching & Deployment Workflow](#-branching--deployment-workflow)
- [Observability](#-observability)
- [Glossary](#-glossary)
- [License](#-license)

---

## 🎯 About

This repository holds the training material for a two-day **Microservice Architecture** course. It explains what microservices are, when to use them, how the services find and talk to each other, and how they are built, deployed and monitored in a real project.

The course was delivered by **IBCS-PRIMAX Software (Bangladesh) Ltd.**, Strengthening Digital Processing of Projects (SDPP) team.

---

## 📚 Course Materials

| # | File | Session | Content |
|---|------|---------|---------|
| 📄 | `01.Microservice Architecture Training.pdf` | Day 1 (25 slides) | Architecture concepts, Spring Cloud Config, Eureka, API Gateway, OpenFeign, inter-service communication, tooling, Jenkins CI/CD, Zipkin, Prometheus & Grafana |
| 📄 | `02.Microservice Architecture Training.pdf` | Day 2 (11 slides) | GitLab branching, service discovery with API Gateway, discovery patterns, JWT authorization, Single Sign-On, hands-on practice |

---

## 🗺️ Curriculum

### 🗓️ Day 1: Foundations and Tooling

1. 🏗️ **Introduction to Microservices Architecture**
2. ⚙️ **Spring Cloud Config Server**: centralised configuration
3. 🔎 **Eureka (Service Registry)**: service registration and discovery
4. 🚪 **API Gateway Server**: single entry point for clients
5. 🔗 **OpenFeign**: declarative API-to-API calls
6. 📨 **Inter-Service Communication**: REST, gRPC, Kafka, RabbitMQ
7. 🛠️ **Development Technologies and Tools**
8. 🚀 **Jenkins Deployment (CI/CD)**
9. 🔍 **Zipkin and Grafana**: distributed tracing and dashboards
10. 📊 **Prometheus and Grafana**: metrics and alerting

### 🗓️ Day 2: Practice and Deployment

1. 🌿 **GitLab Branch Management**
2. 🧭 **Service Discovery with API Gateway**
3. 🧬 **Types of Service Discovery Pattern**
4. 🔐 **Authorization: JWT Token Flow**
5. 🔑 **Single Sign-On (SSO) for SDPP**
6. 💻 **Practical Training**: GitLab, Angular, CI/CD with Jenkins, Spring Boot, deployment

---

## 🏛️ Architecture Overview

### 🧱 Monolith vs. Microservices

| 🔍 Aspect | 🏢 Monolithic | 🧩 Microservices |
|-----------|---------------|------------------|
| 🛠️ Technology stack | One stack for the whole application | Different stacks per service |
| 📈 Scalability | Harder to scale as a whole | Scale individual services |
| 🚢 Deployment | Single unit | Each service deploys independently |
| 🗄️ Data | Usually one shared database | Each service can own its database |
| 🧪 Testing | Simpler end-to-end | Harder; needs integration and contract tests |
| 🔗 Communication | In-process calls | Network calls (HTTP, gRPC, messaging) |

### 🌐 Sample Domains

- 🛒 **E-Commerce**: User, Product, Order, Payment services
- 🏦 **Banking**: Account, Loan, Notification, Transaction services
- 🏥 **Hospital Management**: Patient Registration, Appointment, Medical History, Billing services

### 🧭 Monolith vs. SOA vs. Microservices

- 🏢 **Monolithic**: one application built and deployed as a single unit.
- 🔌 **SOA (Service-Oriented Architecture)**: reusable components designed as independent services that can be reused and connected over a network.
- 🧩 **Microservices**: small, independently deployable services, each with its own responsibility and, where needed, its own database.

### ✅ Advantages and ⚠️ Disadvantages

| ✅ Advantages | ⚠️ Disadvantages |
|---------------|------------------|
| 📈 Easy to scale | 🔀 Complex communication |
| ⚡ Faster development | 🧪 Harder to test |
| 🧰 Technology flexibility | 🛠️ DevOps complexity |

### 📡 Synchronous vs. Asynchronous Communication

| | 🔄 Synchronous (REST, gRPC) | 📬 Asynchronous (Kafka, RabbitMQ) |
|---|---|---|
| How it works | The caller waits for a response | The sender publishes a message and moves on |
| Typical use | Queries and immediate results | Events, background work, decoupling |

---

## 🔎 Service Discovery Patterns

Services register with **Eureka** (or another registry such as Consul). The **API Gateway** uses the registry to route requests to the right instance.

### 1️⃣ Client-Side Discovery (Self-Registration)

The client asks the registry for a service instance and calls it directly.

```
Client ──► Service Registry (Eureka) ◄── register ── PPS / RMS / NPM / GRM
  │
  └──► API Gateway ──► PPS Service
                   ├─► RMS Service
                   ├─► NPM Service
                   └─► GRM Service
```

### 2️⃣ Server-Side Discovery

The client calls a load balancer or gateway. The gateway queries the registry and forwards the request.

```
Client ──► API Gateway ──► Service Registry (Eureka)
                │
                ├──► PPS Service
                ├──► RMS Service
                ├──► NPM Service
                └──► GRM Service
```

**Gateway process flow:**

1. 📱 Client sends a request to the API Gateway.
2. 🔎 Gateway queries the service registry.
3. ➡️ Gateway routes the request to a healthy service instance.

---

## 🛠️ Technology Stack

| Layer | Technology |
|-------|------------|
| ☕ Language | Java 11, TypeScript, JavaScript, SQL |
| 🅰️ Frontend | Angular 11, Angular Material, Tailwind CSS, HTML, CSS |
| 🍃 Backend | Spring Boot 2, Spring Cloud (Config, Eureka, Gateway, OpenFeign), JWT / OAuth2 |
| 🐘 Database | PostgreSQL |
| 🧑‍💻 IDE and tools | IntelliJ IDEA, VS Code, DBeaver |
| 🦊 Source control | GitLab |
| 🤖 CI/CD | Jenkins |
| ☸️ Runtime | Kubernetes (production) |
| 📡 Messaging | Kafka, RabbitMQ |
| 🔭 Tracing | Zipkin |
| 📈 Monitoring | Prometheus, Grafana |

---

## 🌿 Branching & Deployment Workflow

```
 feature/<task-name>  ──►  development  ──►  test  ──►  training  ──►  k8s (production)
   (developer branch)       (merge all)    (merge all)  (training server)  (Kubernetes server)
```

1. 🌱 **Developer branch**: create one branch per task (e.g. `feature/login-form`).
2. ⬇️ **Pull updated code**: before opening a merge request, pull the latest `development` into your branch.
3. 🔀 **Merge request → development**: all merge requests land here first.
4. 🧪 **Merge development → test**: test branch holds code that is ready for QA.
5. 🏋️ **Merge test → training**: deploys to the training server.
6. 🚀 **Merge test → k8s**: after successful testing, promote to the Kubernetes production branch.

Jenkins can deploy a specific service on demand, so a single service can be released without redeploying the whole system.

---

## 📈 Observability

| Tool | Role | Use it to |
|------|------|-----------|
| 🔍 **Zipkin** | Distributed tracing | Follow a request across services and find the slow one |
| 📊 **Prometheus** | Metrics collection and storage | Track CPU, memory, network and set threshold alerts (e.g. CPU > 90%) |
| 📉 **Grafana** | Dashboards and visualisation | Build graphs, charts and alerts on top of Prometheus or other data sources |

---

## 📘 Glossary

| Term | Meaning |
|------|---------|
| 🧩 **Microservice** | A small, independently deployable service that owns one business capability |
| ⚙️ **Config Server** | Centralised, environment-aware configuration read from Git or the file system |
| 🔎 **Service Registry** | Directory where services register and are looked up (Eureka) |
| 🚪 **API Gateway** | Single entry point that routes, load-balances and secures client requests |
| 🔗 **OpenFeign** | Declarative HTTP client for calling other services |
| 🎫 **JWT** | JSON Web Token used to prove identity and permissions between services |
| 🔑 **SSO** | Single Sign-On: sign in once and access several applications |

---

## 🤝 Contributing

1. Create a branch for your change.
2. Update the relevant document or diagram.
3. Open a merge request for review.

---

## 📄 License

No license has been specified yet. Until one is added, the materials are shared for training use within IBCS-PRIMAX Software (Bangladesh) Ltd.
