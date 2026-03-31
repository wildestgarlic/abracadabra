---
type: note
created_at: 2026-03-29
theme: Программирование
topics:
  - Программирование
  - Backend
  - Архитектура
status: active
---

# Provider error model

## Коротко

Внешние ошибки провайдера надо переводить в внутреннюю модель: retryable, final, degraded, manual-review.

## Когда это нужно

- provider отвечает нестабильными кодами и текстами;
- blind retry дорог;
- домену нужен не raw HTTP code, а понятный operational смысл.

## Главная идея

Хорошая внутренняя модель обычно различает:
- временный сбой;
- окончательный отказ;
- конфликт / duplicate case;
- неизвестное состояние, требующее reconciliation.

## Мини-разбор

Для payment provider:
- `503` может быть retryable;
- `402` или `card_declined` — бизнес-отказ;
- timeout может значить “эффект неизвестен”, а не “не произошёл”.

## Ошибки и цена решения

- тащить raw provider error до клиента и домена;
- одинаково ретраить любые 5xx/timeout;
- не иметь класса “unknown outcome”.

## Связи

- [[Outbound adapter для внешнего провайдера]]
- [[Error model для API]]
- [[Retry policy для jobs]]
- [[Идемпотентность платежа]]
