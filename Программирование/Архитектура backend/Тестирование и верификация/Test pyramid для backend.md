---
type: note
created_at: 2026-03-29
theme: Программирование
topics:
  - Программирование
  - Backend
  - Testing
status: active
---

# Test pyramid для backend

## Коротко

Нужен не максимум тестов, а правильное распределение: дешёвые проверки внизу, дорогие и редкие наверху.

## Когда это нужно

- команда тонет в медленных flaky integration tests;
- unit layer пустой, а всё проверяют руками;
- непонятно, что именно должен ловить каждый тип теста.

## Главная идея

Для backend обычно:
- снизу domain/unit tests;
- выше integration tests;
- ещё выше contract и e2e;
- рядом, а не сверху пирамиды, лежат load и failure tests.

## Мини-разбор

Для `CreateOrder`:
- unit тестирует инварианты aggregate;
- integration тестирует transaction + outbox;
- contract тестирует внешний API shape;
- replay/load/failure проверяют поведение под реальными режимами.

## Ошибки и цена решения

- пытаться всё закрыть e2e;
- не тестировать domain-инварианты отдельно;
- считать load test заменой correctness testing.

## Связи

- [[Contract testing]]
- [[Integration testing для event-driven]]
- [[Load testing]]
- [[Failure injection]]
