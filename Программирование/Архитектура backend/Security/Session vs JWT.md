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

# Session vs JWT

## Коротко

Это не выбор “что современнее”, а выбор где хранится состояние сессии и как ты будешь отзывать доступ.

## Когда это нужно

- проектируется user auth;
- нужно решить web/mobile auth model;
- важны logout, revocation и простота эксплуатации.

## Главная идея

`Session`:
- проще отзывать;
- state живёт на сервере;
- удобен для классического web.

`JWT`:
- удобен как self-contained token;
- хорош для stateless edge/API;
- сложнее с revocation и ошибками lifetime/rotation.

## Мини-разбор

Если нужен admin-panel с жёстким logout и быстрым revoke, session часто проще.  
Если нужен API gateway и короткоживущий access token с refresh flow, JWT уместен, но требует дисциплины.

## Ошибки и цена решения

- выбирать JWT “потому что модно”;
- делать долгоживущий access token;
- не продумывать revoke и key rotation.

## Связи

- [[AuthN vs AuthZ]]
- [[Secrets management]]
- [[API contract]]
