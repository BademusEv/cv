# Vadim Evteev

**Senior Backend & AI Engineer**

evteewadim@gmail.com · [linkedin.com/in/evteevvadim](https://linkedin.com/in/evteevvadim) · [t.me/vadimevteev](https://t.me/vadimevteev)<br>
Remote · Full-time or B2B contract · Open to relocation

## About

Senior Backend & AI Engineer with 8 years in backend engineering. Since 2025, independently designing and shipping LLM-powered products to production. Before that, 7 years building distributed Java systems in FinTech, AdTech, and e-commerce.

- Shipped four client products to production, including an AI lead-qualification bot (625 leads in four months; median first response cut from about 2.5 hours to about 1 minute) and a CRM with LLM sales tooling for a business school.
- Built RAG with hybrid retrieval (pgvector + PostgreSQL Full-Text Search), grounding guardrails, and an offline evaluation loop on golden sets and human-labeled calls.
- Built multi-step LLM generation through OpenRouter and Claude API with structured outputs, running as persistent queue jobs with retries and per-run cost tracking.
- Backend foundation: led a C#-to-Java service migration that met its performance-test target of 3,000 RPS (10x the average peak load); built transactional Kafka processing with idempotent consumers and an outbox for bank card issuance flows.

## Work Experience

### Independent Software Engineer | Client Products and AI Integration for Business | Aug 2025 — Present

- **Business Honest** — a CRM and AI sales-enablement platform for a business school, in production, tracking 50+ of the school's clients and 200+ recorded sales calls. Architected and built a multi-tenant Fastify/PostgreSQL core service with server-side sessions, RBAC, pg-boss background jobs, and an audit trail, plus a React portal for managers.
- Implemented AI call classification and multi-step generation of versioned, editable follow-up drafts and sales-preparation briefs, delivered to Telegram; generation runs as persistent queue jobs with idempotency keys, retries, and per-run cost tracking (OpenRouter or Claude API).
- Built a RAG pipeline over a versioned PostgreSQL knowledge base: Full-Text Search with Russian morphology over typed facts, and hybrid retrieval over documents (pgvector embeddings + Full-Text Search, fused through RRF).
- Added grounding guardrails enforced in code: tariff, case, and module facts reach the LLM output only from verified knowledge-base records, and a post-generation check compares each sentence with the call transcript and flags unsupported ones.
- Built an offline evaluation loop: golden sets for retrieval (119 cases) and generated documents, a call-classifier benchmark on 35 human-labeled calls, and a labeling workflow for LLM-judge verdicts, run before and after every scoring and prompt change.
- Integrated Zoom: Server-to-Server OAuth, webhook signature verification, idempotent call synchronization with deduplication of repeated events, transcripts, and AI Companion summaries.
- Operate the platform in production: Docker Compose releases, nightly encrypted offsite backups with restore drills and Telegram alerts.
- **Learning platform for the same business school** — a paid 21-day online program launched in December 2026: participant app, tiered access paid through GetCourse, curator console; Node.js, SQLite.
- **AI bot for an offline music school** — a multilingual first-line assistant in Instagram Direct on Cloudflare Workers, Supabase, and OpenRouter: knowledge-base answers, seven-step lead qualification, Telegram handoff to a manager. Handled 625 leads in four months; median first response cut from about 2.5 hours to about 1 minute, 97% of first replies within 5 minutes (4% before the bot).
- Made the bot reliable with PGMQ queues, an outbox, per-lead concurrency control, bounded retries, and regression tests.
- **Wedroom** — a multi-tenant SaaS for wedding agencies, in production with the first agency since November 2026: an organizer panel and a couple-facing portal on Next.js, Fastify, tRPC, Prisma, and PostgreSQL, with CI running integration and Playwright end-to-end suites.

**Stack:** TypeScript, JavaScript, Node.js, Fastify, React, Next.js, tRPC, Prisma, Cloudflare Workers, PostgreSQL, pgvector, Supabase, pg-boss, PGMQ, Docker, OpenRouter, Claude API, Zoom API, Instagram Graph API, Telegram Bot API, Playwright, CI/CD

### Senior Software Engineer | LINEATE — ad-serving platform (AdTech, SSP/DSP) | Jun 2024 — Aug 2025

- Led and implemented the migration of a legacy C# service to Java and Spring WebFlux: performance tests confirmed the target throughput of 3,000 RPS, 10x the average peak load of 300 RPS; in production the service ran across two regions and eight pods at 48 ms P99.
- Introduced centralized Redis full-response caching and replaced chains of sequential REST requests with a single GraphQL endpoint; designed the rollout — Blue-Green and Rolling Update with feature flags — delivered through ArgoCD.
- Delivered ad-serving features in the DSP and SSP engines (product-ads auction, slot-level re-ranking, targeting, feature flags) from technical design document to release; ran Gatling capacity tests for a 10x-scale initiative.
- Covered for the Team Lead of a 4–6 engineer team during absences: technical coordination, architectural decisions, and rollout planning.

**Stack:** Java 21, Spring WebFlux, Project Reactor, Kafka, PostgreSQL, Redis, Docker, Kubernetes, ArgoCD, Prometheus, Grafana, Datadog, Gatling, CI/CD

### Software Engineer | EPAM Systems — GoDaddy | Jul 2022 — Jun 2024

- In a distributed system of 6+ Java services, reduced P99 latency from approximately 150 ms to 60 ms by eliminating N+1 ORM bottlenecks and optimizing data-fetching patterns.
- Introduced Kafka-based asynchronous communication and improved observability with ELK and OpenTelemetry, reducing detection and incident investigation time.

**Stack:** Java 11–17, Spring Boot, Spring Cloud, DynamoDB, AWS, Elasticsearch, Kafka, Docker, Kubernetes, OpenTelemetry, GitHub Actions

### Chief Software Engineer | SBERBANK (FinTech) | Sep 2021 — Jun 2022

- Implemented Kafka transactions with transactional producers and offset commits, idempotent consumers, and outbox handling for database side effects in payroll card-issuance workflows; preserved strict ordering and prevented duplicate processing.
- Built a reusable audit library with Spring AOP, adopted across 4+ team services; mentored junior engineers on distributed-systems patterns.

**Stack:** Java 8/11, Spring Boot, Spring Data, Hibernate, Liquibase, Apache Kafka, PostgreSQL, OpenShift, Docker

### Java Software Engineer | Reliability Technologies (FinTech / HealthTech) | Oct 2018 — Aug 2021

- Developed backend services and REST APIs for mobile and web CRM applications used by corporate banking clients, including Bank Otkritie; designed microservice architecture and data models from scratch with RabbitMQ-based messaging.

**Stack:** Java 8, Spring Boot, RabbitMQ, PostgreSQL, MySQL, Docker, Jenkins

## Skills

- **Generative AI and LLM:** RAG, embeddings, vector search (pgvector), hybrid search with Full-Text Search (RRF), LLM evaluation on labeled data, grounding guardrails, structured LLM outputs, prompt engineering, OpenRouter, Claude API, OpenAI API
- **Backend:** Java 8–21, Spring Boot, Spring WebFlux, TypeScript, Node.js, Fastify, Python
- **Data and Messaging:** PostgreSQL, pgvector, Redis, MySQL, DynamoDB, Elasticsearch, Apache Kafka, RabbitMQ, pg-boss, PGMQ
- **Cloud and CI/CD:** AWS, Cloudflare Workers, Supabase, Docker, Kubernetes, ArgoCD, GitHub Actions, Prometheus, Grafana, OpenTelemetry
- **Architecture and APIs:** Distributed systems, event-driven architecture, idempotency, outbox, failure handling, REST, GraphQL, gRPC, webhooks
- **Product Integrations:** Zoom API, Instagram Graph API, Telegram Bot API and Mini Apps, GetCourse
- **Frontend and Testing:** React, Next.js, Playwright, JUnit 5, Mockito, integration and load testing

## Education

**Belgorod State University** — Master's Degree in Information Systems and Technologies, 2020<br>
Institute of Engineering and Digital Technologies

## Languages

English — Advanced (C1)
