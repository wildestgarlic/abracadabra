---
type: note
created_at: 2026-03-29
theme: Программирование
topics:
  - Программирование
  - Backend
  - API
status: active
---

# Webhook design

## Коротко

Webhook — это внешний event-driven контракт: повторяемый, подписанный, версионируемый и наблюдаемый.

## Когда это нужно

- сервис отправляет внешние callback'и;
- есть интеграции с чужими системами;
- нужно уведомлять о факте события, а не давать polling-only API.

## Главная идея

Webhook надо проектировать как доставку события наружу:
- событие имеет стабильный тип;
- payload совместим во времени;
- повтор допустим;
- подпись проверяема;
- delivery observable через retry/DLQ/runbook.

## Пример

`invoice.paid`
- имеет `event_id`, `invoice_id`, `occurred_at`;
- подписывается секретом;
- может прийти повторно;
- consumer обязан пережить дубль по `event_id`.

## Ошибки и цена решения

- делать webhook как “просто POST куда-то”;
- не класть `event_id` и timestamp;
- не разделять domain event и внешний integration contract.

## Связи

- [[Интеграционное событие]]
- [[Transactional outbox]]
- [[Дедупликация событий]]
- [[Версионирование событий]]
- [[Secrets management]]
