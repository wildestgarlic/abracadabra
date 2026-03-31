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
  - Репозиторий
---

# Repository

## Коротко

`Repository` даёт доменной модели доступ к агрегатам как к модели, а не как к набору SQL-операций.

## Когда это нужно

- aggregate должен загружаться и сохраняться как единица инвариантов;
- не хочется тащить SQL и ORM-детали в domain layer;
- write-side уже отделён от read-side.

## Главная идея

`Repository` должен работать на языке aggregate:
- найти заказ по id;
- сохранить aggregate;
- не подменять собой read-model и произвольные query-репозитории.

## Пример

Хорошо:
- `OrderRepository.GetByID`
- `OrderRepository.Save`

Плохо:
- `OrderRepository.GetAllForDashboardWithFiltersAndStats`

Это уже read-side, а не repository aggregate.

## Ошибки и цена решения

- превращать repository в тонкую маску над CRUD по любым таблицам;
- запихивать в него отчётные query;
- давать ему управлять несколькими bounded contexts сразу.

## Связи

- [[Агрегат и aggregate root]]
- [[Unit of work]]
- [[Transactional boundary]]
- [[Read model и projection]]
- [[Как проектировать отказоустойчивый DDD backend-сервис]]
