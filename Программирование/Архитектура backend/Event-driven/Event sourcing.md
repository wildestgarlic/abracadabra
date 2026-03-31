---
type: note
created_at: 2026-03-22
theme: Программирование
topics:
  - Программирование
  - Backend
  - Архитектура
  - Event-Driven
status: active
aliases:
  - Event sourcing pattern
---

# Event sourcing

## Коротко

`Event sourcing` — это подход, где источником истины становятся не текущие строки состояния, а последовательность событий, из которых состояние потом восстанавливается.

## Когда это нужно

- бизнесу важен полный журнал изменений, а не только текущее состояние;
- aggregate естественно выражается через доменные события;
- нужны replay, audit или rebuild read-model;
- команда готова жить со snapshots, versioning и projection lag.

## Главная идея

Вместо:
- `account.balance = 120`

храним:
- `account_opened`
- `money_deposited`
- `money_withdrawn`
- `fee_charged`

Текущее состояние получается из replay событий.

Это не просто “сохраняем историю”. Это другой способ сделать write-model источником истины.

## Пример

Для счёта хранятся события:
- `account_opened`
- `money_deposited`
- `money_withdrawn`

Баланс считается replay этих событий. Отдельная read-model строится для быстрых запросов по текущему состоянию.

## Мини-разбор

В `ledger`-подобном домене write-side хранит только поток событий.

- aggregate восстанавливается replay;
- наружу могут уходить [[Интеграционное событие]] или projection-updates;
- UI и отчёты читают отдельную [[Read model и projection]];
- при поломке витрины её можно пересобрать replay событий.

## Где подход особенно уместен

### Ситуация: нужен полный audit trail

Если важно видеть не только текущее состояние, но и весь путь изменений, event sourcing может быть очень силён.

### Ситуация: сложный домен с естественными событиями

Например:
- ledger;
- workflow-система;
- некоторые типы заказов, бронирований, документооборота.

## Где подход подобран неудачно

### Ситуация: обычный CRUD-домен

Если задача решается обычной write-моделью и историей изменений, event sourcing часто даёт больше сложности, чем пользы.

### Ситуация: команда не готова к replay, versioning и projection maintenance

Это не “чуть сложнее обычной БД”, а реально другой operational model.

## Что важно продумать

### 1. Versioning событий

События живут долго. Значит:
- схема будет меняться;
- нужно думать о backwards / forwards compatibility;
- replay старых событий должен оставаться возможным.

### 2. Projection lag и read models

Почти всегда event sourcing идёт рядом с projection:
- write side хранит события;
- read side строится отдельно.

### 3. Replay cost

Если aggregate длинный, replay может быть дорогим. Часто нужны snapshots.

## Ошибки и цена решения

- выбирать event sourcing как “архитектурно красиво”;
- путать его с просто публикацией событий;
- не продумать event schema evolution;
- не иметь tooling для replay и восстановления projection.

Цена решения:
- event store и projection tooling;
- сложный schema evolution;
- отладка через события и replay вместо привычного CRUD;
- долгий operational хвост вокруг projection и snapshots.

## Что важно мониторить

- projection lag;
- replay duration;
- snapshot frequency;
- event processing failures;
- inconsistencies между event store и read models.

## Практическое правило

Использую `event sourcing`, если:
- события сами по себе являются важным источником истины;
- audit и replay реально нужны бизнесу;
- команда готова поддерживать всю дополнительную сложность.

## Связи

- [[DDD для backend-систем]]
- [[Агрегат и aggregate root]]
- [[Доменные события]]
- [[Интеграционное событие]]
- [[Read model и projection]]
- [[CQRS]]
- [[Saga]]
- [[Transactional outbox]]
- [[Observability для backend-сервиса]]
- [[00 Event-driven и distributed flow]]
- [[00 Архитектурные паттерны backend-систем]]
