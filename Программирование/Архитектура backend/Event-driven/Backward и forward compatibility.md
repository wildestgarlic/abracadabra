---
type: note
created_at: 2026-03-29
theme: Программирование
topics:
  - Программирование
  - Backend
  - Event-Driven
status: active
---

# Backward и forward compatibility

## Коротко

Совместимость нужна, чтобы новые и старые producer/consumer могли жить рядом во время реального rolling deploy, а не только на схеме в голове.

## Когда это нужно

- когда producer и consumer обновляются независимо;
- когда есть long-lived consumers;
- когда payload события может меняться.

## Главная идея

`Backward compatibility`:
- новый consumer умеет читать старые события.

`Forward compatibility`:
- старый consumer не падает на событиях новой схемы.

На практике обычно сначала нужен strong backward compatibility и базовая forward compatibility через optional fields.

## Пример

Если consumer падает только потому, что в payload пришло новое поле, forward compatibility сломана.

## Ошибки и цена решения

- делать удаление поля мгновенно;
- требовать одновременный deploy всех consumers;
- не иметь контрактных тестов на события.

## Связи

- [[Эволюция схем событий]]
- [[Версионирование событий]]
- [[Schema registry как идея]]

