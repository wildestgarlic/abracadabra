---
type: map
created_at: 2026-03-22
theme: Программирование
topics:
  - Программирование
  - Backend
  - Event-Driven
status: active
aliases:
  - 00 Event-driven
  - 00 Distributed flow
---

# 00 Event-driven и distributed flow

## Коротко

Это входная точка в заметки про события, надёжную доставку, повторную обработку и координацию распределённых процессов.

## Как использовать

- Не смешивать в одну тему публикацию события, доставку, обработку и восстановление после сбоя.
- Для каждой заметки держать вопрос: где возможен дубль, где потеря, где частичный успех, где нужна компенсация.
- Если нужен более широкий обзор паттернов, возвращаться в [[00 Архитектурные паттерны backend-систем]].

## Структура раздела

- Эта карта покрывает только event-driven и distributed flow.
- Практические заметки теперь разложены по соседним подпапкам `DDD и write-side/`, `Event-driven/`, `Read-side и cache/`, `Resilience/`, `Observability/`.
- Всё, что ближе к общим reliability-паттернам, читается через соседний архитектурный хаб.

## С чего начать

- Если нужно понять надёжную публикацию событий, начать с [[Transactional outbox]].
- Если нужно понять, откуда вообще берутся хорошие события, начать с [[Доменные события]] и [[Агрегат и aggregate root]].
- Если неясно, где нужен sync, а где async, начать с [[Синхронный и асинхронный вызов]] и [[Request-reply vs event-driven]].
- Если нужно понять безопасную повторную обработку, идти в [[Идемпотентность в event-driven системах]] и [[Дедупликация событий]].
- Если write-side ещё мутный, начать с [[Command handler]] и [[Application service]].
- Если интересуют длинные бизнес-процессы, идти в [[Saga]] и [[CQRS]].
- Если нужно спроектировать сам consumer, начать с [[Consumer design для event-driven систем]].
- Если нужно заранее пережить изменение контрактов, идти в [[Эволюция схем событий]].

## DDD и источник событий

- [[Доменные события]]
- [[Интеграционное событие]]
- [[Агрегат и aggregate root]]
- [[Bounded context]]
- [[Command handler]]
- [[Application service]]
- [[Unit of work]]

## Надёжная публикация и доставка

- [[Transactional outbox]]
- [[At-least-once delivery]]
- [[At-most-once vs at-least-once]]
- [[Exactly-once как маркетинг]]
- [[Dead letter queue]]
- [[Poison message]]
- [[Transient failure vs permanent failure]]
- [[Replay событий]]
- [[Retries]]
- [[Exponential backoff и jitter]]
- [[Timeouts и deadlines]]

## Повторная обработка и защита от дублей

- [[Идемпотентность в event-driven системах]]
- [[Дедупликация событий]]
- [[Inbox pattern]]
- [[Transactional inbox]]
- [[Outbox + inbox]]

## Consumer design и порядок

- [[Consumer design для event-driven систем]]
- [[Consumer group]]
- [[Partition key]]
- [[Ordering guarantees]]
- [[Rebalance]]
- [[Ack, nack и commit offset]]
- [[At-most-once vs at-least-once]]
- [[Background jobs и scheduler design]]
- [[Distributed cron и scheduler safety]]
- [[Lease и heartbeat для job workers]]
- [[Retry policy для jobs]]
- [[Poison job и quarantine]]

## Координация распределённого процесса

- [[Синхронный и асинхронный вызов]]
- [[Request-reply vs event-driven]]
- [[Saga]]
- [[Оркестрация и хореография]]
- [[Compensating action]]
- [[CQRS]]
- [[Eventual consistency]]
- [[Event sourcing]]
- [[Read model и projection]]
- [[Monotonic reads]]
- [[Causal consistency]]

## Эволюция схем и replay

- [[Эволюция схем событий]]
- [[Версионирование событий]]
- [[Backward и forward compatibility]]
- [[Schema registry как идея]]

## Наблюдаемость и эксплуатация

- [[Трейсинг и метрики для backend-систем]]
- [[Observability для backend-сервиса]]
- [[Метрики для backend-сервиса]]
- [[Tracing для backend-сервиса]]
- [[SLI, SLO и error budget]]
- [[Sampling в tracing]]
- [[Span design и границы трейса]]
- [[Технические и бизнес-метрики]]
- [[Correlation id и trace context]]
- [[Queue lag как сигнал]]
- [[Circuit breaker]]
- [[Backpressure]]

