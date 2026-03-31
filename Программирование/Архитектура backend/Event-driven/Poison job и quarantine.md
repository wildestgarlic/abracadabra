---
type: note
created_at: 2026-03-29
theme: Программирование
topics:
  - Программирование
  - Backend
  - Архитектура
  - Event-Driven
status: active
---

# Poison job и quarantine

## Коротко

Не все задачи надо ретраить. `Poison job` — это задача, которая системно ломается и должна выйти из обычного потока в quarantine.

## Когда это нужно

- queue застревает на повторяющихся failed jobs;
- часть ошибок уже не исправится сама;
- нужен manual review или отдельный remediation path.

## Главная идея

Quarantine нужен, чтобы:
- не держать бесконечный backlog;
- не шуметь алертами об одном и том же;
- отделить recoverable failure от broken payload/business case.

## Мини-разбор

Webhook job с навсегда невалидным endpoint:
- без quarantine он бесконечно съедает retry budget;
- с quarantine уходит в отдельный bucket и требует уже не автоматического retry, а решения.

## Ошибки и цена решения

- не иметь отдельного состояния кроме `ready/running/failed`;
- бесконечно ретраить irrecoverable jobs;
- не собирать по poison jobs отдельную operational картину.

## Связи

- [[Retry policy для jobs]]
- [[Dead letter queue]]
- [[Runbook]]
- [[Alerting]]
