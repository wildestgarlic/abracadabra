---
type: note
created_at: 2026-03-29
theme: Программирование
topics:
  - Программирование
  - Backend
  - Security
status: active
---

# Где проверять права в backend

## Коротко

Проверка прав — это не только middleware. Важно разделить transport-level check, application-level policy и доменные инварианты.

## Когда это нужно

- есть спор “проверять в handler или глубже”;
- одни и те же действия доступны разным ролям и контекстам;
- API и background flows должны использовать одну policy-модель.

## Главная идея

Обычно слой такой:
- на входе грубо режем анонимов и явно запрещённые роли;
- в application layer проверяем policy для use case;
- домен держит свои инварианты и не полагается только на HTTP middleware.

## Мини-разбор

`CancelOrder`:
- middleware проверяет, что caller аутентифицирован;
- application service проверяет, что у него есть право отмены;
- aggregate всё равно запрещает отмену уже финализированного заказа.

## Ошибки и цена решения

- держать всю authz только в controller;
- дублировать policy в каждом handler;
- путать бизнес-инвариант и permission check.

## Связи

- [[RBAC vs ABAC]]
- [[Command handler]]
- [[Application service]]
- [[Инварианты заказа]]
