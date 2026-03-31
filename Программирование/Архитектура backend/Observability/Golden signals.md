---
type: note
created_at: 2026-03-29
theme: Программирование
topics:
  - Программирование
  - Backend
  - Observability
status: active
aliases:
  - Four golden signals
---

# Golden signals

## Коротко

`Golden signals` — это короткий operational каркас: latency, traffic, errors, saturation.

## Когда это нужно

- когда нужен быстрый продовый минимум;
- когда строится базовый dashboard сервиса;
- когда команда теряется в десятках метрик.

## Главная идея

Если даже с golden signals сервис не читается, значит observability пока слишком сырая или слишком шумная.

## Пример

Для API заказа:
- latency: p95/p99;
- traffic: RPS;
- errors: 5xx и бизнес-ошибки;
- saturation: очередь, pool, CPU, memory, connection limits.

## Ошибки и цена решения

- считать golden signals исчерпывающей моделью для всего;
- не связывать saturation с реальными bottleneck;
- не отделять технические ошибки от пользовательских.

## Связи

- [[Метрики для backend-сервиса]]
- [[RED и USE как рабочие модели метрик]]
- [[Alerting]]

