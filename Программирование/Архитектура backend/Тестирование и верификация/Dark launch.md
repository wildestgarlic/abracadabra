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

# Dark launch

## Коротко

`Dark launch` — это раскатка функциональности в прод так, чтобы она ещё не была видна пользователю как основной продуктовый путь.

## Когда это нужно

- надо прогреть инфраструктуру или read-side;
- feature уже в проде, но ещё не включена для реального использования;
- нужно уменьшить риск перед публичным запуском.

## Главная идея

Dark launch полезен, когда надо:
- прогреть cache/read-side;
- проверить background processing;
- набрать telemetry до настоящего включения фичи.

## Мини-разбор

Новая recommendation engine:
- сервис уже считает рекомендации;
- пользователю их ещё не показывают;
- команда видит latency, backlog и качество данных до реального запуска.

## Ошибки и цена решения

- запускать dark path без наблюдаемости;
- держать dark launch бесконечно;
- путать dark launch с canary или shadow traffic.

## Связи

- [[Feature flags как release safety]]
- [[Canary release]]
- [[Shadow traffic]]
- [[Cache warming]]
