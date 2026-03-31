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
  - Доменный сервис
---

# Domain service

## Коротко

`Domain service` нужен, когда доменная операция важна для модели, но естественно не помещается внутрь одного aggregate или value object.

## Когда это нужно

- правило доменное, но не принадлежит одной сущности;
- операция использует несколько объектов модели;
- хочется не тащить доменное решение в application layer.

## Главная идея

Если логика влияет на смысл домена, но не имеет хорошего дома внутри aggregate, её место в `domain service`, а не в controller, handler или repository.

## Пример

Расчёт возможности резервирования заказа:
- часть правил лежит в `Order`;
- часть зависит от политики резервирования;
- policy оформляется как `Domain service`.

## Ошибки и цена решения

- выносить туда всё подряд и снова получить anemic domain model;
- делать domain service слоем вокруг SQL и HTTP;
- путать domain service с application service.

## Связи

- [[DDD для backend-систем]]
- [[Агрегат и aggregate root]]
- [[Application service]]
- [[Ubiquitous language]]
- [[Как проектировать отказоустойчивый DDD backend-сервис]]
