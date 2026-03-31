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
  - Service metrics
---

# Метрики для backend-сервиса

## Коротко

Метрики нужны не для красивых дашбордов, а чтобы быстро видеть деградацию, saturation и цену архитектурных решений.

## Когда это нужно

- сервис уже под нагрузкой;
- есть retries, queues, cache, DB, downstream;
- нужен ранний сигнал проблем, а не только постфактум по логам.

## Главная идея

Минимум полезных метрик обычно такой:
- throughput;
- latency;
- error rate;
- saturation / in-flight / queue depth;
- отдельные сигналы по DB, cache, broker и downstream.

## Пример

Для order service полезно видеть:
- request rate;
- p95 / p99 latency;
- 5xx rate;
- outbox lag;
- DB latency;
- payment downstream latency;
- compensation rate.

## Ошибки и цена решения

- собирать всё подряд без вопроса “какое решение мы примем”;
- держать только технические метрики без бизнес-сигналов;
- не разделять service-level и dependency-level метрики.

## Связи

- [[Observability для backend-сервиса]]
- [[RED и USE как рабочие модели метрик]]
- [[Cardinality и labels в метриках]]
- [[Технические и бизнес-метрики]]
- [[Трейсинг и метрики для backend-систем]]
