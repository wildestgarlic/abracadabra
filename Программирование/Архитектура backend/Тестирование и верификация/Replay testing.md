---
type: note
created_at: 2026-03-29
theme: Программирование
topics:
  - Программирование
  - Backend
  - Testing
  - Event-Driven
status: active
---

# Replay testing

## Коротко

`Replay testing` проверяет, что повторный прогон событий не разрушает projection, consumer и бизнес-инварианты.

## Когда это нужно

- есть event sourcing или projection;
- consumers должны переживать reprocess;
- нужна уверенность перед backfill/migration/rebuild.

## Главная идея

Replay — это не просто “ещё раз прогнали очередь”.  
Нужно проверить:
- duplicate safety;
- ordering assumptions;
- schema compatibility;
- финальное состояние read model.

## Пример

После изменения projection:
- берём кусок исторических `order.*` событий;
- прогоняем заново;
- сверяем итоговую read model и бизнес-инварианты.

## Ошибки и цена решения

- считать replay безопасным по умолчанию;
- не тестировать старые версии событий;
- не сравнивать результат с ожидаемым snapshot/state.

## Связи

- [[Replay событий]]
- [[Read model и projection]]
- [[Эволюция схем событий]]
- [[Backfill]]
