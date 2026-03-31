---
type: note
created_at: 2026-03-29
theme: Программирование
topics:
  - Программирование
  - Backend
  - Архитектура
status: active
---

# Monotonic reads

## Коротко

`Monotonic reads` означают, что клиент не должен после более свежего чтения внезапно увидеть более старое состояние.

## Когда это нужно

- когда есть replica, cache или distributed read-side;
- когда пользователь переключается между инстансами;
- когда read lag видим пользователю.

## Главная идея

Даже если strict consistency не нужна, деградировать назад по уже увиденному состоянию обычно больно для UX и доверия к системе.

## Пример

Пользователь уже увидел заказ как `paid`, а на следующем экране из-за lag снова видит `created`. Это нарушение monotonic read.

## Ошибки и цена решения

- считать eventual consistency достаточным объяснением любого странного UX;
- не отделять допустимый lag от “отката назад”;
- не продумывать sticky read или version-aware routing.

## Связи

- [[Read-after-write]]
- [[Eventual consistency]]
- [[Causal consistency]]
- [[Read replica]]

