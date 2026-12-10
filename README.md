# Вадим Евтеев

**Senior Backend & AI Engineer**

evteewadim@gmail.com · [linkedin.com/in/evteevvadim](https://linkedin.com/in/evteevvadim) · [t.me/vadimevteev](https://t.me/vadimevteev)<br>
Удалённые B2B-контракты · Готов к релокации

## О себе

Senior Backend & AI Engineer, 8 лет в backend-разработке. С 2025 года самостоятельно проектирую и довожу до production продукты с LLM: RAG, grounding guardrails, оценка качества на размеченных данных и надёжная обвязка вокруг модели — очереди, идемпотентность, повторы, учёт стоимости. До этого 7 лет разрабатывал распределённые Java-системы в FinTech, AdTech и e-commerce.

- С 2025 года довёл до production три клиентских продукта: CRM с LLM-инструментами для продаж (50+ клиентов, 200+ записанных созвонов), мультитенантный SaaS и AI-бот квалификации лидов (625 лидов за четыре месяца, медиана первого ответа сократилась примерно с 2,5 часа до 1 минуты).
- Построил RAG с гибридным поиском (pgvector + PostgreSQL Full-Text Search со слиянием через RRF), grounding guardrails и контур офлайн-оценки на золотых наборах и созвонах, размеченных человеком.
- Выстроил многошаговую LLM-генерацию через OpenRouter и Claude API: структурированный вывод, выбор провайдера администратором, учёт стоимости каждого запуска.
- Backend-база: руководил миграцией сервиса с C# на Java с ростом пропускной способности с 350 до 1 400 RPS; строил транзакционную обработку на Kafka с идемпотентными consumers и outbox в процессах выпуска банковских карт.

Рассматриваю удалённые позиции AI Engineer и Senior Backend Engineer в продуктах с LLM, в том числе по B2B-контракту.

## Опыт работы

### Независимый разработчик ПО | Клиентские продукты и интеграция AI в бизнес | Авг 2025 — настоящее время

- **Business Honest** — CRM и AI-платформа поддержки B2B-продаж для бизнес-школы, в production: 50+ клиентов и 200+ записанных созвонов. Спроектировал и разработал мультитенантный core-сервис на Fastify/PostgreSQL с серверными сессиями, RBAC, фоновыми задачами на pg-boss и журналом аудита, а также React-портал для менеджеров.
- Реализовал AI-классификацию созвонов и многошаговую генерацию версионируемых, редактируемых черновиков follow-up и подготовки к продаже с доставкой в Telegram; LLM-вызовы идут через провайдера, которого выбирает администратор (OpenRouter или Claude API), с учётом стоимости каждого запуска.
- Построил RAG-пайплайн поверх версионируемой базы знаний в PostgreSQL: Full-Text Search с русской морфологией и скоринг по тегам и синонимам для типизированных фактов, гибридный поиск по документам — векторный поиск на pgvector и Full-Text Search со слиянием через RRF.
- Добавил grounding guardrails: факты о тарифах, кейсах и модулях попадают в ответ LLM только из проверенных записей базы знаний, а факты о клиенте в follow-up должны подтверждаться цитатой из транскрипта созвона.
- Построил контур офлайн-оценки качества: золотые наборы для поиска и готовых документов, замер классификатора на созвонах, размеченных человеком, разметка вердиктов LLM-судьи; замеры запускаются до и после изменений скоринга и промптов.
- Интегрировал Zoom: Server-to-Server OAuth, проверка подписей webhook, идемпотентная синхронизация звонков с дедупликацией повторных событий, транскрипции и сводки AI Companion.
- Сопровождаю платформу в production: релизы через Docker Compose, ночные шифрованные бэкапы вне сервера с проверкой восстановления и оповещениями в Telegram, SSH только по ключу, fail2ban, firewall, лимиты запросов в nginx.
- **Bali DJ School** — многоязычный AI-бот первой линии для Instagram Direct на Cloudflare Workers, Supabase и OpenRouter: ответы по базе знаний, семишаговая квалификация лидов, передача менеджеру в Telegram. За четыре месяца бот обработал 625 лидов, медиана первого ответа сократилась примерно с 2,5 часа до 1 минуты.
- Обеспечил надёжность бота: PGMQ-очереди, outbox, контроль конкурентной обработки одного лида, ограниченные повторы, регрессионные тесты.
- **Wedroom** — мультитенантный SaaS для свадебных агентств, в production с первым агентством с ноября 2026: панель организатора и кабинет пары на Next.js, Fastify, tRPC, Prisma и PostgreSQL, CI с интеграционными и end-to-end тестами на Playwright.
- **BuildTrack** — ролевая платформа управления строительными проектами для рынка ОАЭ на Next.js/Supabase: тендеры, договоры, бюджеты, отчёты о работах, платежи.
- **AI Incident Assistant** ([open source](https://github.com/BademusEv/AI-Incident-Assistant)) — сервис первичного разбора инцидентов на Java 21, Spring Boot и Spring AI: детерминированный пайплайн вокруг LLM с очисткой персональных данных, подбором контекста, структурированным выводом, валидацией ответа и политик безопасности.

**Стек:** TypeScript, JavaScript, Node.js, Fastify, React, Next.js, tRPC, Prisma, Cloudflare Workers, PostgreSQL, pgvector, Supabase, pg-boss, PGMQ, Docker, OpenRouter, Claude API, Spring AI, Zoom API, Instagram Graph API, Telegram Bot API, Playwright, CI/CD

### Senior Software Engineer | LINEATE (AdTech) | Июн 2024 — авг 2025

- Руководил миграцией legacy-сервиса с C# на Java и Spring WebFlux: нагрузочные тесты подтвердили четырёхкратный рост пропускной способности — с 350 до 1 400 RPS; в production сервис работал в двух регионах на восьми pod, 300+ RPS на pod при P99 48 мс.
- Внедрил централизованное кеширование полных ответов в Redis и заменил цепочки последовательных REST-запросов единым GraphQL endpoint; спроектировал стратегии развёртывания Blue-Green, Rolling Update и Feature Flag в ArgoCD.
- Периодически замещал тимлида команды из 4–6 инженеров: координация технической работы, архитектурные решения, планирование развёртываний.

**Стек:** Java, Spring WebFlux, Project Reactor, Kafka, PostgreSQL, Redis, Docker, Kubernetes, ArgoCD, Prometheus, Grafana, CI/CD

### Software Engineer | EPAM Systems — GoDaddy | Июл 2022 — июн 2024

- Спроектировал и разработал распределённую систему из 6+ Java-сервисов под production-нагрузкой; снизил P99 latency примерно со 150 до 60 мс, устранив N+1-проблемы ORM и оптимизировав получение данных.
- Внедрил асинхронное взаимодействие через Kafka и улучшил наблюдаемость с помощью ELK и OpenTelemetry, сократив время обнаружения и расследования инцидентов.

**Стек:** Java 11–17, Spring Boot, Spring Cloud, DynamoDB, AWS, Elasticsearch, Kafka, Docker, Kubernetes, OpenTelemetry, GitHub Actions

### Chief Software Engineer | СБЕРБАНК (FinTech) | Сен 2021 — июн 2022

- Реализовал Kafka-транзакции с транзакционными producers и фиксацией offsets, идемпотентные consumers и outbox для побочных эффектов в базе данных в процессах выпуска зарплатных карт; обеспечил строгий порядок сообщений и защиту от повторной обработки.
- Разработал переиспользуемую библиотеку аудита на Spring AOP, внедрённую в 4+ сервисах команды; менторил junior-инженеров по паттернам распределённых систем.

**Стек:** Java 8/11, Spring Boot, Spring Data, Hibernate, Liquibase, Apache Kafka, PostgreSQL, OpenShift, Docker

### Java Software Engineer | Reliability Technologies (FinTech / HealthTech) | Окт 2018 — авг 2021

- Разрабатывал backend-сервисы и REST API для мобильных и web CRM-приложений корпоративных банковских клиентов, включая Банк Открытие; спроектировал микросервисную архитектуру и модели данных с нуля, обмен сообщениями через RabbitMQ.

**Стек:** Java 8, Spring Boot, RabbitMQ, PostgreSQL, MySQL, Docker, Jenkins

## Навыки

- **AI и LLM:** RAG, гибридный поиск (pgvector + Full-Text Search, RRF), оценка качества LLM на размеченных данных, grounding guardrails, структурированный вывод LLM, prompt engineering, OpenRouter, Claude API, OpenAI API, Spring AI
- **Backend:** Java 8–21, Spring Boot, Spring WebFlux, TypeScript, JavaScript, Node.js, Fastify, tRPC, Python
- **Данные и очереди:** PostgreSQL, pgvector, Redis, MySQL, DynamoDB, Elasticsearch, Apache Kafka, RabbitMQ, pg-boss, PGMQ
- **Облака и поставка:** AWS, Cloudflare Workers, Supabase, Docker, Kubernetes, ArgoCD, GitHub Actions, Prometheus, Grafana, OpenTelemetry
- **Архитектура и API:** распределённые системы, событийная архитектура, идемпотентность, outbox, обработка отказов, REST, GraphQL, gRPC, webhooks
- **Продуктовые интеграции:** Zoom API, Instagram Graph API, Telegram Bot API и Mini Apps, GetCourse
- **Frontend и тестирование:** React, Next.js, Playwright, JUnit 5, Mockito, интеграционное и нагрузочное тестирование

## Образование

**Белгородский государственный университет** — магистр, информационные системы и технологии, 2020<br>
Институт инженерных и цифровых технологий

## Языки

Английский — C1 (Advanced)
