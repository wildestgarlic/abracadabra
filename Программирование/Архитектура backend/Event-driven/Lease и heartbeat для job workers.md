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

# Lease и heartbeat для job workers

## Коротко

`Lease` и `heartbeat` нужны, чтобы задача не считалась “вечно занятой”, если worker умер посередине обработки.

## Когда это нужно

- job живёт дольше одной короткой транзакции;
- worker может умереть или зависнуть;
- нужен safe re-claim задачи.

## Главная идея

Worker:
- забирает задачу под lease;
- периодически продлевает heartbeat;
- если heartbeat истёк, другой worker может безопасно reclaim job.

## Мини-разбор

Без lease:
- job помечена `running`;
- pod умер;
- задача теряется до ручного вмешательства.

С lease:
- есть `locked_at` / `lease_until`;
- stuck job обнаруживается автоматически;
- возможен controlled reprocessing.

## Ошибки и цена решения

- держать задачу в `running` без expiry;
- не отличать долго работающую job от умершей;
- не иметь алерта на stuck leases.

## Связи

- [[Background jobs и scheduler design]]
- [[Queue lag как сигнал]]
- [[Runbook]]
- [[SELECT FOR UPDATE, SKIP LOCKED и NOWAIT в Postgres]]
