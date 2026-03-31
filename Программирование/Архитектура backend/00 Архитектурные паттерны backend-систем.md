---
type: map
created_at: 2026-03-22
theme: Программирование
topics:
  - Программирование
  - Backend
  - Архитектура
status: active
---

# 00 Архитектурные паттерны backend-систем

## Коротко

Это входная точка в заметки про практические backend-паттерны. Смысл карты не в том, чтобы хранить полный каталог, а в том, чтобы быстро находить нужный класс решений: надёжность, event-driven flow, чтение под нагрузкой, деградация и наблюдаемость.

## Как использовать

- Сначала выбирать класс проблемы, а не любимый паттерн.
- Держать в голове четыре вопроса: что ломается, что хотим защитить, какая цена решения, когда это overkill.
- Если проблема связана с событиями и распределённым процессом, идти в [[00 Event-driven и distributed flow]].
- Если проблема упирается в данные и чтение, связывать эту карту с [[00 Postgres и данные]].

## Структура раздела

- В корне `Архитектура backend/` лежат только карты и рабочие кейсы.
- `00 Архитектурные паттерны backend-систем` — главная карта по классам решений.
- `00 Event-driven и distributed flow` — специализированный под-хаб по событиям и распределённым процессам.
- `DDD и write-side/` — доменная модель, command-side и транзакционные границы.
- `Event-driven/` — доставка, дубли, replay, saga, CQRS.
- `Read-side и cache/` — projection, cache и read-heavy решения.
- `API и контракты/` — внешний API, совместимость, pagination, webhook и error model.
- `Тестирование и верификация/` — contract, integration, replay, load и failure tests.
- `Resilience/` — timeouts, retries, breaker, degradation.
- `Observability/` — tracing, metrics, SLO, OpenTelemetry.
- `Выбор хранилища/` — выбор БД, polyglot persistence и типы storage.
- `Security/` — auth, права, секреты, аудит и чувствительные данные.

## С чего начать

- Если нужен общий обзор, начать с [[Паттерны нагруженных backend-систем]].
- Если нужен доменный каркас для сложной системы, начать с [[DDD для backend-систем]].
- Если нужен уже собранный инженерный checklist, начать с [[Как проектировать отказоустойчивый DDD backend-сервис]].
- Если нужна эксплуатационная устойчивость, идти в блоки про timeout, retry, breaker, backpressure и observability.
- Если интересует event-driven архитектура, идти в outbox, идемпотентность, дедупликацию, saga и CQRS.
- Если интересует read side и Postgres, идти в cache-aside, read model, read replica, materialized view и connection pooling.

## DDD и границы модели

- [[DDD для backend-систем]]
- [[Сервис как bounded context]]
- [[Бизнес-инварианты в DDD-системе]]
- [[Value object]]
- [[Money как value object]]
- [[Policy vs invariant]]
- [[Anti-corruption layer]]
- [[Bounded context]]
- [[Агрегат и aggregate root]]
- [[Command handler]]
- [[Application service]]
- [[Repository]]
- [[Unit of work]]
- [[Domain service]]
- [[Transactional boundary]]
- [[Доменные события]]
- [[Интеграционное событие]]
- [[Ubiquitous language]]
- [[Инварианты заказа]]
- [[Инварианты оплаты]]
- [[Резервирование склада]]
- [[Идемпотентность платежа]]

## API и внешние контракты

- [[00 API и контракты для backend-систем]]
- [[API contract]]
- [[Backward compatibility для API]]
- [[Pagination strategy]]
- [[Idempotent API]]
- [[Webhook design]]
- [[Error model для API]]

## Тестирование и верификация

- [[00 Тестирование backend-систем]]
- [[Test pyramid для backend]]
- [[Flaky test]]
- [[Hermetic tests]]
- [[Test fixture и test data builder]]
- [[Contract testing]]
- [[Integration testing для event-driven]]
- [[Replay testing]]
- [[Load testing]]
- [[Failure injection]]
- [[Feature flags как release safety]]
- [[Canary release]]
- [[Shadow traffic]]
- [[Rollback strategy]]
- [[Dark launch]]

