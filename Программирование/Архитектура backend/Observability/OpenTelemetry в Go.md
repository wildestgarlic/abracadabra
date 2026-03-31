---
type: note
created_at: 2026-03-27
theme: Программирование
topics:
  - Программирование
  - Backend
  - Observability
  - Go
status: active
aliases:
  - OTEL в Go
---

# OpenTelemetry в Go

## Коротко

OpenTelemetry в Go нужен, чтобы одинаково собирать логи, метрики и трейсы в одном сервисе и прокидывать контекст через границы HTTP, БД и очередей.

## Когда это нужно

- когда в сервисе уже есть внешние зависимости и сложно понять, где именно теряется время;
- когда нужен связный trace через HTTP, БД и async flow;
- когда observability должен быть не общей идеей, а конкретной реализацией в Go-сервисе.

## Главная идея

- `span` описывает кусок работы;
- `trace` связывает spans в один путь запроса;
- `context` переносит trace id дальше по цепочке;
- exporter отправляет данные в хранилище или агент;
- resource описывает сервис: имя, версия, окружение.

## Где это особенно полезно

- backend с несколькими зависимостями;
- distributed flow;
- outbox, saga, async processing;
- запросы, где непонятно, БД тормозит или проблема выше по стеку.

## Минимальный набор

1. Создать `TracerProvider`.
2. Настроить exporter.
3. Прокинуть `context.Context` через handler, service и repository.
4. Обернуть ключевые участки в spans.
5. Добавить атрибуты: `route`, `db.system`, `downstream`, `error`, `status`.

## Что стоит измерять

- входящий HTTP handler;
- обращение к Postgres;
- внешний HTTP/gRPC вызов;
- публикацию и потребление событий;
- места с таймаутами, ретраями и очередями.

## Визуализация

```mermaid
flowchart LR
    A["HTTP request"] --> B["handler span"]
    B --> C["service span"]
    C --> D["db span"]
    C --> E["downstream span"]
    B --> F["metrics / logs"]
```

## Мини-разбор

Минимальный сценарий:

1. входящий HTTP handler создаёт span;
2. тот же `context` уходит в service layer;
3. затем в repository и во внешний клиент;
4. в trace становится видно, где именно потерялась latency.

## Ошибки и цена решения

- делать spans слишком мелкими;
- не передавать context между слоями;
- не добавлять полезные атрибуты;
- включать tracing, но не уметь по нему ответить на вопрос “где время”.

## Что смотреть первым делом

- что идёт в `Observability для backend-сервиса`;
- какие spans есть на пути запроса;
- где теряется correlation между компонентами;
- есть ли отдельные сигналы для latency, errors и queue lag.

## Связи

- [[Correlation id и trace context]]
- [[Tracing для backend-сервиса]]
- [[Sampling в tracing]]
- [[Span design и границы трейса]]
- [[Observability для backend-сервиса]]
- [[00 Архитектурные паттерны backend-систем]]
- [[00 Event-driven и distributed flow]]
