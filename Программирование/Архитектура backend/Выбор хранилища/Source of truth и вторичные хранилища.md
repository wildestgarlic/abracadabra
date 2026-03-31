---
type: note
created_at: 2026-03-28
theme: Программирование
topics:
  - Программирование
  - Backend
  - Архитектура
  - Data
status: active
aliases:
  - Канонический источник истины
  - Source of truth
---

# Source of truth и вторичные хранилища

## Коротко

Как только в системе больше одной БД, нужно явно назвать, где каноническая правда, а где только ускоритель, индекс или аналитическая копия.

## Когда это нужно

- есть cache, search, analytics, vector store или read-model;
- система уже ушла в polyglot persistence;
- команда спорит, “где смотреть правильное состояние”.

## Главная идея

Обычно схема здоровой системы такая:
- один основной source of truth;
- остальные хранилища обслуживают отдельные read/use case;
- обновляются через события, projection или controlled sync.

Если этого нет, система быстро начинает спорить сама с собой.

## Пример

- `Postgres` как source of truth для заказа;
- `Redis` как cache;
- `ClickHouse` как analytics;
- `OpenSearch` как search read-side;
- `vector store` как retrieval layer.

Правильное состояние заказа ищем не в search и не в cache, а в source of truth.

## Ошибки и цена решения

- не назвать канонический store явно;
- читать бизнес-правду из search-индекса;
- использовать вторичное хранилище как будто оно строго консистентно;
- не принять лаг между source of truth и secondary stores.

## Связи

- [[Как выбирать базу данных для backend-систем]]
- [[SQL, NoSQL и polyglot persistence]]
- [[Read model и projection]]
- [[Eventual consistency]]
- [[Поисковый движок как отдельный read-side]]
