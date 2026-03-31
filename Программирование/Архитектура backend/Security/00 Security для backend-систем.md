---
type: guide
created_at: 2026-03-29
theme: Программирование
topics:
  - Программирование
  - Backend
  - Security
status: active
---

# 00 Security для backend-систем

## Коротко

Это вход в backend security: identity, permissions, secrets, audit и чувствительные данные.

## С чего начать

- сначала разделить [[AuthN vs AuthZ]];
- затем выбрать модель прав через [[RBAC vs ABAC]];
- сразу ограничить радиус доступа через [[Least privilege]];
- потом закрыть эксплуатационный минимум: [[Secrets management]], [[Audit log]], [[PII и data classification]];
- для credential lifecycle отдельно держать [[Key rotation]];
- для user auth отдельно решить [[Session vs JWT]];
- для внутренних вызовов держать [[Service-to-service auth]];
- для multi-tenant систем отдельно держать [[Tenant isolation]];
- для authz не путать middleware и use case через [[Где проверять права в backend]];
- отдельно держать [[Rate limiting как security]] как защитный слой, а не только performance-паттерн.

## Основные темы

- [[AuthN vs AuthZ]]
- [[RBAC vs ABAC]]
- [[Least privilege]]
- [[Session vs JWT]]
- [[Key rotation]]
- [[Service-to-service auth]]
- [[Tenant isolation]]
- [[Где проверять права в backend]]
- [[Audit log]]
- [[Audit trail для денежных операций]]
- [[Secrets management]]
- [[PII и data classification]]
- [[Rate limiting как security]]

## Связи

- [[00 Архитектурные паттерны backend-систем]]
- [[Rate limiting]]
- [[Operational readiness для backend-сервиса]]
