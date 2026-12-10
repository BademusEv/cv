# Вадим Евтеев

**Senior Java Backend Engineer**

evteewadim@gmail.com · [linkedin.com/in/evteevvadim](https://linkedin.com/in/evteevvadim) · [t.me/vadimevteev](https://t.me/vadimevteev)<br>
Удалённые B2B-контракты · Готов к релокации

## О себе

Senior Java Backend Engineer: 8 лет в backend-разработке, из них 7 — разработка и модернизация распределённых Java-систем в FinTech, AdTech и e-commerce. Основной стек: Java 8–21, Spring Boot и WebFlux, Kafka, PostgreSQL, Redis, Kubernetes; фокус — производительность, надёжность и наблюдаемость backend-систем.

- Руководил миграцией сервиса с C# на Java: пропускная способность в нагрузочных тестах выросла с 350 до 1 400 RPS, в production — 300+ RPS на pod при P99 48 мс.
- Снизил P99 latency со 150 до 60 мс в распределённой системе из 6+ сервисов; строил транзакционную обработку на Kafka с идемпотентными consumers и outbox в процессах выпуска банковских карт.
- Периодически замещал тимлида команды из 4–6 инженеров, менторил junior-разработчиков.
- С 2025 года самостоятельно проектирую и довожу до production клиентские backend-продукты с LLM-интеграциями: durable-очереди, идемпотентные webhook-пайплайны, outbox, RAG на PostgreSQL.

Рассматриваю удалённые позиции Senior Java Backend Engineer, в том числе по B2B-контракту.

## Опыт работы

### Независимый разработчик ПО | Клиентские продукты и интеграция AI в бизнес | Авг 2025 — настоящее время

- **Business Honest** — CRM и AI-платформа поддержки B2B-продаж для бизнес-школы, в production: 50+ клиентов и 200+ записанных созвонов. Разработал и сопровождаю мультитенантный core-сервис на Fastify/PostgreSQL с серверными сессиями, RBAC, фоновыми задачами на pg-boss и журналом аудита.
- Интегрировал Zoom через Server-to-Server OAuth и подписанные webhook: идемпотентная синхронизация звонков с дедупликацией событий. LLM-генерация выполняется как durable-задачи очереди с ключами идемпотентности, повторами и учётом стоимости каждого запуска.
- Построил RAG поверх версионируемой базы знаний в PostgreSQL (Full-Text Search, гибридный поиск на pgvector) с grounding guardrails и контуром офлайн-оценки на данных, размеченных человеком.
- **Bali DJ School** — AI-бот первой линии для Instagram Direct на Cloudflare Workers и Supabase; надёжность обеспечивают PGMQ-очереди, outbox, контроль конкурентной обработки одного лида и ограниченные повторы. 625 лидов за четыре месяца, медиана первого ответа сократилась примерно с 2,5 часа до 1 минуты.
- **Wedroom** — мультитенантный SaaS для свадебных агентств на Next.js, Fastify, tRPC, Prisma и PostgreSQL, в production с первым агентством с ноября 2026.
- **AI Incident Assistant** ([open source](https://github.com/BademusEv/AI-Incident-Assistant)) — сервис первичного разбора инцидентов на Java 21, Spring Boot и Spring AI: детерминированный пайплайн вокруг LLM с очисткой персональных данных, подбором контекста, валидацией ответа и политик безопасности.

**Стек:** TypeScript, JavaScript, Node.js, Fastify, PostgreSQL, pgvector, pg-boss, PGMQ, Supabase, Cloudflare Workers, Next.js, Docker, OpenRouter, Claude API, Zoom API, Instagram Graph API, Telegram Bot API, Java 21, Spring AI

### Senior Software Engineer | LINEATE (AdTech) | Июн 2024 — авг 2025

- Периодически замещал тимлида команды из 4–6 инженеров: координация технической работы, архитектурные решения, планирование развёртываний.
- Руководил миграцией legacy-сервиса с C# на Java и Spring WebFlux. Целевая архитектура проектировалась под ожидаемый десятикратный рост количества запросов и объёма JSON-данных; нагрузочные тесты подтвердили четырёхкратный рост пропускной способности — с 350 до 1 400 RPS.
- Выполнял миграцию и обеспечивал эксплуатацию сервиса в двух регионах на восьми pod; производительность в production достигала 300+ RPS на pod при P99 48 мс. Спроектировал стратегии развёртывания Blue-Green, Rolling Update и Feature Flag в ArgoCD.
- Принял архитектурное решение использовать REST вместо gRPC после анализа стоимости миграции и требований к наблюдаемости; внедрил централизованное кеширование полных ответов в Redis, снизив нагрузку на базу данных.
- Заменил цепочки последовательных REST-запросов единым GraphQL endpoint, сократив количество клиент-серверных обменов и упростив интеграцию с frontend. В отдельной блокирующей нагрузке применил Virtual Threads для увеличения параллелизма.
- Устранил повышенную нагрузку на GC и узкие места в памяти с помощью профилирования и настройки JVM.

**Стек:** Java, Spring WebFlux, Project Reactor, Kafka, PostgreSQL, Redis, Docker, Kubernetes, ArgoCD, Prometheus, Grafana, CI/CD

### Software Engineer | EPAM Systems — GoDaddy | Июл 2022 — июн 2024

- Спроектировал и разработал распределённую систему из 6+ Java-сервисов под production-нагрузкой.
- Снизил P99 latency примерно со 150 до 60 мс (на 60%), устранив N+1-проблемы ORM и оптимизировав получение данных.
- Ускорил критические SQL-запросы на 40% за счёт изменений схемы базы данных и целевой настройки индексов.
- Внедрил асинхронное взаимодействие через Kafka и улучшил наблюдаемость с помощью ELK и OpenTelemetry, сократив время обнаружения и расследования инцидентов.
- Декомпозировал и перенёс критические модули legacy-сервиса с C# на Java-микросервисы.

**Стек:** Java 11–17, Spring Boot, Spring MVC, Spring Cloud, DynamoDB, AWS, Elasticsearch, Kafka, Docker, Kubernetes, OpenTelemetry, JWT, SonarQube, Jenkins, GitHub Actions

### Chief Software Engineer | СБЕРБАНК (FinTech) | Сен 2021 — июн 2022

- Проектировал распределённые процессы выпуска зарплатных карт, обеспечивая консистентность данных между этапами обработки.
- Реализовал Kafka-транзакции с транзакционными producers и фиксацией offsets, идемпотентные consumers и outbox для побочных эффектов в базе данных; обеспечил строгий порядок сообщений и защиту от повторной обработки в процессах выпуска карт.
- Разработал переиспользуемую библиотеку аудита на Spring AOP, внедрённую в 4+ сервисах команды: она обеспечила единый журнал для compliance-задач и устранила дублирование audit-логики.
- Интегрировал разнородные сервисы через REST и SOAP и управлял миграциями схем базы данных с помощью Liquibase.
- Менторил junior-инженеров по паттернам распределённых систем, архитектурным решениям и практикам чистого кода.

**Стек:** Java 8/11, Spring Boot, Spring Data, AOP, Hibernate, Liquibase, Apache Kafka, PostgreSQL, OpenShift, Docker, Maven, JUnit, Mockito, SonarQube, Jenkins

### Java Software Engineer | Reliability Technologies (FinTech / HealthTech) | Окт 2018 — авг 2021

- Разрабатывал backend-сервисы и REST API для мобильных и web CRM-приложений корпоративных банковских клиентов, включая Банк Открытие.
- Спроектировал микросервисную архитектуру и модели данных с нуля; реализовал обмен сообщениями через RabbitMQ.
- Автоматизировал развёртывание и контроль качества с помощью Jenkins и SonarQube, участвовал в code review и улучшении legacy-систем.

**Стек:** Java 8, Spring Boot, Spring AOP, RabbitMQ, PostgreSQL, MySQL, Docker, Jenkins, Swagger, Git, SonarQube

## Навыки

- **Java:** Java 8–21, многопоточность, Virtual Threads, профилирование JVM, настройка GC
- **Фреймворки:** Spring Boot, Spring WebFlux, Spring MVC, Spring Data, Spring Security, Spring AOP, Hibernate, Liquibase
- **Данные и очереди:** PostgreSQL, MySQL, DynamoDB, Redis, Elasticsearch, Apache Kafka, RabbitMQ
- **Облака и поставка:** AWS, Docker, Kubernetes, OpenShift, ArgoCD, Jenkins, GitHub Actions, Prometheus, Grafana, OpenTelemetry
- **Архитектура и API:** распределённые системы, событийная архитектура, идемпотентность, обработка отказов, REST, SOAP, GraphQL, gRPC, OpenAPI
- **Тестирование:** JUnit 5, Mockito, интеграционное и нагрузочное тестирование, SonarQube
- **Дополнительный продуктовый стек:** TypeScript, JavaScript, Node.js, Fastify, React, Next.js, tRPC, Prisma, Cloudflare Workers, Supabase, Python, Flask, Telegram Mini Apps
- **AI и продуктовые интеграции:** RAG, гибридный поиск (pgvector + Full-Text Search), оценка качества LLM на размеченных данных, prompt engineering, LLM guardrails, структурированный вывод LLM, Spring AI, OpenRouter, OpenAI API, Claude API, Zoom API, Instagram Graph API, Telegram Bot API

## Образование

**Белгородский государственный университет** — магистр, информационные системы и технологии, 2020<br>
Институт инженерных и цифровых технологий

## Языки

Английский — C1 (Advanced)
