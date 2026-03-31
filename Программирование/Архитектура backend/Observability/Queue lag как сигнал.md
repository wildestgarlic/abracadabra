---
type: note
created_at: 2026-03-29
theme: Программирование
topics:
  - Программирование
  - Backend
  - Observability
  - Event-Driven
status: active
---

# Queue lag как сигнал

## Коротко

Для event-driven систем `queue lag` часто важнее голого consumer error rate: он раньше показывает, что система перестаёт успевать.

## Когда это нужно

- есть broker, consumers и projection;
- есть backlog и delayed processing;
- важно ловить отставание до того, как продукт начнёт явно ломаться.

## Главная идея

Смотреть надо не только ошибки, но и:
- depth/backlog;
- age oldest message;
- consumer throughput;
- lag по partition или group.

Иначе сервис “ещё работает”, но продукт уже живёт на старых данных.

## Мини-разбор

Если projection consumer не падает, но lag вырос с `2s` до `10m`, у тебя уже инцидент для read-side, даже при нулевых 5xx.

## Ошибки и цена решения

- смотреть только CPU и error rate;
- не иметь product threshold на lag;
- не различать temporary spike и устойчивое накопление хвоста.

## Связи

- [[Consumer group]]
- [[Replay событий]]
- [[Read model и projection]]
- [[Eventual consistency]]
- [[Alerting]]
