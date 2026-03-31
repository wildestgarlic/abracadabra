---
type: note
created_at: 2026-03-29
theme: Программирование
topics:
  - Программирование
  - Backend
  - Архитектура
  - DDD
  - Billing
status: active
---

# Подписка, биллинг и dunning: сквозной кейс

## Коротко

Это сквозной кейс про recurring payments: подписка, инвойс, попытки списания, webhook провайдера и мягкая деградация при неуспешной оплате.

## Контексты

- `subscriptions`
- `billing`
- `payments`
- `notifications`

## Write-path

1. `subscriptions` создаёт или меняет план подписки.
2. `billing` формирует инвойс на период.
3. В одной транзакции сохраняются инвойс и outbox.
4. Наружу выходит `invoice.created`.

## Distributed flow

1. `payments` пытается провести списание.
2. Внешний провайдер отвечает синхронно или позже через webhook.
3. При успехе публикуется `invoice.paid`.
4. При неуспехе запускается dunning: retry schedule, уведомления, eventual downgrade.

## Что здесь важно

- `POST /payments` и webhook должны быть идемпотентны;
- провайдерские callback'и живут как внешний event-driven контракт;
- `invoice.paid` и `invoice.failed` должны переживать replay и дубли;
- downgrade не равен instant cancel, это отдельная бизнес-политика;
- audit trail нужен не как nice-to-have, а как часть финансового контура.

## Наблюдаемость

- виден путь `invoice.created -> payment attempt -> webhook -> subscription state`;
- видно retry rate и final failure rate;
- видно stuck invoices и lag между invoice и paid;
- отдельные сигналы на рост failed renewals.

## Связи

- [[Идемпотентность платежа]]
- [[Idempotent API]]
- [[Webhook design]]
- [[Outbound adapter для внешнего провайдера]]
- [[Provider error model]]
- [[Transactional outbox]]
- [[Audit log]]
- [[Runbook]]
