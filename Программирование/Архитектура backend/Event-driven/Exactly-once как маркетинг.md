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
  - Exactly-once
---

# Exactly-once как маркетинг

## Коротко

`Exactly-once` в распределённых системах почти всегда означает не “магическое отсутствие дублей”, а дорогой набор ограничений, локальных гарантий и маркетинговых формулировок.

## Когда это нужно

- команда слышит обещание exactly-once от брокера или стриминга;
- нужно честно объяснить границы гарантии;
- архитектура упирается в дубли, replay и side effects.

## Главная идея

На практике почти всегда приходится жить с:
- `at-least-once` доставкой;
- идемпотентным consumer;
- dedup;
- явными transactional boundaries.

Exactly-once может быть локальной гарантией в узкой рамке, но не общей магией сквозь БД, брокер и внешний side effect.

## Ошибки и цена решения

- верить в exactly-once без разбора границ;
- перестать думать об идемпотентности;
- не различать broker guarantee и business guarantee.

## Связи

- [[At-least-once delivery]]
- [[Transactional outbox]]
- [[Идемпотентность в event-driven системах]]
- [[Idempotency key]]
- [[Transactional boundary]]
