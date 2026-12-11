# Вадим Евтеев

**Senior Java Backend Engineer**

evteewadim@gmail.com · [linkedin.com/in/evteevvadim](https://linkedin.com/in/evteevvadim) · [t.me/vadimevteev](https://t.me/vadimevteev)<br>
Удалённо · В штат или B2B-контракт · Готов к релокации

## О себе

Senior Java Backend Engineer: 8 лет в backend-разработке, из них 7 — разработка и модернизация распределённых Java-систем и микросервисов в FinTech, AdTech и e-commerce. Основной стек: Java 8–21, Spring Boot и WebFlux, Kafka, PostgreSQL, Redis, Kubernetes; фокус — производительность, надёжность и наблюдаемость backend-систем.

- Руководил миграцией сервиса с C# на Java: новый сервис выдержал в нагрузочных тестах целевые 1 400 RPS (в 4 раза выше, чем 350 RPS у legacy-сервиса), в production — 300+ RPS на под при P99 48 мс.
- Снизил P99 latency со 150 до 60 мс в распределённой системе из 6+ сервисов; строил транзакционную обработку на Kafka с идемпотентными консьюмерами и outbox в процессах выпуска банковских карт.
- Замещал тимлида команды из 4–6 инженеров на время отсутствия, менторил junior-инженеров.
- С 2025 года самостоятельно проектирую и довожу до production клиентские backend-продукты на Node.js/TypeScript с LLM-интеграциями: очереди, идемпотентные webhook-пайплайны, outbox, RAG на PostgreSQL.

## Опыт работы

### Independent Software Engineer | Клиентские продукты и интеграция AI в бизнес | Авг 2025 — настоящее время

- **Business Honest** — CRM и AI-платформа поддержки продаж для бизнес-школы, в production: в базе 50+ клиентов школы и 200+ записанных созвонов. Разработал и сопровождаю мультитенантный core-сервис на Fastify/PostgreSQL с серверными сессиями, RBAC, фоновыми задачами на pg-boss и журналом аудита.
- Интегрировал Zoom через Server-to-Server OAuth и webhook с проверкой подписи: идемпотентная синхронизация созвонов с дедупликацией событий. LLM-генерация с RAG и grounding guardrails выполняется задачами в персистентной очереди с ключами идемпотентности и повторами.
- **Обучающая платформа для той же бизнес-школы** — платная 21-дневная онлайн-программа, запущена в декабре 2026: приложение участника, доступ по тарифам с оплатой через GetCourse, кабинет куратора; Node.js, SQLite.
- **AI-бот для офлайн-школы музыки** — ассистент первой линии в Instagram Direct на Cloudflare Workers и Supabase; надёжность обеспечивают PGMQ-очереди, outbox, защита от параллельной обработки одного лида и ограничение числа повторов. 625 лидов за четыре месяца; медиана первого ответа сократилась примерно с 2,5 часа до 1 минуты, 97% первых ответов — в пределах 5 минут (до бота — 4%).
- **Wedroom** — мультитенантный SaaS для свадебных агентств на Next.js, Fastify, tRPC, Prisma и PostgreSQL, с ноября 2026 в production у первого агентства.

**Стек:** TypeScript, JavaScript, Node.js, Fastify, PostgreSQL, pgvector, pg-boss, PGMQ, Supabase, Cloudflare Workers, Next.js, Docker, OpenRouter, Claude API, Zoom API, Instagram Graph API, Telegram Bot API

### Senior Software Engineer | LINEATE — платформа показа рекламы (AdTech, SSP/DSP) | Июн 2024 — авг 2025

- Возглавил и сам реализовал миграцию legacy-сервиса с C# на Java и Spring WebFlux. Архитектура проектировалась под ожидаемый десятикратный рост количества запросов и объёма JSON-данных; нагрузочные тесты подтвердили целевую пропускную способность 1 400 RPS — в 4 раза выше, чем 350 RPS у legacy-сервиса.
- Эксплуатировал сервис в двух регионах на восьми подах; производительность в production достигала 300+ RPS на под при P99 48 мс. Спроектировал выкатку (Blue-Green и Rolling Update с feature-флагами) с доставкой через ArgoCD.
- Выбрал REST вместо gRPC после анализа стоимости миграции и требований к наблюдаемости; заменил цепочки последовательных REST-запросов единым GraphQL endpoint, сократив число обращений клиента к серверу и упростив интеграцию с frontend.
- Внедрил централизованное кеширование полных ответов в Redis, снизив нагрузку на базу данных; для отдельной блокирующей нагрузки применил Virtual Threads, устранил узкие места в памяти с помощью профилирования и настройки JVM.
- Реализовал функции показа рекламы в DSP- и SSP-движках — аукцион товарной рекламы, переранжирование на уровне слота, таргетинг по издателям и плейсментам, feature-флаги из базы данных — от технического дизайн-документа до релиза в production.
- Проводил нагрузочные тесты пропускной способности и latency на Gatling в рамках инициативы десятикратного масштабирования, сравнил Protobuf и JSON для сообщений о кликах, настроил дашборды и метрики сервисов в Datadog.
- Замещал тимлида команды из 4–6 инженеров на время отсутствия: координация технической работы, архитектурные решения, планирование развёртываний.

**Стек:** Java 21, Spring WebFlux, Project Reactor, Kafka, PostgreSQL, Redis, Docker, Kubernetes, ArgoCD, Prometheus, Grafana, Datadog, Gatling, CI/CD

### Software Engineer | EPAM Systems — GoDaddy | Июл 2022 — июн 2024

- В распределённой системе из 6+ Java-сервисов снизил P99 latency примерно со 150 до 60 мс (на 60%), устранив N+1-проблемы ORM и оптимизировав получение данных.
- Ускорил критические SQL-запросы на 40% за счёт изменений схемы базы данных и точечных индексов.
- Внедрил асинхронное взаимодействие через Kafka и улучшил наблюдаемость с помощью ELK и OpenTelemetry, сократив время обнаружения и расследования инцидентов.
- Декомпозировал и перенёс критические модули legacy-сервиса с C# на Java-микросервисы.

**Стек:** Java 11–17, Spring Boot, Spring MVC, Spring Cloud, DynamoDB, AWS, Elasticsearch, Kafka, Docker, Kubernetes, OpenTelemetry, JWT, SonarQube, Jenkins, GitHub Actions

### Chief Software Engineer | СБЕРБАНК (FinTech) | Сен 2021 — июн 2022

- Реализовал Kafka-транзакции с транзакционными продюсерами и коммитом оффсетов, идемпотентные консьюмеры и outbox для побочных эффектов в базе данных; обеспечил строгий порядок сообщений и защиту от повторной обработки в процессах выпуска зарплатных карт.
- Разработал переиспользуемую библиотеку аудита на Spring AOP, внедрённую в 4+ сервисах команды: она обеспечила единый журнал для compliance-задач и устранила дублирование логики аудита.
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
- **Облака и CI/CD:** AWS, Docker, Kubernetes, OpenShift, ArgoCD, Jenkins, GitHub Actions, Prometheus, Grafana, OpenTelemetry
- **Архитектура и API:** распределённые системы, событийная архитектура, идемпотентность, обработка отказов, REST, SOAP, GraphQL, gRPC, OpenAPI
- **Тестирование:** JUnit 5, Mockito, интеграционное и нагрузочное тестирование, SonarQube
- **Дополнительный продуктовый стек:** TypeScript, JavaScript, Node.js, Fastify, React, Next.js, tRPC, Prisma, Cloudflare Workers, Supabase
- **AI и продуктовые интеграции:** RAG, гибридный поиск (pgvector + Full-Text Search), оценка качества LLM на размеченных данных, prompt engineering, LLM guardrails, структурированный вывод LLM, OpenRouter, OpenAI API, Claude API

## Образование

**Белгородский государственный университет** — магистр, информационные системы и технологии, 2020<br>
Институт инженерных и цифровых технологий

## Языки

Английский — C1 (Advanced)
