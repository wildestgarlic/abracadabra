---
type: note
created_at: 2026-03-28
theme: Программирование
topics:
  - Программирование
  - Backend
  - Архитектура
  - Event-Driven
status: active
aliases:
  - Replay
  - Повторное проигрывание событий
---

# Replay событий

## Коротко

`Replay` — это осознанный повторный прогон событий после исправления причины сбоя, rebuild read-model или восстановления consumer.

## Когда это нужно

- есть DLQ;
- projection сломалась или устарела;
- consumer был исправлен и поток нужно переиграть безопасно.

## Главная идея

Replay не равен “просто кинуть сообщения обратно”.

Нужно заранее понять:
- что именно переигрываем;
- какой диапазон событий;
- есть ли dedup и идемпотентность;
- не сломает ли replay текущую read-model или внешний side effect.

## Пример

После фикса projection по `order.created` команда делает replay только для нужного диапазона событий и следит за lag, ошибками и ростом дублей.

## Ошибки и цена решения

- делать replay вслепую;
- не иметь event version / event id;
- переигрывать side effects так, будто это read-model rebuild.

## Связи

- [[Dead letter queue]]
- [[At-least-once delivery]]
- [[Идемпотентность в event-driven системах]]
- [[Дедупликация событий]]
- [[Event sourcing]]
- [[Read model и projection]]
