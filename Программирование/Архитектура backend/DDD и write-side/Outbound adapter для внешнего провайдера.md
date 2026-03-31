---
type: note
created_at: 2026-03-29
theme: Программирование
topics:
  - Программирование
  - Backend
  - Архитектура
  - DDD
status: active
---

# Outbound adapter для внешнего провайдера

## Коротко

Внешний провайдер лучше прятать за явным outbound adapter, а не вызывать его API из application service напрямую.

## Когда это нужно

- есть payment, email, sms, search или другой provider;
- у провайдера свой payload и модель ошибок;
- домен не должен зависеть от его HTTP shape.

## Главная идея

Adapter:
- строит запрос к провайдеру;
- переводит ответ и ошибки в внутренний язык;
- прячет transport и provider-specific детали от домена.

## Мини-разбор

`billing` хочет “authorize payment”, а не “POST /v1/payments/capture”.
Adapter получает доменную команду, а наружу уже говорит на языке провайдера.

## Ошибки и цена решения

- ходить в provider API прямо из handler/service;
- тащить provider fields глубоко в модель;
- смешивать adapter, ACL и domain policy в один класс.

## Связи

- [[Anti-corruption layer]]
- [[Provider error model]]
- [[Service-to-service auth]]
- [[Webhook design]]
