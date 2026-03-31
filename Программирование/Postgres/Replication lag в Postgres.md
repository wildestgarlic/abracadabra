---
type: note
created_at: 2026-03-29
theme: Программирование
topics:
  - Программирование
  - Backend
  - Postgres
status: active
---

# Replication lag в Postgres

## Коротко

`Replication lag` — это цена replica-read: запись уже закоммичена на primary, но ещё не видна на replica.

## Когда это нужно

- есть [[Read replica]];
- часть чтений уходит не на primary;
- команда спорит, где stale data допустима, а где уже нет.

## Главная идея

Replica полезна только если лаг осознан:
- какие endpoint'ы можно вести на replica;
- где нужен [[Read-after-write]];
- какие сигналы показывают, что lag уже бизнес-опасен.

## Мини-разбор

После `POST /orders`:
- экран подтверждения нельзя читать с replica;
- список старых заказов для менеджера обычно можно;
- при росте lag routing может временно вернуть часть чтений на primary.

## Ошибки и цена решения

- мониторить replica, но не lag;
- считать lag чисто технической метрикой, а не частью product behavior;
- отправлять проверки инвариантов на replica.

## Связи

- [[Read replica]]
- [[Read-after-write]]
- [[Eventual consistency]]
- [[Observability для backend-сервиса]]