## Архитектурные связи

- [[00 Архитектурные паттерны backend-систем]]
- [[Паттерны нагруженных backend-систем]]

## Основные линии

- `Публикация и доставка`:
  [[Transactional outbox]], [[At-least-once delivery]], [[At-most-once vs at-least-once]], [[Exactly-once как маркетинг]], [[Dead letter queue]], [[Poison message]], [[Transient failure vs permanent failure]], [[Replay событий]], [[Retries]], [[Exponential backoff и jitter]], [[Timeouts и deadlines]]
- `DDD и происхождение событий`:
  [[Доменные события]], [[Интеграционное событие]], [[Агрегат и aggregate root]], [[Bounded context]], [[Command handler]], [[Application service]], [[Unit of work]]
- `Consumer design`:
  [[Consumer design для event-driven систем]], [[Consumer group]], [[Partition key]], [[Ordering guarantees]], [[Rebalance]], [[Ack, nack и commit offset]], [[Inbox pattern]], [[Transactional inbox]], [[Background jobs и scheduler design]], [[Distributed cron и scheduler safety]], [[Lease и heartbeat для job workers]], [[Retry policy для jobs]], [[Poison job и quarantine]]
- `Повторная обработка`:
  [[Идемпотентность в event-driven системах]], [[Дедупликация событий]], [[Inbox pattern]], [[Outbox + inbox]], [[Replay событий]], [[Transient failure vs permanent failure]], [[Exponential backoff и jitter]]
- `Координация процесса`:
  [[Saga]], [[Compensating action]], [[CQRS]], [[Eventual consistency]], [[Event sourcing]], [[Read model и projection]], [[Monotonic reads]], [[Causal consistency]]
- `Эволюция схем`:
  [[Эволюция схем событий]], [[Версионирование событий]], [[Backward и forward compatibility]], [[Schema registry как идея]]
- `Наблюдаемость и защита`:
  [[Трейсинг и метрики для backend-систем]], [[Observability для backend-сервиса]], [[Метрики для backend-сервиса]], [[Tracing для backend-сервиса]], [[SLI, SLO и error budget]], [[Sampling в tracing]], [[Span design и границы трейса]], [[Технические и бизнес-метрики]], [[Correlation id и trace context]], [[Queue lag как сигнал]], [[Circuit breaker]], [[Backpressure]]

## Быстрый маршрут

- Если нужна надёжная публикация: [[Transactional outbox]]
- Если сначала не ясно, какие события вообще допустимы: [[Доменные события]], [[Агрегат и aggregate root]]
- Если неясно, где заканчивается command и начинается событие: [[Command handler]], [[Application service]], [[Unit of work]]
- Если не ясно, что публиковать наружу, а что оставить внутри модели: [[Доменные события]], [[Интеграционное событие]]
- Если болят дубли и повторные события: [[Идемпотентность в event-driven системах]], [[Дедупликация событий]]
- Если нужно спроектировать consumer, а не только publisher: [[Consumer design для event-driven систем]], [[Consumer group]], [[Partition key]], [[Rebalance]]
- Если это не брокер, а worker/jobs слой: [[Background jobs и scheduler design]], [[Lease и heartbeat для job workers]], [[Retry policy для jobs]]
- Если нужен честный язык про гарантии доставки: [[At-least-once delivery]], [[Exactly-once как маркетинг]]
- Если нужен controlled replay и разбор ядовитых сообщений: [[Poison message]], [[Replay событий]], [[Dead letter queue]]
- Если неясно, когда подтверждать сообщение, а когда оно может вернуться повторно: [[Ack, nack и commit offset]]
- Если retry начинает разгонять аварию: [[Transient failure vs permanent failure]], [[Exponential backoff и jitter]]
- Если нужен длинный процесс через несколько сервисов: [[Saga]]
- Если непонятно, нужен ли coordinator или достаточно событий: [[Оркестрация и хореография]]
- Если нужно понять, как честно гасить частичный успех: [[Compensating action]]
- Если нужен read/write split и отдельная read-model: [[CQRS]]
- Если нужно принять и ограничить лаг между частями системы: [[Eventual consistency]]
- Если нужно удержать порядок чтений и причинность: [[Monotonic reads]], [[Causal consistency]]
- Если события эволюционируют во времени: [[Эволюция схем событий]], [[Версионирование событий]], [[Backward и forward compatibility]]
- Если нужен отдельный слой витрин и projection-обновления: [[Read model и projection]]
- Если нужна защита эксплуатации: [[Observability для backend-сервиса]], [[Backpressure]]
- Если разваливается трассировка одного сценария по шагам: [[Correlation id и trace context]]
- Если нужен отдельный вход в метрики и tracing: [[Трейсинг и метрики для backend-систем]]
- Если event-driven “не падает”, но продукт уже живёт на старых данных: [[Queue lag как сигнал]]
- Если неясно, какие спаны и где вообще строить: [[Tracing для backend-сервиса]], [[Span design и границы трейса]]
- Если метрики уже есть, но от них больше шума, чем пользы: [[RED и USE как рабочие модели метрик]], [[Cardinality и labels в метриках]], [[SLI, SLO и error budget]]

