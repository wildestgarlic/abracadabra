---
type: note
created_at: 2026-03-28
theme: Программирование
topics:
  - Программирование
  - Backend
  - Архитектура
  - Observability
status: active
aliases:
  - RED
  - USE
---

# RED и USE как рабочие модели метрик

## Коротко

`RED` и `USE` — это не теория ради теории, а простой способ быстро не забыть ключевые классы метрик.

## Что это

`RED` для сервиса:
- Rate
- Errors
- Duration

`USE` для ресурса:
- Utilization
- Saturation
- Errors

## Главная идея

`RED` отвечает на вопрос:
- как чувствует себя сервис с точки зрения запроса.

`USE` отвечает на вопрос:
- как чувствует себя конкретный ресурс: pool, queue, CPU, DB, worker.

## Пример

Для API:
- RED по HTTP handler.

Для Postgres pool:
- USE по соединениям и wait time.

Для queue:
- USE по depth, lag, saturation consumer.

## Связи

- [[Метрики для backend-сервиса]]
- [[Observability для backend-сервиса]]
- [[SLI, SLO и error budget]]
- [[Трейсинг и метрики для backend-систем]]
