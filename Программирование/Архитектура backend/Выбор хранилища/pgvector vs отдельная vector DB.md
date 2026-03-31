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
  - pgvector vs vector database
---

# pgvector vs отдельная vector DB

## Коротко

Если vector search ещё рядом с основным transactional контекстом и объём умеренный, часто достаточно `pgvector`. Отдельная vector DB нужна, когда similarity search становится самостоятельным тяжёлым слоем.

## Когда это нужно

- embeddings уже есть;
- непонятно, оставаться ли в Postgres;
- retrieval начинает расти по объёму, latency или изоляции нагрузки.

## Главная идея

`pgvector` хорош, когда:
- хочется меньше moving parts;
- metadata и source of truth уже рядом в Postgres;
- команда хочет начать просто.

Отдельная vector DB нужна, когда:
- similarity search уже очень тяжёлый;
- нужно отдельное масштабирование retrieval;
- хочется изолировать vector workload от OLTP-базы.

## Практическое правило

Сначала честно ответить:
- сколько embeddings;
- какой QPS;
- насколько retrieval критичен;
- больно ли нагружать тот же Postgres.

Если ответ пока “умеренно”, чаще выигрывает `pgvector`.

## Связи

- [[Векторная база данных]]
- [[Как выбирать базу данных для backend-систем]]
- [[00 Postgres и данные]]
- [[SQL, NoSQL и polyglot persistence]]
