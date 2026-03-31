---
type: note
created_at: 2026-03-29
theme: Программирование
topics:
  - Программирование
  - Backend
  - Testing
  - API
status: active
---

# Contract testing

## Коротко

`Contract testing` проверяет, что producer и consumer всё ещё согласованы по внешнему контракту без тяжёлого full e2e.

## Когда это нужно

- есть публичный API или webhook;
- несколько клиентов зависят от одного контракта;
- breaking changes опасны, а ручная проверка нестабильна.

## Главная идея

Контракт проверяется как обещание:
- shape request/response;
- обязательные поля;
- коды ошибок;
- совместимость изменений.

## Пример

`POST /orders`:
- consumer ожидает `order_id`, `status`;
- producer не должен внезапно убрать `status` или сменить формат ошибки.

## Ошибки и цена решения

- считать contract testing заменой integration tests;
- тестировать только happy path;
- не покрывать error contract и pagination shape.

## Связи

- [[API contract]]
- [[Backward compatibility для API]]
- [[Webhook design]]
- [[Error model для API]]
