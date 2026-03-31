---
type: note
created_at: 2026-03-29
theme: Программирование
topics:
  - Программирование
  - Backend
  - Архитектура
  - DDD
status: active
---

# Anti-corruption layer

## Коротко

`Anti-corruption layer` защищает доменную модель от чужого языка, кривых payload'ов и внешних semantic leaks.

## Когда это нужно

- есть внешний provider API;
- есть legacy system с плохой моделью;
- внешний webhook/event не должен напрямую становиться доменным объектом.

## Главная идея

ACL переводит внешний контракт в внутренний язык:
- маппит payload;
- отбрасывает лишние внешние детали;
- не даёт чужому naming и status model заразить домен.

## Мини-разбор

Payment provider присылает webhook с `authorized`, `captured`, `settled`, `voided`.

Домену не всегда нужны все эти слова как есть.  
ACL переводит их в внутренние состояния и команды, а не таскает provider language в aggregate.

## Ошибки и цена решения

- пускать provider payload прямо в domain layer;
- строить bounded context на языке внешней системы;
- путать integration adapter и доменную модель.

## Связи

- [[Bounded context]]
- [[Webhook design]]
- [[Интеграционное событие]]
- [[Service-to-service auth]]