## Надёжность запросов

- [[Critical path]]
- [[Idempotency key]]
- [[Timeouts и deadlines]]
- [[Retries]]
- [[Hedged requests]]
- [[Circuit breaker]]
- [[Fallback]]
- [[Rate limiting]]
- [[Admission control]]
- [[Backpressure]]
- [[Shed load]]
- [[Bulkhead]]
- [[Graceful degradation]]
- [[Brownout]]

## Event-driven и распределённые процессы

- [[Компромиссы консистентности в распределённой системе]]
- [[CAP теорема как инженерная рамка]]
- [[Consumer design для event-driven систем]]
- [[Consumer group]]
- [[Partition key]]
- [[Ordering guarantees]]
- [[Rebalance]]
- [[Transactional outbox]]
- [[At-least-once delivery]]
- [[At-most-once vs at-least-once]]
- [[Exactly-once как маркетинг]]
- [[Идемпотентность в event-driven системах]]
- [[Дедупликация событий]]
- [[Inbox pattern]]
- [[Transactional inbox]]
- [[Outbox + inbox]]
- [[Dead letter queue]]
- [[Poison message]]
- [[Replay событий]]
- [[Saga]]
- [[CQRS]]
- [[Event sourcing]]
- [[Read model и projection]]
- [[Monotonic reads]]
- [[Causal consistency]]
- [[Эволюция схем событий]]
- [[Версионирование событий]]
- [[Backward и forward compatibility]]
- [[Schema registry как идея]]

## Рабочие карты

- [[Как проектировать отказоустойчивый DDD backend-сервис]]
- [[Заказ, оплата, склад и уведомления: сквозной кейс]]
- [[Подписка, биллинг и dunning: сквозной кейс]]
- [[Каталог, поиск и рекомендации: сквозной кейс]]

## Выбор хранилища

- [[Как выбирать базу данных для backend-систем]]
- [[Когда Postgres ещё хватает]]
- [[Цена polyglot persistence]]
- [[Миграция между хранилищами и dual-write risk]]
- [[Типовые сценарии выбора хранилища]]
- [[Антипаттерны выбора базы данных]]
- [[OLTP и OLAP]]
- [[SQL, NoSQL и polyglot persistence]]
- [[Source of truth и вторичные хранилища]]
- [[NewSQL и distributed SQL]]
- [[Документная база данных]]
- [[Key-value store и Redis как хранилище]]
- [[Wide-column база данных]]
- [[Колоночная база данных и ClickHouse]]
- [[Time-series база данных]]
- [[Графовая база данных]]
- [[Векторная база данных]]
- [[pgvector vs отдельная vector DB]]
- [[Event store как специализированное хранилище]]
- [[Поисковый движок как отдельный read-side]]
- [[Миграции данных без простоя]]
- [[Backfill]]
- [[Online migration]]
- [[Expand and contract]]
- [[Shadow read]]
- [[Dual run]]

## Чтение под нагрузкой и данные

- [[Стратегии кэширования для backend-систем]]
- [[Cache-aside]]
- [[Invalidate vs update cache]]
- [[Инвалидация кэша]]
- [[Cache stampede]]
- [[Hot key]]
- [[Negative caching]]
- [[Singleflight и request coalescing]]
- [[Stale-while-revalidate]]
- [[Cache warming]]
- [[Write-through и write-behind]]
- [[Cache coherence]]
- [[Consistency window]]
- [[Read model и projection]]
- [[Денормализация для read-side]]
- [[Fan-out on write для read-модели]]
- [[Projection lag]]
- [[Read-your-writes]]
- [[Read replica]]
- [[Materialized view]]
- [[Connection pooling]]
- [[Уровни изоляции транзакций]]

## Наблюдаемость

