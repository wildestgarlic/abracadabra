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

# Shadow traffic

## Коротко

`Shadow traffic` позволяет прогнать реальный read/request flow через новый путь без влияния на пользовательский ответ.

## Когда это нужно

- новый path опасно сразу включать в production response;
- нужно сравнить старый и новый путь на реальном трафике;
- важны latency, correctness и расхождения результата.

## Главная идея

Shadow traffic полезен для:
- нового search/read path;
- migration на новый storage;
- проверки новой recommendation или ranking логики.

## Мини-разбор

Новый search engine:
- пользователь получает ответ со старого search path;
- тот же запрос параллельно идёт в новый;
- система сравнивает latency и quality сигнал без user impact.

## Ошибки и цена решения

- слать shadow без лимитов и наблюдаемости;
- забывать сравнивать результат, а не только latency;
- путать shadow traffic и полноценный canary.

## Связи

- [[Canary release]]
- [[Shadow read]]
- [[Dashboard design для backend-сервиса]]
- [[Миграции данных без простоя]]
