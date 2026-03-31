---
type: note
created_at: 2026-03-29
theme: Программирование
topics:
  - Программирование
  - Backend
  - Архитектура
  - Event-Driven
status: active
---

# Retry policy для jobs

## Коротко

У job нужен явный retry policy: что считается временной ошибкой, сколько раз повторяем и когда прекращаем.

## Когда это нужно

- job зависит от внешнего API, почты, storage или flaky downstream;
- blind retry может умножить вред;
- backlog и повторные попытки влияют на product behavior.

## Главная идея

Policy обычно задаёт:
- retryable / non-retryable failure;
- backoff;
- max attempts;
- перевод в quarantine или manual review.

## Мини-разбор

`send_webhook`:
- `503` провайдера может быть retryable;
- `400 invalid payload` — почти точно нет;
- одинаковый retry policy для всех ошибок быстро ломает очередь.

## Ошибки и цена решения

- бесконечный retry;
- одинаковый backoff для любых jobs;
- отсутствие business cap на возраст задачи.

## Связи

- [[Retries]]
- [[Poison job и quarantine]]
- [[Queue lag как сигнал]]
- [[Webhook design]]
