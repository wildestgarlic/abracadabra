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

# Saturation как ранний сигнал

## Коротко

`Saturation` полезен тем, что показывает приближение к проблеме ещё до массовых ошибок.

## Когда это нужно

- сервис упирается не сразу в 5xx, а сначала в очередь, пул, CPU, I/O;
- нужен ранний operational сигнал;
- важны capacity planning и graceful degradation.

## Главная идея

Смотреть saturation можно на:
- connection pool;
- worker pool;
- queue backlog;
- CPU / memory;
- downstream concurrency limits.

Рост saturation не всегда уже инцидент, но это сильный leading indicator.

## Мини-разбор

Если error rate пока нормальный, но wait time в DB pool и queue backlog уже растут, у тебя есть окно для реакции до настоящего отказа.

## Ошибки и цена решения

- смотреть только финальные ошибки;
- не связывать saturation с budget и rate limiting/degradation;
- не различать короткий spike и устойчивое насыщение.

## Связи

- [[RED и USE как рабочие модели метрик]]
- [[Connection pooling]]
- [[Backpressure]]
- [[Shed load]]
