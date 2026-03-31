---
type: note
created_at: 2026-03-28
theme: Программирование
topics:
  - Программирование
  - Backend
  - Архитектура
  - Caching
status: active
aliases:
  - Write-through
  - Write-behind
  - Write-back cache
---

# Write-through и write-behind

## Коротко

Это два write-oriented паттерна кэша. Они полезны реже, чем [[Cache-aside]], и требуют гораздо большей аккуратности.

## Что это

`Write-through`:
- приложение пишет в кэш и сразу в источник истины;
- кэш обновляется синхронно.

`Write-behind`:
- приложение пишет в кэш сейчас;
- запись в БД или другой store происходит позже.

## Главная идея

`Write-through` проще объяснить, но он удлиняет write-path.  
`Write-behind` может быть очень быстрым, но рискован: между кэшем и durable store появляется реальная дыра.

## Когда это нужно

- write-through: если критичен следующий read-hit и путь записи ещё терпит синхронную цену;
- write-behind: только если команда очень хорошо понимает durability, flush, recovery и потери.

## Ошибки и цена решения

- выбирать write-through там, где delete on write уже достаточно;
- брать write-behind как “оптимизацию”, не закрыв риск потери;
- путать cache write policy с event-driven durable flow.

## Связи

- [[Cache-aside]]
- [[Инвалидация кэша]]
- [[Transactional boundary]]
- [[Transactional outbox]]
- [[Стратегии кэширования для backend-систем]]
