# Vadim Evteev

**Senior Backend & AI Engineer**

evteewadim@gmail.com · [linkedin.com/in/evteevvadim](https://linkedin.com/in/evteevvadim) · [t.me/vadimevteev](https://t.me/vadimevteev)<br>
Remote B2B contracts · Open to relocation

## About

Senior Backend & AI Engineer with 8 years in backend engineering. Since 2025, independently designing and shipping LLM-powered products to production: RAG, grounding guardrails, evaluation on labeled data, and reliable pipelines around the model — queues, idempotency, retries, cost tracking. Before that, 7 years building distributed Java systems in FinTech, AdTech, and e-commerce.

- Shipped three client products to production since 2025: a CRM with LLM sales tooling (50+ clients, 200+ recorded sales calls), a multi-tenant SaaS, and an AI lead-qualification bot (625 leads in four months, median first response cut from about 2.5 hours to about 1 minute).
- Built RAG with hybrid retrieval (pgvector + PostgreSQL Full-Text Search fused through RRF), grounding guardrails, and an offline evaluation loop on golden sets and human-labeled calls.
- Run multi-step LLM generation through OpenRouter and Claude API with structured outputs, an admin-selectable provider, and per-run cost tracking.
- Backend foundation: led a C#-to-Java service migration that raised throughput from 350 to 1,400 RPS; built transactional Kafka processing with idempotent consumers and an outbox for bank card issuance flows.

Open to remote AI Engineer and Senior Backend Engineer roles on LLM products, including B2B contracts.

## Work Experience

### Independent Software Engineer | Client Products and AI Integration for Business | Aug 2025 — Present

- **Business Honest** — a CRM and AI sales-enablement platform for a B2B business school, in production with 50+ clients and 200+ recorded sales calls: architected and built a multi-tenant Fastify/PostgreSQL core service with server-side sessions, RBAC, pg-boss background jobs, and an audit trail, plus a React portal for managers.
- Implemented AI call classification and multi-step generation of versioned, editable follow-up drafts and sales-preparation briefs, delivered to Telegram; LLM calls run through an admin-selectable provider (OpenRouter or Claude API) with per-run cost tracking.
- Built a RAG pipeline over a versioned PostgreSQL knowledge base: Full-Text Search with Russian morphology and tag- and synonym-based scoring over typed facts, plus hybrid retrieval over documents — pgvector dense search fused with Full-Text Search through RRF.
- Added grounding guardrails: tariff, case, and module facts reach the LLM output only from verified knowledge-base records, and client facts in a follow-up must be backed by a quote from the call transcript.
- Built an offline evaluation loop: golden sets for retrieval and generated documents, a call-classifier benchmark on human-labeled calls, and a labeling workflow for LLM-judge verdicts, run before and after scoring and prompt changes.
- Integrated Zoom: Server-to-Server OAuth, signed webhook verification, idempotent call synchronization with deduplication of repeated events, transcripts, and AI Companion summaries.
- Operate the platform in production: Docker Compose releases, nightly encrypted offsite backups with restore drills and Telegram alerts, key-only SSH, fail2ban, firewall, and nginx rate limits.
- **Bali DJ School** — a multilingual first-line AI bot for Instagram Direct on Cloudflare Workers, Supabase, and OpenRouter: knowledge-base answers, seven-step lead qualification, Telegram handoff to a manager. Handled 625 leads in four months and cut the median first response from about 2.5 hours to about 1 minute.
- Made the bot reliable with PGMQ queues, a durable outbox, per-lead concurrency control, bounded retries, and regression tests.
- **Wedroom** — a multi-tenant SaaS for wedding agencies, in production with the first agency since November 2026: an organizer panel and a couple-facing cabinet on Next.js, Fastify, tRPC, Prisma, and PostgreSQL, with CI running integration and Playwright end-to-end suites.
- **BuildTrack** — a role-based construction-management platform for the UAE market on Next.js/Supabase: tenders, contracts, budgets, work reports, payments.
- **AI Incident Assistant** ([open source](https://github.com/BademusEv/AI-Incident-Assistant)) — a Java 21, Spring Boot, and Spring AI service for first-pass incident triage: a deterministic pipeline around an LLM with PII scrubbing, context retrieval, structured output, and response and security-policy validation.

**Stack:** TypeScript, JavaScript, Node.js, Fastify, React, Next.js, tRPC, Prisma, Cloudflare Workers, PostgreSQL, pgvector, Supabase, pg-boss, PGMQ, Docker, OpenRouter, Claude API, Spring AI, Zoom API, Instagram Graph API, Telegram Bot API, Playwright, CI/CD

### Senior Software Engineer | LINEATE (AdTech) | Jun 2024 — Aug 2025

- Led the migration of a legacy C# landing service to Java and Spring WebFlux: load tests confirmed a 4x throughput increase from 350 to 1,400 RPS; in production the service ran across two regions and eight pods at 300+ RPS per pod and 48 ms P99.
- Introduced centralized Redis full-response caching and replaced chains of sequential REST requests with a single GraphQL endpoint; designed Blue-Green, Rolling Update, and Feature Flag deployment strategies with ArgoCD.
- Periodically covered for the Team Lead of a 4–6 engineer team: technical coordination, architectural decisions, and rollout planning.

**Stack:** Java, Spring WebFlux, Project Reactor, Kafka, PostgreSQL, Redis, Docker, Kubernetes, ArgoCD, Prometheus, Grafana, CI/CD

### Software Engineer | EPAM Systems — GoDaddy | Jul 2022 — Jun 2024

- Designed and developed a distributed ecosystem of 6+ Java services under production load; reduced P99 latency from approximately 150 ms to 60 ms by eliminating N+1 ORM bottlenecks and optimizing data-fetching patterns.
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

- **AI and LLM:** RAG, hybrid search (pgvector + Full-Text Search, RRF), LLM evaluation on labeled data, grounding guardrails, structured LLM outputs, prompt engineering, OpenRouter, Claude API, OpenAI API, Spring AI
- **Backend:** Java 8–21, Spring Boot, Spring WebFlux, TypeScript, JavaScript, Node.js, Fastify, tRPC, Python
- **Data and Messaging:** PostgreSQL, pgvector, Redis, MySQL, DynamoDB, Elasticsearch, Apache Kafka, RabbitMQ, pg-boss, PGMQ
- **Cloud and Delivery:** AWS, Cloudflare Workers, Supabase, Docker, Kubernetes, ArgoCD, GitHub Actions, Prometheus, Grafana, OpenTelemetry
- **Architecture and APIs:** Distributed systems, event-driven architecture, idempotency, outbox, failure handling, REST, GraphQL, gRPC, webhooks
- **Product Integrations:** Zoom API, Instagram Graph API, Telegram Bot API and Mini Apps, GetCourse
- **Frontend and Testing:** React, Next.js, Playwright, JUnit 5, Mockito, integration and load testing

## Education

**Belgorod State University** — Master's Degree in Information Systems and Technologies, 2020<br>
Institute of Engineering and Digital Technologies

## Languages

English — Advanced (C1)
