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
  - Columnar database
  - ClickHouse как класс
---

# Колоночная база данных и ClickHouse

## Коротко

Колоночная БД нужна для аналитических чтений, больших сканов и дешёвых агрегатов, а не как прямая замена transaction DB.

## Когда это нужно

- запросы аналитические, а не transaction-heavy;
- данные append-heavy;
- нужны дешёвые сканы по большим объёмам;
- BI / product analytics уже давят на OLTP-хранилище.

## Главная идея

Columnar engine выигрывает там, где читают много строк, но мало столбцов, и где важны:
- compression;
- scan speed;
- aggregation speed.

## Пример

Хорошо:
- событийная аналитика;
- продуктовые воронки;
- dashboards и отчёты.

Плохо:
- заказ и оплата как transaction source of truth;
- частые row-level update с жёсткими инвариантами.

## Ошибки и цена решения

- выбирать ClickHouse, когда на самом деле проблема в плохих индексах и запросах в Postgres;
- тащить туда OLTP-write path;
- не иметь канала доставки и контроля свежести analytics-read-side.

## Связи

- [[OLTP и OLAP]]
- [[Как выбирать базу данных для backend-систем]]
- [[SQL, NoSQL и polyglot persistence]]
- [[Read model и projection]]
