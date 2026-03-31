---
type: note
created_at: 2026-03-29
theme: Программирование
topics:
  - Программирование
  - Backend
  - Testing
  - Resilience
status: active
---

# Failure injection

## Коротко

`Failure injection` — это управляемая проверка, как система ведёт себя при таймаутах, дублях, лаге, падении downstream и частичном успехе.

## Когда это нужно

- сервис заявляет resilience, но это не проверялось;
- есть retry/breaker/fallback/saga;
- нужно убедиться, что деградация и observability действительно работают.

## Главная идея

Проверять надо не только code path, но и режим отказа:
- timeout upstream;
- duplicate delivery;
- queue lag;
- падение read-side;
- недоступность cache/DB.

## Мини-разбор

Искусственно роняем payment gateway:
- сервис не должен создать второй платёж;
- retry и idempotency должны остаться безопасными;
- alert и trace должны объяснить, что произошло.

## Ошибки и цена решения

- делать chaos только в production без базовой модели;
- не фиксировать expected degraded mode;
- не связывать fault с runbook и alerting.

## Связи

- [[Retries]]
- [[Circuit breaker]]
- [[Graceful degradation]]
- [[Runbook]]