- [[Трейсинг и метрики для backend-систем]]
- [[Operational readiness для backend-сервиса]]
- [[Observability для backend-сервиса]]
- [[Метрики для backend-сервиса]]
- [[Tracing для backend-сервиса]]
- [[RED и USE как рабочие модели метрик]]
- [[SLI, SLO и error budget]]
- [[Cardinality и labels в метриках]]
- [[Sampling в tracing]]
- [[Span design и границы трейса]]
- [[Технические и бизнес-метрики]]
- [[Correlation id и trace context]]
- [[Latency budget]]
- [[Queue lag как сигнал]]
- [[Dashboard design для backend-сервиса]]
- [[Saturation как ранний сигнал]]
- [[OpenTelemetry в Go]]
- [[Alerting]]
- [[Golden signals]]
- [[Burn rate alerts]]
- [[Runbook]]
- [[Playbook инцидента]]

## Security

- [[00 Security для backend-систем]]
- [[AuthN vs AuthZ]]
- [[RBAC vs ABAC]]
- [[Least privilege]]
- [[Session vs JWT]]
- [[Key rotation]]
- [[Service-to-service auth]]
- [[Tenant isolation]]
- [[Где проверять права в backend]]
- [[Audit log]]
- [[Audit trail для денежных операций]]
- [[Secrets management]]
- [[PII и data classification]]
- [[Rate limiting как security]]

## Основные линии

- `Надёжность`:
  [[Critical path]], [[Idempotency key]], [[Timeouts и deadlines]], [[Retries]], [[Hedged requests]], [[Circuit breaker]], [[Fallback]], [[Timeout budget для downstream]], [[Sync vs async handoff на границе интеграции]], [[Rate limiting]], [[Admission control]], [[Backpressure]], [[Shed load]], [[Bulkhead]], [[Graceful degradation]], [[Brownout]]
- `Event-driven`:
  [[00 Event-driven и distributed flow]], [[Consumer design для event-driven систем]], [[Transactional outbox]], [[At-least-once delivery]], [[Идемпотентность в event-driven системах]], [[Дедупликация событий]], [[Inbox pattern]], [[Dead letter queue]], [[Replay событий]], [[Background jobs и scheduler design]], [[Distributed cron и scheduler safety]], [[Lease и heartbeat для job workers]], [[Retry policy для jobs]], [[Poison job и quarantine]], [[Saga]], [[CQRS]], [[Read model и projection]], [[Эволюция схем событий]]
- `DDD и доменная модель`:
  [[DDD для backend-систем]], [[Бизнес-инварианты в DDD-системе]], [[Entity identity]], [[Value object]], [[Money как value object]], [[Factory в DDD]], [[Specification в DDD]], [[Policy vs invariant]], [[Anti-corruption layer]], [[Outbound adapter для внешнего провайдера]], [[Provider error model]], [[Bounded context]], [[Агрегат и aggregate root]], [[Command handler]], [[Application service]], [[Repository]], [[Unit of work]], [[Domain service]], [[Transactional boundary]], [[Доменные события]], [[Интеграционное событие]], [[Ubiquitous language]], [[Инварианты заказа]], [[Инварианты оплаты]], [[Резервирование склада]], [[Идемпотентность платежа]]
- `API и контракты`:
  [[00 API и контракты для backend-систем]], [[API contract]], [[Backward compatibility для API]], [[Pagination strategy]], [[Idempotent API]], [[Webhook design]], [[Error model для API]]
- `Тестирование и верификация`:
  [[00 Тестирование backend-систем]], [[Test pyramid для backend]], [[Flaky test]], [[Hermetic tests]], [[Test fixture и test data builder]], [[Contract testing]], [[Integration testing для event-driven]], [[Replay testing]], [[Load testing]], [[Failure injection]], [[Feature flags как release safety]], [[Canary release]], [[Shadow traffic]], [[Rollback strategy]], [[Dark launch]]
- `Read-heavy и данные`:
  [[Стратегии кэширования для backend-систем]], [[Cache-aside]], [[Инвалидация кэша]], [[Cache stampede]], [[Hot key]], [[Negative caching]], [[Singleflight и request coalescing]], [[Stale-while-revalidate]], [[Cache warming]], [[Write-through и write-behind]], [[Cache coherence]], [[Consistency window]], [[Read model и projection]], [[Денормализация для read-side]], [[Fan-out on write для read-модели]], [[Read replica]], [[Materialized view]], [[Connection pooling]], [[Уровни изоляции транзакций]]
