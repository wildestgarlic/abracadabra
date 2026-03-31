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
  - Dogpile
---

# Cache stampede

## Коротко

`Cache stampede` возникает, когда горячий ключ одновременно протухает для многих запросов, и все они пробивают кэш в БД или upstream.

## Когда это нужно

- есть горячие ключи;
- miss дорогой;
- TTL у многих значений совпадает;
- read traffic большой.

## Главная идея

Опасность не в одном miss, а в согласованном массовом miss.

Типовые защиты:
- [[Singleflight и request coalescing]];
- jitter на TTL;
- soft TTL;
- [[Cache warming]];
- fallback на stale value для некритичных экранов.

## Пример

У витрины товара TTL `5m`. В `12:00` ключ протухает, и сотни запросов одновременно идут в Postgres. Проблема уже не в кэше, а в шипе нагрузки на источник истины.

## Ошибки и цена решения

- считать, что любой кэш автоматически снимает нагрузку;
- ставить одинаковый TTL для всей горячей зоны;
- не видеть hot keys;
- не отличать единичный miss от stampede.

## Связи

- [[Cache-aside]]
- [[Hot key]]
- [[Singleflight и request coalescing]]
- [[Stale-while-revalidate]]
- [[Cache warming]]
- [[Инвалидация кэша]]
- [[Fallback]]
- [[Observability для backend-сервиса]]
- [[Стратегии кэширования для backend-систем]]
