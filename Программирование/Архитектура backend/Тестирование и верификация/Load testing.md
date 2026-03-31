---
type: note
created_at: 2026-03-29
theme: Программирование
topics:
  - Программирование
  - Backend
  - Testing
  - Performance
status: active
---

# Load testing

## Коротко

`Load testing` нужен, чтобы заранее увидеть saturation, latency breakdown и слабые места critical path.

## Когда это нужно

- сервис выходит в production или растёт по нагрузке;
- есть спор про кэш, БД, очередь или pool size;
- нужно проверить деградацию под реальной формой трафика.

## Главная идея

Хороший load test проверяет не “сколько RPS выдержали”, а:
- где растёт latency;
- что saturates первым;
- как ведут себя retries, queue lag, DB и cache.

## Пример

Для `create-order`:
- отдельно мерить happy path;
- отдельно spike на чтение каталога;
- смотреть на p95/p99, queue lag, pool saturation и error rate.

## Ошибки и цена решения

- запускать synthetic RPS без реалистичного traffic mix;
- не смотреть на downstream и метрики насыщения;
- считать один удачный прогон “доказательством масштаба”.

## Связи

- [[Critical path]]
- [[Golden signals]]
- [[Backpressure]]
- [[Cache stampede]]
