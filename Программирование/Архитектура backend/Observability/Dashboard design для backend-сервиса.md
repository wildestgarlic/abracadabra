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

# Dashboard design для backend-сервиса

## Коротко

Dashboard нужен не для красоты, а чтобы за 30 секунд понять: сервис жив, деградирует или уже теряет продуктовый эффект.

## Когда это нужно

- графиков много, но они не помогают принимать решение;
- oncall тратит время на переходы между панелями;
- команда не может быстро понять, где проблема: вход, DB, queue, downstream.

## Главная идея

Хороший dashboard обычно строится слоями:
- верх: golden signals и product health;
- середина: critical path и downstreams;
- низ: DB, queue, cache, saturation.

## Мини-разбор

Для order flow на первом экране полезнее:
- request rate / error rate / p95;
- queue lag;
- payment success rate;
- DB saturation;

чем двадцать raw JVM/Go runtime графиков подряд.

## Ошибки и цена решения

- строить dashboard по ownership tool'а, а не по сценарию продукта;
- смешивать troubleshooting board и executive summary в один экран;
- не показывать связь technical и business signals.

## Связи

- [[Golden signals]]
- [[Технические и бизнес-метрики]]
- [[Critical path]]
- [[Queue lag как сигнал]]
