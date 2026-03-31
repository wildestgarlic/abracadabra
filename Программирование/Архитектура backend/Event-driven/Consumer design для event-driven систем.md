---
type: note
created_at: 2026-03-29
theme: Программирование
topics:
  - Программирование
  - Backend
  - Архитектура
  - Event-Driven
status: active
---

# Consumer design для event-driven систем

## Коротко

Хороший `consumer` проектируют не только вокруг “как читать сообщения”, а вокруг доставки, порядка, повторов, ребалансов и безопасной повторной обработки.

## Когда это нужно

- когда сервис читает события из Kafka, RabbitMQ, NATS или очереди задач;
- когда важны порядок, идемпотентность и предсказуемое поведение при сбоях;
- когда один и тот же сценарий должен переживать replay и rebalance.

## Главная идея

Главная ошибка в event-driven системах: сделать publisher надёжным, а consumer оставить “тонкой функцией обработки”.

На практике нужно сразу думать о:
- `consumer group`;
- `partition key`;
- `ordering guarantees`;
- `rebalance`;
- `at-most-once` vs `at-least-once`;
- `inbox` и дедупликации.
- `jobs`, `lease` и `retry/quarantine`, если обработка идёт через worker model.

## Мини-разбор

Если `payment.paid` обрабатывается несколькими инстансами:
- нужен ключ, который удерживает порядок по `order_id`;
- нужен механизм против дублей;
- нужен план, что происходит при rebalance в середине обработки.

## Ошибки и цена решения

- считать consumer “просто callback”;
- игнорировать ребаланс и повторную доставку;
- не закладывать идемпотентность в обработчик.

## Связи

- [[Consumer group]]
- [[Partition key]]
- [[Ordering guarantees]]
- [[Rebalance]]
- [[At-most-once vs at-least-once]]
- [[Inbox pattern]]
- [[Outbox + inbox]]
- [[Transactional inbox]]
- [[Идемпотентность в event-driven системах]]
- [[Background jobs и scheduler design]]
- [[Retry policy для jobs]]
