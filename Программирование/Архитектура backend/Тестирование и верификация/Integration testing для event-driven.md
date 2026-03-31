---
type: note
created_at: 2026-03-29
theme: Программирование
topics:
  - Программирование
  - Backend
  - Testing
  - Event-Driven
status: active
---

# Integration testing для event-driven

## Коротко

В event-driven системах integration test нужен не ради “галочки”, а чтобы проверить commit, outbox, delivery и side effect как один путь.

## Когда это нужно

- есть outbox/inbox;
- важны идемпотентность и duplicate handling;
- бизнес-эффект проходит через broker и consumer.

## Главная идея

Проверять надо не только публикацию события, но и:
- запись в БД;
- публикацию/чтение из очереди;
- обработку consumer;
- финальный observable effect.

## Мини-разбор

`OrderCreated`:
- создаём заказ;
- проверяем запись в outbox;
- прогоняем consumer;
- убеждаемся, что reservation создан и дубль не ломает систему.

## Ошибки и цена решения

- тестировать только producer;
- не проверять replay и duplicate delivery;
- строить тесты, которые не детерминированы и падают случайно.

## Связи

- [[Transactional outbox]]
- [[Inbox pattern]]
- [[Replay событий]]
- [[Идемпотентность в event-driven системах]]
