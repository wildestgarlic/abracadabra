---
type: guide
created_at: 2026-03-28
theme: Программирование
topics:
  - Программирование
  - Backend
  - Архитектура
  - Observability
status: active
---

# Трейсинг и метрики для backend-систем

## Коротко

Это рабочая карта по tracing и metrics: что измерять, как строить trace, где не убить систему кардинальностью и как связать всё это с реальными сценариями сервиса.

## С чего начать

- сначала определить [[Critical path]];
- затем выбрать минимальный набор [[Метрики для backend-сервиса]];
- потом собрать сквозной [[Tracing для backend-сервиса]] и договориться о [[Correlation id и trace context]].

## Основные темы

- [[Метрики для backend-сервиса]]
- [[Tracing для backend-сервиса]]
- [[RED и USE как рабочие модели метрик]]
- [[SLI, SLO и error budget]]
- [[Cardinality и labels в метриках]]
- [[Sampling в tracing]]
- [[Span design и границы трейса]]
- [[Технические и бизнес-метрики]]
- [[Operational readiness для backend-сервиса]]
- [[Latency budget]]
- [[Queue lag как сигнал]]
- [[Dashboard design для backend-сервиса]]
- [[Saturation как ранний сигнал]]
- [[Alerting]]
- [[Golden signals]]
- [[Burn rate alerts]]
- [[Runbook]]
- [[Playbook инцидента]]

## Практический порядок

1. Какие сценарии сервиса критичны.
2. Какие метрики покажут деградацию раньше жалобы.
3. Где trace должен рваться, а где обязан проходить целиком.
4. Какие label/tag нельзя бездумно тащить в metrics.
5. Как sampling не должен ломать расследование.

## Связи

- [[Observability для backend-сервиса]]
- [[OpenTelemetry в Go]]
- [[Operational readiness для backend-сервиса]]
- [[Latency budget]]
- [[Queue lag как сигнал]]
- [[Dashboard design для backend-сервиса]]
- [[00 Архитектурные паттерны backend-систем]]
- [[00 Event-driven и distributed flow]]
