---
type: note
created_at: 2026-03-28
theme: Программирование
topics:
  - Программирование
  - Backend
  - Архитектура
  - Event-Driven
status: active
aliases:
  - Доставка как минимум один раз
---

# At-least-once delivery

## Коротко

`At-least-once delivery` означает: событие может прийти повторно, но не должно тихо потеряться.

## Когда это нужно

- есть брокер и consumer acknowledgements;
- допустимы дубли, но недопустима потеря;
- система уже опирается на outbox, retry и replay.

## Главная идея

Практическая цена `at-least-once`:
- producer и relay могут публиковать повторно;
- broker и consumer могут переотправлять после сбоя;
- значит consumer обязан быть идемпотентным.

## Пример

`order.created` публикуется, consumer обработал событие, но `ack` потерялся. Брокер отдаёт событие ещё раз. Это не авария модели, а нормальный режим `at-least-once`.

## Ошибки и цена решения

- строить consumer как будто дублей не будет;
- обещать exactly-once там, где его нет;
- не иметь event id и dedup-стратегии.

## Связи

- [[Transactional outbox]]
- [[Идемпотентность в event-driven системах]]
- [[Дедупликация событий]]
- [[Replay событий]]
- [[Dead letter queue]]
- [[Exactly-once как маркетинг]]
