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

# Distributed cron и scheduler safety

## Коротко

В distributed системе cron нельзя мыслить как “одна машинка раз в минуту что-то запускает”. Нужно сразу думать о дублях, lease и safe re-entry.

## Когда это нужно

- job может стартовать на нескольких инстансах;
- scheduler живёт в k8s / autoscaling / multi-instance среде;
- повторный запуск не должен ломать эффект.

## Главная идея

Нужны ответы на вопросы:
- кто именно имеет право запускать job сейчас;
- что будет при restart/overlap;
- можно ли безопасно запустить job повторно;
- как job догоняется после временного простоя.

## Мини-разбор

Daily billing:
- scheduler создаёт задачи на период;
- worker берёт их под lease;
- повторный запуск cron не должен удвоить инвойсы;
- business effect защищён idempotency key / invariant.

## Ошибки и цена решения

- надеяться, что “cron и так один”;
- не защищать запуск от overlap;
- смешивать генерацию задач и исполнение в один хрупкий шаг.

## Связи

- [[Background jobs и scheduler design]]
- [[Lease и heartbeat для job workers]]
- [[Idempotency key]]
- [[Идемпотентность платежа]]
