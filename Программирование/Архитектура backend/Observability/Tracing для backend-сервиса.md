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
  - Distributed tracing
---

# Tracing для backend-сервиса

## Коротко

Tracing нужен, чтобы видеть не только факт деградации, но и путь запроса через handler, DB, downstream, broker и consumers.

## Когда это нужно

- есть несколько зависимостей;
- latency непонятно где теряется;
- сценарии проходят через async flow и несколько сервисов.

## Главная идея

Хороший tracing отвечает на вопросы:
- где время;
- где ошибка;
- какой шаг был последним успешным;
- как один сценарий прошёл через систему.

## Пример

Один trace по заказу должен показывать:
- HTTP handler;
- запись в Postgres;
- outbox relay;
- consumer платежа;
- вызов PSP;
- compensation, если была.

## Ошибки и цена решения

- включить tracing, но не иметь полезных spans;
- не прокидывать context через async-границы;
- строить trace так глубоко, что он сам становится шумом.

## Связи

- [[OpenTelemetry в Go]]
- [[Correlation id и trace context]]
- [[Span design и границы трейса]]
- [[Sampling в tracing]]
- [[Трейсинг и метрики для backend-систем]]
