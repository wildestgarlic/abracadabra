---
type: guide
created_at: 2026-03-28
theme: Программирование
topics:
  - Программирование
  - Backend
  - Архитектура
  - Caching
status: active
---

# Стратегии кэширования для backend-систем

## Коротко

Это рабочая карта по кэшированию: когда кэш вообще нужен, какой паттерн выбрать, как не сломать консистентность и что мониторить.

## С чего начать

- сначала понять bottleneck;
- затем решить, нужен ли просто [[Cache-aside]] или уже отдельный [[Read model и projection]];
- потом выбрать стратегию invalidation и защиту от stampede.

## Основные стратегии

- [[Cache-aside]]
- [[Write-through и write-behind]]
- [[Negative caching]]
- [[Stale-while-revalidate]]

## Риски и защита

- [[Инвалидация кэша]]
- [[Cache stampede]]
- [[Hot key]]
- [[Singleflight и request coalescing]]
- [[Cache warming]]

## Как выбирать

- если нужен простой read cache поверх источника истины: [[Cache-aside]];
- если важнее простота write-path и честная консистентность: `cache-aside + delete on write`;
- если нужен отдельный read-side, а не просто ускоритель: [[Read model и projection]];
- если miss'ы дорогие и частые, думать про [[Negative caching]], [[Cache stampede]] и [[Singleflight и request coalescing]];
- если есть перекос по горячим ключам, думать про [[Hot key]].
- если stale data коротко допустима, думать про [[Stale-while-revalidate]].

## Что мониторить

- hit rate;
- miss rate;
- stale data incidents;
- invalidation rate;
- hot keys;
- stampede spikes;
- latency fallback в БД.

## Связи

- [[Cache-aside]]
- [[Read model и projection]]
- [[Read replica]]
- [[Materialized view]]
- [[00 Postgres и данные]]
- [[00 Архитектурные паттерны backend-систем]]
