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
  - Обработчик команды
---

# Command handler

## Коротко

`Command handler` принимает команду, грузит нужный aggregate, вызывает доменную логику и завершает write-path без лишней бизнес-магии вокруг.

## Когда это нужно

- есть явный write-side;
- нужно отделить command flow от query flow;
- хочется, чтобы инварианты жили в модели, а не в HTTP handler.

## Главная идея

`Command handler` должен:
- принять команду;
- провалидировать технические предусловия;
- загрузить aggregate;
- вызвать доменный метод;
- сохранить изменения и доменные события.

Он не должен становиться местом, где расползается весь бизнес-сценарий.

## Пример

`CreateOrderCommandHandler`:
- проверяет формат входа;
- создаёт `Order` aggregate;
- получает `OrderCreated`;
- передаёт сохранение в repository / unit of work.

## Ошибки и цена решения

- писать всю бизнес-логику в handler;
- смешивать command handler с transport-layer;
- делать handler тонким только на словах, а по факту держать там orchestration на полсервиса.

## Связи

- [[Application service]]
- [[Агрегат и aggregate root]]
- [[Repository]]
- [[Unit of work]]
- [[Доменные события]]
- [[Как проектировать отказоустойчивый DDD backend-сервис]]
