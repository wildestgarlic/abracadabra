---
type: guide
created_at: 2026-03-29
theme: Программирование
topics:
  - Программирование
  - Backend
  - API
status: active
---

# 00 API и контракты для backend-систем

## Коротко

Это вход в внешний контракт сервиса: форма API, совместимость, пагинация, идемпотентные write-endpoint'ы, webhook и модель ошибок.

## С чего начать

- сначала зафиксировать [[API contract]];
- затем решить, как держать [[Backward compatibility для API]];
- для write-path сразу проверить [[Idempotent API]];
- для конкурентных update отдельно решить [[Lost update]], [[Optimistic locking в API]] и [[ETag и If-Match]];
- для списков не тянуть “просто limit/offset”, а выбрать [[Pagination strategy]];
- для read-endpoint'ов отдельно решить [[Filtering в API]], [[Sorting в API]] и [[Partial response в API]];
- для внешних событий и callback'ов отдельно держать [[Webhook design]];
- ошибки собирать через [[Error model для API]].

## Основные темы

- [[API contract]]
- [[Backward compatibility для API]]
- [[Pagination strategy]]
- [[Filtering в API]]
- [[Sorting в API]]
- [[Partial response в API]]
- [[Idempotent API]]
- [[Lost update]]
- [[Optimistic locking в API]]
- [[ETag и If-Match]]
- [[Webhook design]]
- [[Error model для API]]

## Связи

- [[00 Архитектурные паттерны backend-систем]]
- [[00 Security для backend-систем]]
- [[DDD для backend-систем]]
- [[Transactional outbox]]
- [[Идемпотентность платежа]]
