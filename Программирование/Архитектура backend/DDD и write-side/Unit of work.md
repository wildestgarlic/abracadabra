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
  - UoW
  - Единица работы
---

# Unit of work

## Коротко

`Unit of work` собирает изменения write-side в одну транзакционную рамку: aggregate, repository и outbox коммитятся как один осмысленный шаг.

## Когда это нужно

- у сервиса есть явный transactional boundary;
- один use case трогает несколько доменных объектов в пределах одного контекста;
- нужно стабильно собрать изменения и доменные события перед commit.

## Главная идея

`Unit of work` не про “объект на все случаи”, а про явный commit boundary:
- открыть транзакцию;
- загрузить / сохранить aggregate;
- зафиксировать domain events и outbox;
- коммитнуть или откатить всё вместе.

## Мини-разбор

Хорошо:
- один aggregate + outbox коммитятся вместе.

Плохо:
- пытаться через один `unit of work` коммитить несколько сервисов и внешние вызовы.

## Ошибки и цена решения

- делать из UoW магический контейнер зависимостей;
- тянуть его через границы bounded context;
- путать его с saga.

## Связи

- [[Transactional boundary]]
- [[Repository]]
- [[Command handler]]
- [[Application service]]
- [[Transactional outbox]]
- [[Saga]]
