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
  - Key-value store
  - Redis как хранилище
---

# Key-value store и Redis как хранилище

## Коротко

Key-value store отлично работает там, где доступ идёт по ключу, TTL и простым структурам, но почти никогда не должен быть единственным transactional source of truth сложного домена.

## Когда это нужно

- доступ почти всегда по ключу;
- нужна очень низкая latency;
- есть TTL, counters, rate limits, ephemeral state;
- write/read-path не требует сложных joins и rich queries.

## Главная идея

Redis особенно силён как:
- cache;
- session store;
- rate-limit store;
- coordination / lock-like primitive;
- ephemeral state.

Как основная БД он полезен только в узких сценариях, где модель действительно ключевая, а durability и query-shape соответствуют.

## Ошибки и цена решения

- пытаться построить сложный business domain только на Redis;
- хранить там всё подряд без стратегии persistence и recovery;
- путать key-value с универсальной базой.

## Связи

- [[Стратегии кэширования для backend-систем]]
- [[SQL, NoSQL и polyglot persistence]]
- [[Как выбирать базу данных для backend-систем]]
- [[Cache-aside]]
