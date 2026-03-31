---
type: note
created_at: 2026-03-28
theme: Программирование
topics:
  - Программирование
  - Backend
  - Архитектура
  - Observability
status: active
aliases:
  - High cardinality metrics
---

# Cardinality и labels в метриках

## Коротко

Плохие labels могут убить observability stack быстрее, чем отсутствие половины метрик.

## Когда это нужно

- метрики уже есть, но их становится слишком много;
- хочется добавить `user_id`, `order_id`, `request_id` в label;
- Prometheus или другой backend начинает пухнуть и тормозить.

## Главная идея

В label хорошо класть:
- route;
- method;
- service;
- dependency;
- outcome class.

Плохо класть:
- id пользователя;
- id заказа;
- trace id;
- почти уникальные значения.

## Ошибки и цена решения

- делать metrics из per-request данных;
- путать trace attributes и metric labels;
- не ограничивать cardinality на старте.

## Связи

- [[Метрики для backend-сервиса]]
- [[Tracing для backend-сервиса]]
- [[Sampling в tracing]]
- [[Трейсинг и метрики для backend-систем]]
