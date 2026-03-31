---
type: note
created_at: 2026-03-29
theme: Программирование
topics:
  - Программирование
  - Backend
  - Security
status: active
---

# Service-to-service auth

## Коротко

Внутренние сервисы тоже должны аутентифицироваться явно. “Это же внутри VPC” не считается моделью доверия.

## Когда это нужно

- есть несколько backend-сервисов;
- есть internal API, queue consumers, webhooks;
- важны least privilege и трассируемость вызовов.

## Главная идея

Service auth должен отвечать на вопросы:
- кто вызывает;
- на что у него есть право;
- как ротируются credentials;
- как это логируется и отзывается.

## Пример

`billing` вызывает `inventory`:
- использует отдельный service identity;
- получает только нужные права;
- вызов попадает в audit/trace как machine principal, а не “кто-то внутренний”.

## Ошибки и цена решения

- shared secret на полкомпании;
- не различать user action и service principal;
- не логировать caller identity в sensitive path.

## Связи

- [[AuthN vs AuthZ]]
- [[Secrets management]]
- [[Audit log]]
- [[Correlation id и trace context]]
