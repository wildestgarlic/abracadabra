---
type: note
created_at: 2026-03-29
theme: Программирование
topics:
  - Программирование
  - Backend
  - Event-Driven
status: active
---

# Outbox + inbox

## Коротко

`Outbox + inbox` — это симметричная схема: publisher надёжно публикует через outbox, consumer надёжно принимает через inbox.

## Когда это нужно

- когда между сервисами важны и отсутствие потери, и устойчивость к дублям;
- когда один сервис публикует, а другой пишет бизнес-состояние у себя;
- когда система держится на long-running process.

## Главная идея

Outbox закрывает дыру между БД и брокером у publisher. Inbox закрывает дыру между получением сообщения и бизнес-изменением у consumer.

## Пример

`order-service`:
- пишет `order.created` в outbox.

`billing-service`:
- принимает событие;
- пишет `message_id` в inbox;
- создаёт локальную запись об оплате;
- коммитит.

## Ошибки и цена решения

- внедрить только outbox и считать путь надёжным до конца;
- не различать message id и business id;
- не держать явные правила replay.

## Связи

- [[Transactional outbox]]
- [[Inbox pattern]]
- [[Transactional inbox]]
- [[Replay событий]]

