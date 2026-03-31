---
type: guide
created_at: 2026-03-28
theme: Программирование
topics:
  - Программирование
  - Backend
  - Архитектура
  - DDD
  - Resilience
status: active
---

# Как проектировать отказоустойчивый DDD backend-сервис

## Коротко

Это короткая рабочая карта: как пройти путь от доменной модели до устойчивой эксплуатации без хаоса и модных лишних паттернов.

## Шаг 1. Сначала домен

- [[Ubiquitous language]]
- [[Bounded context]]
- [[Агрегат и aggregate root]]
- [[Transactional boundary]]

Вопрос:
- что обязано быть истинным внутри одного commit.

## Шаг 2. Потом write-side

- [[Command handler]]
- [[Application service]]
- [[Repository]]
- [[Unit of work]]
- [[Domain service]]

Вопрос:
- где живёт orchestration, а где живут инварианты.

## Шаг 3. Потом события

- [[Доменные события]]
- [[Интеграционное событие]]
- [[Transactional outbox]]
- [[At-least-once delivery]]

Вопрос:
- что остаётся внутри модели, а что публикуется наружу.

## Шаг 4. Потом distributed flow

- [[Saga]]
- [[Compensating action]]
- [[Eventual consistency]]
- [[Read model и projection]]

Вопрос:
- где допустим лаг, а где нужен строгий write-path.

## Шаг 5. Потом внешний API

- [[00 API и контракты для backend-систем]]
- [[API contract]]
- [[Idempotent API]]
- [[Error model для API]]
- [[Webhook design]]

Вопрос:
- что именно сервис обещает клиенту и как это обещание переживает retry, lag и релизы.

## Шаг 6. Потом проверяемость

- [[00 Тестирование backend-систем]]
- [[Contract testing]]
- [[Integration testing для event-driven]]
- [[Replay testing]]
- [[Failure injection]]

Вопрос:
- чем именно ты докажешь, что система переживает дубли, лаг, нагрузку и отказ downstream.

## Шаг 7. Потом отказоустойчивость

- [[Critical path]]
- [[Timeouts и deadlines]]
- [[Retries]]
- [[Circuit breaker]]
- [[Fallback]]
- [[Bulkhead]]
- [[Shed load]]
- [[Graceful degradation]]

Вопрос:
- что именно сервис обязан сохранить при отказе.

## Шаг 8. Потом наблюдаемость

- [[Observability для backend-сервиса]]
- [[Correlation id и trace context]]
- [[OpenTelemetry в Go]]

Вопрос:
- как доказать, что система реально работает под лагом, дублями и сбоями.

## Мини-чеклист

- границы контекстов понятны;
- aggregate держит свои инварианты;
- write-path атомарен внутри своего контекста;
- наружу выходят integration events, а не сырые внутренности;
- consumer переживает дубли и replay;
- read-side честно живёт с lag;
- у сервиса есть critical path и сигналы деградации.

## Связи

- [[00 Архитектурные паттерны backend-систем]]
- [[00 Event-driven и distributed flow]]
- [[Паттерны нагруженных backend-систем]]
- [[Заказ, оплата, склад и уведомления: сквозной кейс]]
- [[Подписка, биллинг и dunning: сквозной кейс]]
- [[Каталог, поиск и рекомендации: сквозной кейс]]
