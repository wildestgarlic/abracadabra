---
type: note
created_at: 2026-03-22
theme: Программирование
topics:
  - Программирование
  - Backend
  - Архитектура
  - Observability
status: active
aliases:
  - Observability for backend service
  - Наблюдаемость для backend-сервиса
---

# Observability для backend-сервиса

## Коротко

`Observability` нужна, чтобы по внешним симптомам понять внутреннее состояние сервиса: где он тормозит, что ломается, какие запросы деградируют и где проходит граница между проблемой кода, базы, очереди и внешней зависимости.

## Когда это нужно

- когда сервис уже живёт под нагрузкой или имеет критичные пользовательские сценарии;
- когда есть фоновые процессы, очереди, кэш или внешние зависимости;
- когда без сигналов сложно отличить баг, деградацию и инфраструктурный сбой.

## Главная идея

Без наблюдаемости большинство backend-паттернов остаются наполовину слепыми:
- retry без метрик может устроить шторм;
- outbox без lag metric может тихо зависнуть;
- saga без correlation id превращается в неотслеживаемую цепочку;
- cache-aside без hit rate почти невозможно оценить.

## Основные слои

### 1. Logs

Что дают:
- подробный контекст конкретного запроса или ошибки;
- разбор редких и “грязных” сценариев;
- объяснение “что именно случилось”.

Хорошие признаки:
- structured logs;
- request id / correlation id;
- явные поля, а не большие строки текста;
- разумный уровень шума.

### 2. Metrics

Что дают:
- общую картину по системе;
- latency, throughput, error rate;
- состояние очередей, кэшей, БД и фоновых задач;
- обнаружение деградации раньше, чем пользователь пожаловался.

Хорошие признаки:
- есть чёткие service-level метрики;
- метрики покрывают и бизнес-поток, и техническое здоровье;
- есть понятные алерты, а не свалка графиков.

### 3. Tracing

Что даёт:
- путь запроса через сервисы и зависимости;
- понимание, где именно потеряна latency;
- разбор distributed flow и частичных сбоев.

Особенно полезен для:
- HTTP -> service -> Postgres;
- API -> outbox -> broker -> consumer;
- saga и длинных orchestration flow.

## Визуализация

```mermaid
flowchart LR
    A["Request"] --> B["Backend service"]
    B --> C["Logs"]
    B --> D["Metrics"]
    B --> E["Traces"]
    B --> F["Postgres / Redis / Broker / Downstream"]
```

## Минимум, который должен быть почти у каждого сервиса

### Logs

- request id;
- route / handler;
- error type;
- downstream name;
- latency ключевых вызовов;
- saga id / event id, если сервис событийный.

### Metrics

- request count;
- request latency;
- error rate;
- in-flight requests;
- DB latency;
- cache hit / miss;
- queue lag или outbox lag;
- retries;
- timeout count.

### Traces

- входящий запрос;
- вызов БД;
- вызовы внешних сервисов;
- publish / consume событий;
- ключевые фазы long-running flow.

## Мини-разбор

### Сценарий: order creation

Полезно видеть:
- сколько времени занял HTTP handler;
- сколько заняла запись в Postgres;
- записалось ли событие в outbox;
- каков lag до публикации;
- дошло ли событие до consumer;
- сколько времени занял payment call.

Если этого нет, виден только итог: “пользователь пожаловался, что заказ создаётся долго”.

## Что особенно важно для этих тем

### 1. Postgres

Нужно видеть:
- slow queries;
- pool saturation;
- lock wait;
- error rate;
- время транзакций.

### 2. Outbox и event-driven flow

Нужно видеть:
- размер очереди `pending` в outbox;
- lag публикации;
- число publish errors;
- duplicate event rate;
- consumer lag.

### 3. Read model и projection

Нужно видеть:
- projection lag;
- projection failures;
- replay duration;
- stale-read incidents;
- размер очереди обновления витрины, если она есть.

### 4. Cache-aside

Нужно видеть:
- hit rate;
- miss rate;
- fallback latency в БД;
- stampede-похожие пики miss'ов.

### 5. Saga

Нужно видеть:
- saga id;
- текущий шаг;
- время на шаг;
- compensation rate;
- stuck sagas.

## Ошибки и цена решения

### 1. Много логов, но без структуры

Такой лог сложно искать, агрегировать и связывать между сервисами.

### 2. Метрики без actionable смысла

Если вы не знаете, какое решение примете по графику, метрика может быть лишней.

### 3. Трейсы включены, но correlation не проходит через систему

Тогда карта запроса рвётся в самых интересных местах.

### 4. Нет связи между техническими и бизнес-сигналами

Важно видеть не только `500 errors`, но и:
- сколько заказов зависло;
- сколько писем отправилось дважды;
- сколько событий outbox висят слишком долго.

## Какой минимальный observability contract полезен

Для каждого сервиса полезно заранее определить:

1. какие 3-5 основных пользовательских сценариев он обслуживает;
2. где у него проходит [[Critical path]];
3. какие 3-5 технических деградаций для него критичны;
4. какие метрики, логи и trace span нужны, чтобы это заметить.

## Практическое правило

Если паттерн меняет поведение системы под нагрузкой или при сбоях, у него должен быть свой наблюдаемый сигнал.

Иначе вы внедряете архитектуру, поведение которой потом не можете уверенно объяснить.

## Связи

- [[Трейсинг и метрики для backend-систем]]
- [[Метрики для backend-сервиса]]
- [[Tracing для backend-сервиса]]
- [[RED и USE как рабочие модели метрик]]
- [[SLI, SLO и error budget]]
- [[Cardinality и labels в метриках]]
- [[Sampling в tracing]]
- [[Span design и границы трейса]]
- [[Технические и бизнес-метрики]]
- [[Паттерны нагруженных backend-систем]]
- [[Critical path]]
- [[Correlation id и trace context]]
- [[Transactional outbox]]
- [[Saga]]
- [[Cache-aside]]
- [[Fallback]]
- [[Shed load]]
- [[Circuit breaker]]
- [[Rate limiting]]
- [[Backpressure]]
- [[Bulkhead]]
- [[Graceful degradation]]
- [[Read replica]]
- [[Materialized view]]
- [[CQRS]]
- [[Read model и projection]]
