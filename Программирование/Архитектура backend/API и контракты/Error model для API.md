---
type: note
created_at: 2026-03-29
theme: Программирование
topics:
  - Программирование
  - Backend
  - API
status: active
---

# Error model для API

## Коротко

`Error model` нужен, чтобы клиент понимал не только то, что запрос сломался, но и что делать дальше.

## Когда это нужно

- API уже используют другие команды или внешние клиенты;
- ошибок становится больше одного `500`;
- важно различать retryable и non-retryable cases.

## Главная идея

Хорошая модель ошибок даёт:
- стабильный machine-readable `code`;
- человекочитаемое `message`;
- optional `details`;
- ясный HTTP status;
- понимание, можно ли повторять запрос.

## Пример

Для `POST /orders`:
- `409 order_conflict` — бизнес-конфликт, retry не поможет без изменения данных;
- `422 validation_error` — нужно исправить вход;
- `503 upstream_timeout` — retry допустим.

## Ошибки и цена решения

- использовать текст ошибки как контракт;
- смешивать в один `400` валидацию, business rule и security отказ;
- не разделять retryable и final failure.

## Связи

- [[API contract]]
- [[Backward compatibility для API]]
- [[Idempotent API]]
- [[Retries]]
- [[Fallback]]
