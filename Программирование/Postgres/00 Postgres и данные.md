---
type: map
created_at: 2026-03-22
theme: Программирование
topics:
  - Программирование
  - Postgres
  - Backend
status: active
aliases:
  - 00 Postgres
---

# 00 Postgres и данные

## Коротко

Это входная точка в заметки про Postgres, транзакции, чтение под нагрузкой и data-side решения в backend-системах.

## Структура раздела

- В корне `Общее/Программирование/Postgres/` лежат маршрут и основные рабочие темы.
- Отсюда удобно идти по трём линиям: производительность, корректность и read-heavy архитектура.

## С чего начать

- Если нужен общий учебный маршрут, начать с [[План изучения Postgres]].
- Если сначала неясно, нужна ли вообще SQL-база или уже другой класс хранилища, начать с [[Как выбирать базу данных для backend-систем]].
- Если интересует конкуренция и корректность, идти в транзакции и connection pooling.
- Если интересует read-heavy архитектура, идти в cache-aside, read replica и materialized view.
- Если нужен именно маршрут по кэшированию, начать с [[Стратегии кэширования для backend-систем]].
- Если нужен мягкий вход через визуальные аналогии, открыть [[Занимательная манга. Базы данных]].

## Фундамент

- [[План изучения Postgres]]
- [[Индексы в Postgres: практические примеры]]
- [[Курсорная пагинация]]
- [[Как читать EXPLAIN ANALYZE в Postgres]]
- [[Безопасное создание индексов в production]]
- [[pg_stat_statements]]
- [[VACUUM, autovacuum и bloat в Postgres]]
- [[HOT updates в Postgres]]
- [[Размеры таблиц и индексов в Postgres]]
- [[Уровни изоляции транзакций]]
- [[Блокировки в Postgres]]
- [[Deadlocks в Postgres]]
- [[SELECT FOR UPDATE, SKIP LOCKED и NOWAIT в Postgres]]
- [[Connection pooling]]
- [[Partitioning в Postgres]]
- [[JSONB trade-offs в Postgres]]
- [[Replication lag в Postgres]]

## Чтение под нагрузкой

- [[Стратегии кэширования для backend-систем]]
- [[VIEW в Postgres]]
- [[Cache-aside]]
- [[Инвалидация кэша]]
- [[Cache stampede]]
- [[Hot key]]
- [[Negative caching]]
- [[Singleflight и request coalescing]]
- [[Stale-while-revalidate]]
- [[Cache warming]]
- [[Write-through и write-behind]]
- [[Read model и projection]]
- [[Read-after-write]]
- [[Read replica]]
- [[Replication lag в Postgres]]
- [[Materialized view]]

## Архитектурные связи

- [[Как выбирать базу данных для backend-систем]]
- [[OLTP и OLAP]]
- [[SQL, NoSQL и polyglot persistence]]
- [[pgvector vs отдельная vector DB]]
- [[CQRS]]
- [[Read model и projection]]
- [[Transactional outbox]]
- [[Observability для backend-сервиса]]
- [[00 Архитектурные паттерны backend-систем]]

## Как использовать эту карту

- На каждую тему отвечать: она решает проблему корректности, производительности или read-модели.
- Не лечить архитектурой то, что сначала надо лечить схемой, индексами и запросами.
- Всегда держать в голове цену stale data, lag и конкурентных конфликтов.
- Для производительности сначала разбирать запросы, `EXPLAIN ANALYZE` и индексы, а уже потом думать о более тяжёлой архитектуре.

## Практика production

- [[Partitioning в Postgres]]
- [[Replication lag в Postgres]]
- [[JSONB trade-offs в Postgres]]
- [[HOT updates в Postgres]]

## Быстрые подборки

```base
filters:
  and:
    - file.inFolder("Общее/Программирование/Postgres")
    - status == "active"
    - file.name != "00 Postgres и данные"
properties:
  file.name:
    displayName: Postgres
views:
  - type: table
    name: Активные темы
    limit: 12
    order:
      - file.name
```

```base
filters:
  or:
    - file.name == "План изучения Postgres"
    - file.name == "Индексы в Postgres: практические примеры"
    - file.name == "Как читать EXPLAIN ANALYZE в Postgres"
    - file.name == "Уровни изоляции транзакций"
properties:
  file.name:
    displayName: Старт
views:
  - type: table
    name: Стартовый маршрут
    order:
      - file.name
```

```base
filters:
  or:
    - file.name == "Partitioning в Postgres"
    - file.name == "Replication lag в Postgres"
    - file.name == "JSONB trade-offs в Postgres"
    - file.name == "HOT updates в Postgres"
properties:
  file.name:
    displayName: Практика
views:
  - type: table
    name: Практика
    order:
      - file.name
```

```base
filters:
  or:
    - file.name == "Уровни изоляции транзакций"
    - file.name == "Блокировки в Postgres"
    - file.name == "Deadlocks в Postgres"
    - file.name == "SELECT FOR UPDATE, SKIP LOCKED и NOWAIT в Postgres"
    - file.name == "Connection pooling"
    - file.name == "HOT updates в Postgres"
properties:
  file.name:
    displayName: Корректность
views:
  - type: table
    name: Корректность
    order:
      - file.name
```

```base
filters:
  or:
    - file.name == "VIEW в Postgres"
    - file.name == "Стратегии кэширования для backend-систем"
    - file.name == "Cache-aside"
    - file.name == "Инвалидация кэша"
    - file.name == "Cache stampede"
    - file.name == "Hot key"
    - file.name == "Negative caching"
    - file.name == "Singleflight и request coalescing"
    - file.name == "Stale-while-revalidate"
    - file.name == "Cache warming"
    - file.name == "Write-through и write-behind"
    - file.name == "Read replica"
    - file.name == "Replication lag в Postgres"
    - file.name == "Materialized view"
properties:
  file.name:
    displayName: Чтение
views:
  - type: table
    name: Чтение
    order:
      - file.name
```

```base
filters:
  or:
    - file.name == "Read replica"
    - file.name == "Materialized view"
    - file.name == "VIEW в Postgres"
properties:
  file.name:
    displayName: Проекции
views:
  - type: table
    name: Проекции
    order:
      - file.name
```
