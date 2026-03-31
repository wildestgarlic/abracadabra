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
  - Span design
---

# Span design и границы трейса

## Коротко

Смысл span design в том, чтобы trace помогал думать о системе, а не был бесформенной простынёй из сотен бессмысленных span.

## Когда это нужно

- tracing уже включён;
- spans становятся слишком мелкими или слишком пустыми;
- трудно понять, где логическая граница операции.

## Главная идея

Хорошие spans обычно совпадают с реальными шагами работы:
- handler;
- service operation;
- DB query group;
- downstream call;
- publish / consume event;
- saga step.

## Ошибки и цена решения

- спан на каждый внутренний метод;
- отсутствуют атрибуты и outcome;
- trace отражает кодовые слои, но не сценарий.

## Связи

- [[Tracing для backend-сервиса]]
- [[Correlation id и trace context]]
- [[OpenTelemetry в Go]]
- [[Как проектировать отказоустойчивый DDD backend-сервис]]
