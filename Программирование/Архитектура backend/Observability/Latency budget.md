---
type: note
created_at: 2026-03-29
theme: Программирование
topics:
  - Программирование
  - Backend
  - Observability
status: active
---

# Latency budget

## Коротко

`Latency budget` показывает, сколько времени может потратить каждый участок critical path, чтобы общий SLA/SLO ещё оставался честным.

## Когда это нужно

- есть спор, где именно сервис “медленный”;
- много hop'ов, cache, DB и downstream;
- нужна дисциплина вокруг p95/p99, а не общие слова про latency.

## Главная идея

Если end-to-end цель, например, `p95 < 300ms`, нужно разложить её по частям:
- auth / routing;
- application logic;
- DB;
- cache;
- внешний вызов.

Тогда видно, кто реально съедает budget.

## Мини-разбор

`CreateOrder`:
- auth и transport: `30ms`
- app + validation: `40ms`
- DB transaction: `80ms`
- payment gateway: `120ms`
- запас на jitter и network: `30ms`

Без этого разговора “сервис стал медленнее” слишком общий.

## Ошибки и цена решения

- смотреть только среднюю latency;
- не делить end-to-end цель на внутренние части;
- не различать user path и background path.

## Связи

- [[Critical path]]
- [[SLI, SLO и error budget]]
- [[Tracing для backend-сервиса]]
- [[Golden signals]]