## Логика маршрута

```mermaid
flowchart TD
    A["Event-driven"] --> B["Публикация события"]
    A --> X["Доменные события и aggregate"]
    A --> U["Consumer design"]
    X --> Y["Integration event"]
    X --> Z["Command handler / UoW"]
    B --> C["Доставка и retry"]
    C --> D["Повторная обработка и дубли"]
    D --> E["Координация процесса"]
    E --> F["Saga / CQRS / Event sourcing"]
    U --> D
    F --> S["Consistency и schema evolution"]
    C --> G["Tracing, metrics и защита"]
```

## Как использовать эту карту

- Не смешивать публикацию события, доставку события и обработку события в одну тему.
- На каждом шаге спрашивать: где возможен дубль, где возможна потеря, где возможен частичный сбой.
- Считать event-driven не “магией асинхронности”, а новой формой сложности, которой нужны явные протоколы.

## Быстрые подборки

```base
filters:
  or:
    - file.inFolder("Общее/Программирование/Архитектура backend/Event-driven")
    - file.inFolder("Общее/Программирование/Архитектура backend/Observability")
    - file.name == "Retries"
    - file.name == "Timeouts и deadlines"
    - file.name == "Circuit breaker"
    - file.name == "Backpressure"
properties:
  file.name:
    displayName: Заметка
views:
  - type: table
    name: Все заметки
    order:
      - file.name
```

```base
filters:
  or:
    - file.name == "Transactional outbox"
    - file.name == "At-least-once delivery"
    - file.name == "At-most-once vs at-least-once"
    - file.name == "Exactly-once как маркетинг"
    - file.name == "Dead letter queue"
    - file.name == "Poison message"
    - file.name == "Replay событий"
    - file.name == "Retries"
    - file.name == "Timeouts и deadlines"
properties:
  file.name:
    displayName: Доставка
views:
  - type: table
    name: Доставка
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
  or:
    - file.name == "Идемпотентность в event-driven системах"
    - file.name == "Дедупликация событий"
    - file.name == "Inbox pattern"
    - file.name == "Transactional inbox"
    - file.name == "Replay событий"
properties:
  file.name:
    displayName: Повторы
views:
  - type: table
    name: Повторы
    order:
      - file.name
```

```base
filters:
  or:
    - file.name == "Saga"
    - file.name == "Compensating action"
    - file.name == "CQRS"
    - file.name == "Eventual consistency"
    - file.name == "Event sourcing"
    - file.name == "Read model и projection"
    - file.name == "Monotonic reads"
    - file.name == "Causal consistency"
properties:
  file.name:
    displayName: Координация
views:
  - type: table
    name: Координация
    order:
      - file.name
```

```base
filters:
  or:
    - file.name == "Consumer design для event-driven систем"
    - file.name == "Consumer group"
    - file.name == "Partition key"
    - file.name == "Ordering guarantees"
    - file.name == "Rebalance"
    - file.name == "Эволюция схем событий"
    - file.name == "Версионирование событий"
    - file.name == "Backward и forward compatibility"
    - file.name == "Schema registry как идея"
properties:
  file.name:
    displayName: Контракт
views:
  - type: table
    name: Consumers и схемы
    order:
      - file.name
```

```base
filters:
  or:
    - file.inFolder("Общее/Программирование/Архитектура backend/Observability")
    - file.name == "Circuit breaker"
    - file.name == "Backpressure"
properties:
  file.name:
    displayName: Эксплуатация
views:
  - type: table
    name: Эксплуатация
    order:
      - file.name
```
