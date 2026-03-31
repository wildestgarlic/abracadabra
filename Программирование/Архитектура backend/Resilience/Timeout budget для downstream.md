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

# Timeout budget для downstream

## Коротко

Для внешнего вызова нужен не просто timeout, а budget: сколько времени downstream вообще имеет право съесть из critical path.

## Когда это нужно

- есть provider call внутри синхронного API;
- latency budget сервиса уже напряжён;
- несколько downstream конкурируют за один request SLA.

## Главная идея

Timeout выбирают не “на глаз”, а от budget:
- сколько можно дать downstream;
- сколько оставить на retry или fallback;
- когда уже пора уйти в degraded path.

## Мини-разбор

Если `p95 CreateOrder < 300ms`, payment provider не может молча тратить `290ms`, иначе остальные части пути уже не влезут в budget.

## Ошибки и цена решения

- ставить одинаковый timeout на все providers;
- не считать timeout частью latency budget;
- делать timeout больше, чем клиент готов ждать.

## Связи

- [[Latency budget]]
- [[Timeouts и deadlines]]
- [[Fallback]]
- [[Provider error model]]
