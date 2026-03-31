---
type: guide
created_at: 2026-03-29
theme: Программирование
topics:
  - Программирование
  - Backend
  - Testing
status: active
---

# 00 Тестирование backend-систем

## Коротко

Это вход в слой проверки: контракты, интеграции, replay, нагрузка и controlled failure.

## С чего начать

- сначала понять [[Test pyramid для backend]];
- сразу убрать источники [[Flaky test]] через [[Hermetic tests]] и [[Test fixture и test data builder]];
- затем выбрать, где нужен [[Contract testing]];
- для асинхронных сценариев отдельно держать [[Integration testing для event-driven]];
- если система живёт на событиях и projection, держать [[Replay testing]];
- для эксплуатации и capacity отдельно держать [[Load testing]];
- для устойчивости проверять систему через [[Failure injection]].
- для rollout safety отдельно держать [[Feature flags как release safety]], [[Canary release]], [[Shadow traffic]], [[Rollback strategy]], [[Dark launch]].

## Основные темы

- [[Test pyramid для backend]]
- [[Flaky test]]
- [[Hermetic tests]]
- [[Test fixture и test data builder]]
- [[Contract testing]]
- [[Integration testing для event-driven]]
- [[Replay testing]]
- [[Load testing]]
- [[Failure injection]]
- [[Feature flags как release safety]]
- [[Canary release]]
- [[Shadow traffic]]
- [[Rollback strategy]]
- [[Dark launch]]

## Связи

- [[00 Архитектурные паттерны backend-систем]]
- [[Как проектировать отказоустойчивый DDD backend-сервис]]
- [[Operational readiness для backend-сервиса]]
- [[Трейсинг и метрики для backend-систем]]
