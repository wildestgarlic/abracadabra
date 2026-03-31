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

# Transactional inbox

## Коротко

`Transactional inbox` — это частный вариант inbox, где запись о полученном сообщении и локальное бизнес-изменение входят в одну транзакцию.

## Когда это нужно

- когда consumer пишет в свою SQL-БД;
- когда повтор одного message должен стать безопасным no-op;
- когда важно переживать crash между “получил message” и “изменил данные”.

## Главная идея

Если запись в inbox и бизнес-изменение не коммитятся вместе, остаётся дыра: consumer может применить эффект, но забыть, что уже обработал message.

## Пример

В одной транзакции:
- `insert into inbox_messages(message_id, handler_name, processed_at ...)`
- обновление локального состояния;
- commit.

## Ошибки и цена решения

- писать inbox отдельно от бизнес-данных;
- не делать уникальный ключ по `message_id + handler`;
- путать inbox с outbox.

## Связи

- [[Inbox pattern]]
- [[Outbox + inbox]]
- [[Transactional boundary]]
- [[Идемпотентность в event-driven системах]]