- `Выбор хранилища`:
  [[Как выбирать базу данных для backend-систем]], [[Когда Postgres ещё хватает]], [[Цена polyglot persistence]], [[Миграция между хранилищами и dual-write risk]], [[Типовые сценарии выбора хранилища]], [[Антипаттерны выбора базы данных]], [[OLTP и OLAP]], [[SQL, NoSQL и polyglot persistence]], [[Source of truth и вторичные хранилища]], [[NewSQL и distributed SQL]], [[Документная база данных]], [[Key-value store и Redis как хранилище]], [[Wide-column база данных]], [[Shard key]], [[Hot partition]], [[Колоночная база данных и ClickHouse]], [[Time-series база данных]], [[Графовая база данных]], [[Векторная база данных]], [[pgvector vs отдельная vector DB]], [[Event store как специализированное хранилище]], [[Поисковый движок как отдельный read-side]], [[Write amplification]], [[Миграции данных без простоя]], [[Backfill]], [[Online migration]], [[Expand and contract]], [[Shadow read]], [[Dual run]]
- `Наблюдаемость`:
  [[Трейсинг и метрики для backend-систем]], [[Operational readiness для backend-сервиса]], [[Observability для backend-сервиса]], [[Метрики для backend-сервиса]], [[Tracing для backend-сервиса]], [[RED и USE как рабочие модели метрик]], [[SLI, SLO и error budget]], [[Cardinality и labels в метриках]], [[Sampling в tracing]], [[Span design и границы трейса]], [[Технические и бизнес-метрики]], [[Correlation id и trace context]], [[Latency budget]], [[Queue lag как сигнал]], [[Dashboard design для backend-сервиса]], [[Saturation как ранний сигнал]], [[OpenTelemetry в Go]], [[Alerting]], [[Golden signals]], [[Burn rate alerts]], [[Runbook]], [[Playbook инцидента]]
- `Security`:
  [[00 Security для backend-систем]], [[AuthN vs AuthZ]], [[RBAC vs ABAC]], [[Least privilege]], [[Session vs JWT]], [[Key rotation]], [[Service-to-service auth]], [[Tenant isolation]], [[Где проверять права в backend]], [[Audit log]], [[Audit trail для денежных операций]], [[Secrets management]], [[PII и data classification]], [[Rate limiting как security]]

## Как использовать эту карту

- На каждую заметку отвечать: какую проблему паттерн решает, какую цену вносит, где он уместен, где это уже overkill.
- Не тянуть паттерн в систему только потому, что он известный.
- Связывать каждый паттерн с конкретным сценарием сервиса, а не только с общим определением.

## Быстрый маршрут

