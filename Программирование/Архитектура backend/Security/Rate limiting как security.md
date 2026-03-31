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

# Rate limiting как security

## Коротко

`Rate limiting` нужен не только для защиты от перегрузки, но и как защита от abuse, brute force и noisy clients.

## Когда это нужно

- для login, password reset, OTP и checkout;
- для публичных API;
- когда один клиент может выжечь shared resource.

## Главная идея

Security rate limit отвечает не только на вопрос “как не уронить сервис”, но и “как ограничить злоупотребление”.

## Пример

Для login API полезно лимитировать:
- по IP;
- по account/email;
- по устройству или client id;
- с разными окнами и escalating policy.

## Ошибки и цена решения

- ставить один лимит “на всё”;
- не различать abuse path и normal traffic;
- не связывать security limit с alerting.

## Связи

- [[Rate limiting]]
- [[AuthN vs AuthZ]]
- [[Alerting]]

