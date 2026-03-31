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

# Rollback strategy

## Коротко

Хороший rollout всегда проектируется вместе с rollback path, а не после первого инцидента.

## Когда это нужно

- меняется critical path;
- релиз трогает схему, storage или внешний контракт;
- canary/feature flag без rollback уже слишком рискованны.

## Главная идея

Нужно заранее знать:
- что именно можно откатить быстро;
- что уже необратимо после миграции;
- какие thresholds требуют rollback;
- как rollback влияет на данные и внешние контракты.

## Мини-разбор

Новый payment flow:
- код можно выключить флагом;
- schema change уже не откатишь полностью;
- значит rollback strategy состоит из kill switch + совместимой схемы + manual runbook.

## Ошибки и цена решения

- считать rollback просто “git revert”;
- не различать code rollback и data rollback;
- не фиксировать explicit go/no-go rule.

## Связи

- [[Feature flags как release safety]]
- [[Canary release]]
- [[Expand and contract]]
- [[Runbook]]
