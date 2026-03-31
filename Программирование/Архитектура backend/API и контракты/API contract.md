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

# API contract

## Коротко

`API contract` — это обещание сервиса клиенту: какие поля, коды, эффекты и ограничения клиент может считать стабильными.

## Когда это нужно

- есть внешний HTTP/gRPC API;
- endpoint'ы начинают жить дольше одного релиза;
- несколько клиентов зависят от одинакового поведения;
- нужен спокойный evolution без случайных breaking changes.

## Главная идея

Контракт — это не только схема JSON.

Он включает:
- входные поля;
- выходные поля;
- error model;
- идемпотентность;
- порядок и формат pagination;
- правила совместимости при изменениях.

## Пример

`POST /orders`:
- принимает `customer_id`, `items`, `payment_method`;
- возвращает `order_id`, `status`, `created_at`;
- поддерживает `Idempotency-Key`;
- ошибки валидируются в одном формате, а не “как получится”.

## Ошибки и цена решения

- считать контрактом только OpenAPI-спеку;
- ломать поле или код ответа “потому что фронт тоже наш”;
- забывать про semantical contract: duplicate-safe write, pagination, error codes.

## Связи

- [[Backward compatibility для API]]
- [[Idempotent API]]
- [[Pagination strategy]]
- [[Error model для API]]
- [[Webhook design]]
