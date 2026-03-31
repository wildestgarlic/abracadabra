---
type: note
created_at: 2026-03-28
theme: Программирование
topics:
  - Программирование
  - Backend
  - Архитектура
  - Event-Driven
  - Postgres
status: active
aliases:
  - Read model
  - Projection
  - Проекция
---

# Read model и projection

## Коротко

`Read model` — это отдельная модель данных для чтения. `Projection` — процесс, который эту модель строит и обновляет.

## Когда это нужно

- write-side держит инварианты, но неудобен для чтения;
- UI, отчёты или search-like запросы требуют другую форму данных;
- допустим лаг между write-side и read-side;
- хочется пересобирать витрину отдельно от основной модели.

## Главная идея

Источник истины остаётся в write-side.

Projection:
- читает изменения;
- переводит их в удобную витрину;
- поддерживает read-side отдельно от доменной модели.

## Пример

`ordering` хранит aggregate заказа и публикует события.

Projection:
- читает `order.created`, `order.paid`, `order.cancelled`;
- обновляет таблицу `orders_read_model`;
- UI читает список заказов уже не из aggregate, а из витрины.

## Мини-разбор

Если нужен экран “все заказы клиента с последним статусом и суммой”, есть три варианта:

- читать напрямую из write-schema;
- собрать это через `materialized view`;
- завести отдельную projection-таблицу.

Если чтение сложное, частое и должно эволюционировать отдельно, projection обычно выигрывает у прямого чтения write-side.

## Ошибки и цена решения

- путать projection с источником истины;
- не продумать lag и replay;
- не иметь idempotent update для витрины;
- смешивать доменные инварианты и read-side удобство в одной таблице.

Цена решения:
- отдельная схема данных и код обновления;
- lag между write и read;
- необходимость мониторить replay, отставание и поломки витрины.

## Связи

- [[Projection lag]]
- [[Read-your-writes]]
- [[Read-after-write]]
- [[CQRS]]
- [[Eventual consistency]]
- [[Event sourcing]]
- [[Интеграционное событие]]
- [[Идемпотентность в event-driven системах]]
- [[Materialized view]]
- [[Read replica]]
- [[Cache-aside]]
- [[Observability для backend-сервиса]]
- [[00 Event-driven и distributed flow]]
