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
  - Transactional vs analytical workloads
---

# OLTP и OLAP

## Коротко

`OLTP` нужен для транзакционного write-path и точечных запросов. `OLAP` нужен для аналитики, агрегаций и длинных сканов по большим массивам данных.

## Когда это нужно

- команда спорит между Postgres и ClickHouse;
- один и тот же store пытаются сделать и source of truth, и BI-хранилище;
- непонятно, почему “аналитический” запрос ломает обычный backend.

## Главная идея

`OLTP`:
- много коротких транзакций;
- строгие инварианты;
- точечные чтения и записи;
- индексы и корректность важнее массового скана.

`OLAP`:
- длинные чтения;
- агрегаты и отчёты;
- сканы по большим диапазонам;
- columnar storage и компрессия важнее частых update.

## Пример

- заказ, платёж, остаток: `OLTP`;
- аналитика по событиям, cohort, revenue dashboard: `OLAP`.

## Ошибки и цена решения

- тащить тяжёлую аналитику в source-of-truth базу;
- считать ClickHouse заменой transaction DB;
- строить product backend сразу на columnar engine.

## Связи

- [[Как выбирать базу данных для backend-систем]]
- [[Колоночная база данных и ClickHouse]]
- [[00 Postgres и данные]]
- [[Read model и projection]]
