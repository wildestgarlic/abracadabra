---
type: note
created_at: 2026-03-27
theme: Программирование
topics:
  - Программирование
  - Postgres
  - Backend
status: active
aliases:
  - Размер таблиц и индексов в Postgres
---

# Размеры таблиц и индексов в Postgres

## Коротко

Эта заметка про то, как быстро понять, что именно разрослось в Postgres: сама таблица, индексы или всё вместе.

## Основные функции

- `pg_relation_size(rel)` — размер самой таблицы или индекса;
- `pg_table_size(rel)` — таблица вместе с TOAST;
- `pg_indexes_size(rel)` — суммарный размер индексов;
- `pg_total_relation_size(rel)` — таблица + TOAST + индексы;
- `pg_size_pretty(size)` — перевод в читаемый формат.

## Когда что использовать

- если нужен размер данных без индексов, брать `pg_relation_size`;
- если нужен объём всей таблицы как хранилища, брать `pg_table_size`;
- если надо понять цену индексов, брать `pg_indexes_size`;
- если нужен общий footprint объекта, брать `pg_total_relation_size`.

## Пример запроса

```sql
select
    relname,
    pg_size_pretty(pg_relation_size(oid)) as table_size,
    pg_size_pretty(pg_indexes_size(oid)) as indexes_size,
    pg_size_pretty(pg_total_relation_size(oid)) as total_size
from pg_class
where relkind = 'r'
order by pg_total_relation_size(oid) desc;
```

## Как это читать

- большая `table_size` говорит о массиве данных;
- большая `indexes_size` говорит о дорогой индексации;
- большой `total_size` показывает итоговую цену объекта на диске.

## Полезные выводы

- не путать размер таблицы с размером индексов;
- не ставить тяжёлый индекс, не понимая его цены;
- смотреть размер вместе с bloat и query pattern;
- сравнивать до и после добавления индекса.

## Связи

- [[VACUUM, autovacuum и bloat в Postgres]]
- [[Индексы в Postgres: практические примеры]]
- [[Как читать EXPLAIN ANALYZE в Postgres]]
- [[00 Postgres и данные]]
