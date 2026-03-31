---
type: note
created_at: 2026-03-29
theme: Программирование
topics:
  - Программирование
  - Backend
  - Security
  - Billing
status: active
---

# Audit trail для денежных операций

## Коротко

Для money-flow нужен не просто лог, а внятный audit trail: кто инициировал действие, что произошло, какой был внешний reference и как восстановить цепочку событий.

## Когда это нужно

- есть платежи, возвраты, списания, ручные корректировки;
- важны разбор инцидентов и спорных операций;
- нужна трассируемость человека, сервиса и провайдера.

## Главная идея

В audit trail по деньгам обычно хочется видеть:
- business entity;
- actor или service principal;
- external reference;
- timestamp;
- итог операции и причину отказа;
- связку с trace/correlation id.

## Мини-разбор

Для `invoice.paid`:
- сохранили payment id, invoice id, provider reference;
- видно, это был webhook или ручной retry;
- можно восстановить путь до write API и consumer.

## Ошибки и цена решения

- писать только технические логи без business reference;
- не различать user action и machine action;
- хранить audit так, что по нему нельзя связать событие с итоговым effect.

## Связи

- [[Audit log]]
- [[Идемпотентность платежа]]
- [[Webhook design]]
- [[Correlation id и trace context]]
