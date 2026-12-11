# Vadim Evteev

**Senior Java Backend Engineer**

evteewadim@gmail.com · [linkedin.com/in/evteevvadim](https://linkedin.com/in/evteevvadim) · [t.me/vadimevteev](https://t.me/vadimevteev)<br>
Remote · Full-time or B2B contract · Open to relocation

## About

Senior Java Backend Engineer with 8 years in backend engineering, 7 of them building and modernizing distributed Java systems and microservices in FinTech, AdTech, and e-commerce. Core stack: Java 8–21, Spring Boot and WebFlux, Kafka, PostgreSQL, Redis, Kubernetes; focused on backend performance, reliability, and observability.

- Led a C#-to-Java service migration: the new service met its load-test target of 1,400 RPS (4x the legacy service's 350 RPS) and ran in production at 300+ RPS per pod with 48 ms P99.
- Cut P99 latency from 150 ms to 60 ms in a distributed system of 6+ services; built transactional Kafka processing with idempotent consumers and an outbox for bank card issuance flows.
- Covered for the Team Lead of a 4–6 engineer team during absences and mentored junior engineers.
- Since 2025, independently designing and shipping to production client backend products on Node.js/TypeScript with LLM integrations: queues, idempotent webhook pipelines, outbox, RAG on PostgreSQL.

## Work Experience

### Independent Software Engineer | Client Products and AI Integration for Business | Aug 2025 — Present

- **Business Honest** — a CRM and AI sales-enablement platform for a business school, in production, tracking 50+ of the school's clients and 200+ recorded sales calls. Built and operate a multi-tenant Fastify/PostgreSQL core service with server-side sessions, RBAC, pg-boss background jobs, and an audit trail.
- Integrated Zoom through Server-to-Server OAuth and signed webhooks with idempotent call synchronization and event deduplication; LLM generation with RAG and grounding guardrails runs as persistent queue jobs with idempotency keys and retries.
- **Learning platform for the same business school** — a paid 21-day online program launched in December 2026: participant app, tiered access paid through GetCourse, curator console; Node.js, SQLite.
- **AI bot for an offline music school** — a first-line assistant in Instagram Direct on Cloudflare Workers and Supabase, made reliable with PGMQ queues, an outbox, per-lead concurrency control, and bounded retries: 625 leads in four months; median first response cut from about 2.5 hours to about 1 minute, 97% of first replies within 5 minutes (4% before the bot).
- **Wedroom** — a multi-tenant SaaS for wedding agencies on Next.js, Fastify, tRPC, Prisma, and PostgreSQL, in production with the first agency since November 2026.

**Stack:** TypeScript, JavaScript, Node.js, Fastify, PostgreSQL, pgvector, pg-boss, PGMQ, Supabase, Cloudflare Workers, Next.js, Docker, OpenRouter, Claude API, Zoom API, Instagram Graph API, Telegram Bot API

### Senior Software Engineer | LINEATE — ad-serving platform (AdTech, SSP/DSP) | Jun 2024 — Aug 2025

- Led and implemented the migration of a legacy C# service to Java and Spring WebFlux. The architecture was designed for an expected 10x growth in request rate and JSON payload volume; load tests confirmed the target throughput of 1,400 RPS, 4x the legacy service's 350 RPS.
- Operated the service across two regions and eight pods; production performance reached 300+ RPS per pod at 48 ms P99. Designed the rollout — Blue-Green and Rolling Update with feature flags — delivered through ArgoCD.
- Chose REST over gRPC after analyzing migration cost and observability requirements; replaced chains of sequential REST requests with a single GraphQL endpoint, reducing client round trips and simplifying frontend integration.
- Introduced centralized Redis full-response caching to reduce database load; used Virtual Threads for a blocking workload and removed memory hotspots through profiling and JVM tuning.
- Delivered ad-serving features in the DSP and SSP engines — product-ads auction, slot-level re-ranking, publisher and placement targeting, database-driven feature flags — from technical design document to production release.
- Ran Gatling capacity and latency tests for a 10x-scale initiative, benchmarked Protobuf against JSON for click messages, and set up Datadog dashboards and service metrics.
- Covered for the Team Lead of a 4–6 engineer team during absences: technical coordination, architectural decisions, and rollout planning.

**Stack:** Java 21, Spring WebFlux, Project Reactor, Kafka, PostgreSQL, Redis, Docker, Kubernetes, ArgoCD, Prometheus, Grafana, Datadog, Gatling, CI/CD

### Software Engineer | EPAM Systems — GoDaddy | Jul 2022 — Jun 2024

- In a distributed system of 6+ Java services, reduced P99 latency from approximately 150 ms to 60 ms (60%) by eliminating N+1 ORM bottlenecks and optimizing data-fetching patterns.
- Improved critical SQL query performance by 40% through schema changes and targeted indexing.
- Introduced Kafka-based asynchronous communication and improved observability with ELK and OpenTelemetry, reducing detection and incident investigation time.
- Decomposed and migrated critical modules from a legacy C# service to Java microservices.

**Stack:** Java 11–17, Spring Boot, Spring MVC, Spring Cloud, DynamoDB, AWS, Elasticsearch, Kafka, Docker, Kubernetes, OpenTelemetry, JWT, SonarQube, Jenkins, GitHub Actions

### Chief Software Engineer | SBERBANK (FinTech) | Sep 2021 — Jun 2022

- Implemented Kafka transactions with transactional producers and offset commits, together with idempotent consumers and outbox handling for database side effects; preserved strict ordering and prevented duplicate processing in payroll card-issuance workflows.
- Built a reusable audit library with Spring AOP, adopted across 4+ team services to provide a unified compliance trail and remove duplicated audit logic.
- Mentored junior engineers on distributed-systems patterns, architectural decisions, and clean-code practices.

**Stack:** Java 8/11, Spring Boot, Spring Data, AOP, Hibernate, Liquibase, Apache Kafka, PostgreSQL, OpenShift, Docker, Maven, JUnit, Mockito, SonarQube, Jenkins

### Java Software Engineer | Reliability Technologies (FinTech / HealthTech) | Oct 2018 — Aug 2021

- Developed backend services and REST APIs for mobile and web CRM applications used by corporate banking clients, including Bank Otkritie.
- Designed microservice architecture and data models from scratch and implemented RabbitMQ-based messaging between services.
- Automated deployment and quality controls with Jenkins and SonarQube and contributed to code reviews and legacy-system improvements.

**Stack:** Java 8, Spring Boot, Spring AOP, RabbitMQ, PostgreSQL, MySQL, Docker, Jenkins, Swagger, Git, SonarQube

## Skills

- **Java:** Java 8–21, concurrency, Virtual Threads, JVM profiling, GC tuning
- **Frameworks:** Spring Boot, Spring WebFlux, Spring MVC, Spring Data, Spring Security, Spring AOP, Hibernate, Liquibase
- **Data and Messaging:** PostgreSQL, MySQL, DynamoDB, Redis, Elasticsearch, Apache Kafka, RabbitMQ
- **Cloud and CI/CD:** AWS, Docker, Kubernetes, OpenShift, ArgoCD, Jenkins, GitHub Actions, Prometheus, Grafana, OpenTelemetry
- **Architecture and APIs:** Distributed systems, event-driven architecture, idempotency, failure handling, REST, SOAP, GraphQL, gRPC, OpenAPI
- **Testing:** JUnit 5, Mockito, integration and load testing, SonarQube
- **Additional Product Stack:** TypeScript, JavaScript, Node.js, Fastify, React, Next.js, tRPC, Prisma, Cloudflare Workers, Supabase
- **AI and Product Integrations:** RAG, hybrid search (pgvector + Full-Text Search), LLM evaluation on labeled data, prompt engineering, LLM guardrails, structured LLM outputs, OpenRouter, OpenAI API, Claude API

## Education

**Belgorod State University** — Master's Degree in Information Systems and Technologies, 2020<br>
Institute of Engineering and Digital Technologies

## Languages

English — Advanced (C1)
