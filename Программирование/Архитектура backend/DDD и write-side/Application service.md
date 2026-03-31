---
type: note
created_at: 2026-03-28
theme: Программирование
topics:
  - Программирование
  - Backend
  - Архитектура
  - DDD
status: active
aliases:
  - Сервис приложения
---

# Application service

## Коротко

`Application service` координирует use case на уровне приложения: вызывает доменную модель, repository, unit of work и интеграции, но не хранит доменные инварианты у себя.

## Когда это нужно

- use case длиннее одного метода aggregate;
- нужно склеить transport, domain и persistence;
- нужен явный application layer.

## Главная идея

`Application service` отвечает за orchestration:
- разложить вход в команду;
- выбрать aggregate / repository;
- открыть transactional boundary;
- вызвать доменную модель;
- подготовить побочные действия через outbox.

Доменные правила при этом должны оставаться внутри модели и domain services.

## Пример

`CheckoutApplicationService`:
- принимает request;
- создаёт command;
- вызывает `Command handler`;
- инициирует запись доменных и интеграционных событий в рамках одного write-path.

## Ошибки и цена решения

- превращать application service в god object;
- тянуть туда валидацию инвариантов;
- дублировать там логику aggregate.

## Связи

- [[Command handler]]
- [[Domain service]]
- [[Repository]]
- [[Unit of work]]
- [[Transactional boundary]]
- [[Transactional outbox]]
- [[Как проектировать отказоустойчивый DDD backend-сервис]]