- Если нужен обзорный вход: [[Паттерны нагруженных backend-систем]]
- Если неясно, какой тип БД нужен вообще: [[Как выбирать базу данных для backend-систем]]
- Если store уже выбран, но непонятно, выдержит ли он рост: [[Shard key]], [[Hot partition]], [[Write amplification]]
- Если болит устойчивость запросов: [[Timeouts и deadlines]], [[Retries]], [[Circuit breaker]]
- Если хвост latency слишком длинный даже без явных ошибок: [[Hedged requests]]
- Если неясно, что защищать любой ценой: [[Critical path]]
- Если нужен безопасный повтор внешнего запроса: [[Idempotency key]]
- Если downstream съедает слишком много request SLA: [[Timeout budget для downstream]]
- Если болит асинхронность и события: [[00 Event-driven и distributed flow]]
- Если нужно спроектировать consumer, порядок и replay: [[Consumer design для event-driven систем]], [[Partition key]], [[Rebalance]], [[Inbox pattern]]
- Если нужен job/worker слой поверх Postgres или очереди: [[Background jobs и scheduler design]], [[Lease и heartbeat для job workers]], [[Retry policy для jobs]]
- Если болит сама доменная модель и границы сервиса: [[DDD для backend-систем]], [[Bounded context]], [[Агрегат и aggregate root]]
- Если домен разваливается на сырые примитивы и provider payload'ы: [[Value object]], [[Money как value object]], [[Anti-corruption layer]]
- Если неясно, что считать сущностью, а что правилом создания или проверки: [[Entity identity]], [[Factory в DDD]], [[Specification в DDD]]
- Если внешняя интеграция течёт внутрь модели: [[Outbound adapter для внешнего провайдера]], [[Provider error model]], [[Anti-corruption layer]]
- Если нужны не термины, а реальные бизнес-ограничения: [[Бизнес-инварианты в DDD-системе]], [[Инварианты заказа]], [[Инварианты оплаты]]
- Если нужно собрать write-side без жирных handler'ов: [[Command handler]], [[Application service]], [[Repository]], [[Unit of work]]
- Если нужно понять, что обязано коммититься вместе: [[Transactional boundary]]
- Если нужен честный внешний contract слоя API: [[00 API и контракты для backend-систем]], [[API contract]], [[Error model для API]]
- Если write endpoint должен переживать повторы: [[Idempotent API]], [[Idempotency key]]
- Если болят списки и scroll API: [[Pagination strategy]]
- Если есть внешний callback/event API: [[Webhook design]]
- Если нужно решить, что держать sync, а что уводить в async handoff: [[Sync vs async handoff на границе интеграции]]
- Если систему надо спасать под перегрузкой, а не только лимитировать трафик: [[Admission control]], [[Brownout]], [[Shed load]]
- Если архитектура уже есть, но нет уверенности в проверках: [[00 Тестирование backend-систем]], [[Contract testing]], [[Integration testing для event-driven]]
- Если тесты краснеют случайно и команда уже им не верит: [[Flaky test]], [[Hermetic tests]], [[Test fixture и test data builder]]
- Если нужно проверить устойчивость под нагрузкой и сбоями: [[Load testing]], [[Failure injection]]
- Если нужен controlled rollout и дешёвый rollback path: [[Feature flags как release safety]], [[Canary release]], [[Rollback strategy]]
- Если нужен recurring money-flow с webhook и retry: [[Подписка, биллинг и dunning: сквозной кейс]]
- Если нужен read-heavy/polyglot сценарий с search: [[Каталог, поиск и рекомендации: сквозной кейс]]
- Если нужен цельный маршрут, а не россыпь паттернов: [[Как проектировать отказоустойчивый DDD backend-сервис]]
- Если болит read-side и нагрузка на БД: [[Cache-aside]], [[Read model и projection]], [[Read replica]], [[Materialized view]]
- Если вопрос не в нагрузке, а в свежести чтения: [[Consistency window]], [[Read-your-writes]], [[Projection lag]]
- Если чтение уже быстрое, но непонятно, как держать согласованность витрин и кэша: [[Cache coherence]], [[Денормализация для read-side]], [[Fan-out on write для read-модели]]
- Если нужен именно системный вход в кэширование: [[Стратегии кэширования для backend-систем]]
- Если нужен слой диагностики: [[Observability для backend-сервиса]], [[Correlation id и trace context]], [[OpenTelemetry в Go]]
- Если нужен системный вход именно в трейсинг и метрики: [[Трейсинг и метрики для backend-систем]]
- Если нужны базовые сервисные метрики и SLO: [[Метрики для backend-сервиса]], [[RED и USE как рабочие модели метрик]], [[SLI, SLO и error budget]]
- Если нужен трейсинг распределённого сценария: [[Tracing для backend-сервиса]], [[Span design и границы трейса]], [[Sampling в tracing]]
- Если нужно разложить p95/p99 по частям пути: [[Latency budget]]
- Если важен backlog и отставание consumers: [[Queue lag как сигнал]]
- Если нужен первый operational экран без мусора: [[Dashboard design для backend-сервиса]]
- Если нужна operational готовность сервиса: [[Operational readiness для backend-сервиса]], [[Alerting]], [[Runbook]], [[Playbook инцидента]]
- Если нужна безопасная миграция данных без простоя: [[Миграции данных без простоя]], [[Backfill]], [[Expand and contract]], [[Shadow read]]
- Если нужен security-слой backend-сервиса: [[00 Security для backend-систем]], [[AuthN vs AuthZ]], [[Secrets management]], [[Audit log]]
- Если система multi-tenant или с большим внутренним доступом: [[Least privilege]], [[Tenant isolation]], [[Service-to-service auth]]
- Если проектируется user/session auth: [[Session vs JWT]]
- Если нужны права и policy не только в middleware: [[Где проверять права в backend]]
- Если болит internal trust between services: [[Service-to-service auth]]

