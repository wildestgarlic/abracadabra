---
type: note
created_at: 2026-03-30
theme: Программирование
topics:
  - Программирование
  - Backend
  - Security
status: active
---

# Tenant isolation

## Коротко

`Tenant isolation` нужна, чтобы данные и действия одного клиента не протекали в контур другого.

## Что это

Изоляция бывает на нескольких уровнях:
- в правах доступа;
- в запросах к данным;
- в кэше;
- в очередях и фоновых задачах;
- иногда в отдельных базах или схемах.

## Главная идея

Мультиарендность ломается не только через auth.  
Она ломается через забытый фильтр, общий кэш-ключ, ошибочный background job и широкий service access.

## Мини-разбор

Если `tenant_id` проверяется только в HTTP-слое, но не доходит до query или job payload, утечка всё ещё возможна.

## Где ошибаются

- считают tenant isolation просто частью UI;
- хранят кэш без tenant-aware ключей;
- не проверяют tenant boundary в background processing.

## Связи

- [[Least privilege]]
- [[Где проверять права в backend]]
- [[PII и data classification]]
- [[Audit log]]

