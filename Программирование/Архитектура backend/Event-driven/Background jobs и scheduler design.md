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

# Background jobs и scheduler design

## Коротко

Фоновые задачи надо проектировать как отдельный execution model: с lease, retry, quarantine и наблюдаемостью, а не как “просто cron + callback”.

## Когда это нужно

- есть очередь задач или scheduled jobs;
- есть воркеры, retry и конкурентный разбор;
- бизнес-эффект выполняется вне request path.

## Главная идея

Нужно заранее определить:
- как выдаётся задача;
- как воркер доказывает, что он ещё жив;
- когда задача считается зависшей;
- где retry, а где уже poison job;
- как это видно в telemetry.

## Мини-разбор

`send_invoice_email`:
- задача берётся worker'ом;
- worker держит lease/heartbeat;
- при временной ошибке задача уходит в controlled retry;
- при постоянной ошибке — в quarantine/manual review.

## Ошибки и цена решения

- делать jobs как бесконечный “пока не получится” цикл;
- не различать business failure и temporary infrastructure failure;
- не иметь owner для stuck jobs.

## Связи

- [[Distributed cron и scheduler safety]]
- [[Lease и heartbeat для job workers]]
- [[Retry policy для jobs]]
- [[Poison job и quarantine]]
- [[SELECT FOR UPDATE, SKIP LOCKED и NOWAIT в Postgres]]
