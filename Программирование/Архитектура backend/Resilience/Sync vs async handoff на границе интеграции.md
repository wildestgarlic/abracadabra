---
type: note
created_at: 2026-03-29
theme: Программирование
topics:
  - Программирование
  - Backend
  - Архитектура
  - Resilience
status: active
---

# Sync vs async handoff на границе интеграции

## Коротко

Не каждый внешний вызов должен жить в request path. Иногда честнее быстро принять команду и передать интеграцию в async flow.

## Когда это нужно

- downstream медленный или flaky;
- UX допускает deferred completion;
- synchronous path слишком хрупок для реального SLA.

## Главная идея

Выбор простой:
- sync path даёт быстрый ответ о результате, но тянет risk в critical path;
- async handoff уменьшает latency и blast radius, но приносит lag и reconciliation.

## Мини-разбор

`CreateOrder`:
- если payment authorization обязателен сразу, держим sync path;
- если можно принять заказ и позже подтвердить внешнюю доставку/уведомление, лучше уводить integration наружу через outbox/job.

## Ошибки и цена решения

- держать всё синхронно “для простоты”;
- уводить в async то, что должно быть deterministically известно клиенту сразу;
- не менять API contract после перехода на async flow.

## Связи

- [[Critical path]]
- [[Transactional outbox]]
- [[Fallback]]
- [[Idempotent API]]
