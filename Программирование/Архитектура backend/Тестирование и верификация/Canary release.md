---
type: note
created_at: 2026-03-29
theme: Программирование
topics:
  - Программирование
  - Backend
  - Testing
status: active
---

# Canary release

## Коротко

`Canary release` — это controlled rollout на малую долю трафика, чтобы увидеть реальное поведение до полного включения.

## Когда это нужно

- релиз влияет на critical path;
- synthetic tests уже пройдены, но risk остаётся;
- нужен реальный production signal на малом охвате.

## Главная идея

Canary работает только если заранее известно:
- какие метрики смотрим;
- какой threshold считаем плохим;
- кто и как откатывает rollout.

## Мини-разбор

Новый search path:
- 5% трафика уходит на новую ветку;
- сравниваем latency, error rate, cache hit rate;
- при расхождении rollout останавливается.

## Ошибки и цена решения

- запускать canary без alerting и baseline;
- не отделять business signal от noise;
- канареечный релиз без быстрого rollback пути.

## Связи

- [[Feature flags как release safety]]
- [[Shadow traffic]]
- [[Rollback strategy]]
- [[Golden signals]]
