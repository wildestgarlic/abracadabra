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
  - Search engine as read-side
  - Elasticsearch / OpenSearch как read-side
---

# Поисковый движок как отдельный read-side

## Коротко

Search engine обычно нужен не вместо основной БД, а как отдельный read-side для полнотекста, ranking и search UX.

## Когда это нужно

- нужен полнотекст, ranking, подсветка, fuzzy search;
- Postgres full text уже упирается в качество или сценарий;
- search — отдельный продуктовый слой, а не маленький фильтр.

## Главная идея

Search engine почти всегда должен жить как projection:
- source of truth в основной БД;
- индекс обновляется асинхронно;
- lag и rebuild нужно принимать честно.

## Ошибки и цена решения

- использовать search engine как primary transactional store;
- не думать о rebuild и replay search-index;
- обещать мгновенную консистентность там, где её нет.

## Связи

- [[Read model и projection]]
- [[Eventual consistency]]
- [[Как выбирать базу данных для backend-систем]]
- [[SQL, NoSQL и polyglot persistence]]