## Логика маршрута

```mermaid
flowchart TD
    A["Паттерны backend-систем"] --> B["Надёжность запросов"]
    A --> C["Event-driven"]
    A --> X["DDD и границы модели"]
    A --> P["API и контракты"]
    A --> T["Тестирование и верификация"]
    A --> D["Read-heavy и данные"]
    A --> E["Наблюдаемость"]
    B --> I["Critical path, retry, breaker, fallback"]
    C --> F["Outbox, идемпотентность, saga, projection"]
    X --> Y["Context, aggregate, boundary, domain и integration events"]
    P --> Q["Contract, idempotency, pagination, webhook"]
    T --> W["Contract, integration, replay, load, failure"]
    D --> G["Cache-aside, read model, replica, materialized view"]
    E --> H["Tracing, metrics, SLO и OpenTelemetry"]
```

## Быстрые подборки

```base
filters:
  and:
    - file.inFolder("Общее/Программирование/Архитектура backend")
    - not:
        - file.name == "00 Архитектурные паттерны backend-систем"
        - file.name == "00 Event-driven и distributed flow"
properties:
  file.name:
    displayName: Заметка
  status:
    displayName: Статус
views:
  - type: table
    name: Все заметки
    order:
      - file.name
      - status
```

```base
filters:
  and:
    - file.inFolder("Общее/Программирование/Архитектура backend/Resilience")
properties:
  file.name:
    displayName: Надёжность
views:
  - type: table
    name: Надёжность
    order:
      - file.name
```

```base
filters:
  or:
    - file.name == "Critical path"
    - file.name == "Circuit breaker"
    - file.name == "Rate limiting"
    - file.name == "Backpressure"
    - file.name == "Bulkhead"
    - file.name == "Graceful degradation"
properties:
  file.name:
    displayName: Изоляция отказов
views:
  - type: table
    name: Изоляция
    order:
      - file.name
```

```base
filters:
  and:
    - file.inFolder("Общее/Программирование/Архитектура backend/Event-driven")
    - file.name != "Compensating action"
properties:
  file.name:
    displayName: Event-driven
views:
  - type: table
    name: Event-driven
    order:
      - file.name
```

```base
filters:
  or:
    - file.inFolder("Общее/Программирование/Архитектура backend/Read-side и cache")
    - file.name == "Read replica"
    - file.name == "Materialized view"
    - file.name == "Connection pooling"
    - file.name == "Уровни изоляции транзакций"
properties:
  file.name:
    displayName: Read-side
views:
  - type: table
    name: Read-side
    order:
      - file.name
```

```base
filters:
  or:
    - file.name == "VIEW в Postgres"
    - file.name == "Materialized view"
    - file.name == "Read model и projection"
properties:
  file.name:
    displayName: Витрины
views:
  - type: table
    name: Витрины
    order:
      - file.name
```

```base
filters:
  and:
    - file.inFolder("Общее/Программирование/Архитектура backend/DDD и write-side")
properties:
  file.name:
    displayName: DDD
views:
  - type: table
    name: DDD
    order:
      - file.name
```

```base
filters:
  and:
    - file.inFolder("Общее/Программирование/Архитектура backend/Observability")
properties:
  file.name:
    displayName: Наблюдаемость
views:
  - type: table
    name: Наблюдаемость
    order:
      - file.name
```

```base
filters:
  and:
    - file.inFolder("Общее/Программирование/Архитектура backend/API и контракты")
properties:
  file.name:
    displayName: API
views:
  - type: table
    name: API
    order:
      - file.name
```

```base
filters:
  and:
    - file.inFolder("Общее/Программирование/Архитектура backend/Тестирование и верификация")
properties:
  file.name:
    displayName: Тестирование
views:
  - type: table
    name: Тестирование
    order:
      - file.name
```
