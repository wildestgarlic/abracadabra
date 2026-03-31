---
type: note
created_at: 2026-03-22
theme: Программирование
topics:
  - Программирование
  - Backend
  - Архитектура
  - Event-Driven
status: active
aliases:
  - Idempotency in event-driven systems
  - Event idempotency
---

# Идемпотентность в event-driven системах

## Коротко

В event-driven архитектуре идемпотентность означает: если одно и то же событие пришло два или пять раз, итоговое состояние системы должно остаться корректным. Это критично, потому что реальная доставка событий почти всегда `at-least-once`, а значит дубли не "возможны", а нормальны.

## Когда это нужно

- consumer живёт в `at-least-once` доставке;
- есть retry, redelivery или ручной replay;
- событие меняет БД или вызывает внешний side effect;
- read-model должна безопасно переживать повторы.

## Главная идея

`Transactional outbox` помогает не потерять событие на стороне publisher'а.  
Идемпотентность помогает не сломать состояние на стороне consumer'а, когда событие пришло повторно.

## Почему это вообще нужно

Типичный сценарий:

1. broker доставил событие consumer'у;
2. consumer обработал его и изменил базу;
3. consumer упал до подтверждения offset / ack;
4. broker доставил то же событие ещё раз.

Если обработка неидемпотентна:
- деньги спишутся повторно;
- письмо уйдёт дважды;
- счётчик увеличится ещё раз;
- read model уедет в неправильное состояние.

## Схема

```mermaid
flowchart LR
    A["Outbox / Broker"] --> B["Consumer"]
    B --> C["Проверка event_id"]
    C --> D["Бизнес-изменение"]
    D --> E["processed_events"]
    E --> F["ACK / commit offset"]
```

## Откуда берутся дубли

- publisher повторил публикацию после ошибки;
- outbox relay не понял, был ли publish успешным;
- consumer упал после записи в БД, но до ack;
- broker redelivery после timeout;
- reprocessing истории;
- ручной replay.

## Что делает обработку идемпотентной

Нужен стабильный идентификатор события, например `event_id`, и правило:

- если событие с таким `event_id` уже обработано, повторно бизнес-эффект не выполнять.

## Мини-разбор

Приходит `payment.succeeded` с `event_id=evt-42`.

1. consumer в одной транзакции пытается записать `evt-42` в `processed_events`;
2. если запись новая, делает бизнес-изменение;
3. если запись уже есть, считает событие дублем;
4. только после этого подтверждает обработку.

Так дубль не создаёт второй платёж и не ломает projection.

## Базовая схема

### Вариант 1. Отдельная таблица processed events

```sql
create table processed_events (
  consumer_name text not null,
  event_id text not null,
  processed_at timestamptz not null default now(),
  primary key (consumer_name, event_id)
);
```

Это самый прямой и обычно самый понятный способ.

### Вариант 2. Идемпотентность через уникальный бизнес-ключ

Иногда отдельная таблица не нужна, если уже есть сильный естественный ключ.

Например:

```sql
create table payments (
  id bigint primary key,
  order_id bigint not null unique,
  amount numeric(12,2) not null,
  status text not null
);
```

Если событие `order.paid` должно приводить ровно к одной записи на `order_id`, уникальность может сама защитить от дубля.

## Базовый паттерн обработки

```sql
begin;

insert into processed_events (consumer_name, event_id)
values ('billing-projection', 'evt-123')
on conflict do nothing;

-- если insert не вставил строку, событие уже было обработано
-- и дальше бизнес-логику выполнять не нужно

update invoices
set paid = true
where order_id = 1001;

commit;
```

На практике обычно делают так:

1. в одной транзакции пытаются зарегистрировать `event_id`;
2. если запись уже есть, считают событие дублем;
3. если запись новая, выполняют бизнес-изменение;
4. коммитят всё вместе.

## Полная схема на примере projection

### Событие

```json
{
  "event_id": "evt-123",
  "event_type": "order.created",
  "order_id": 1001,
  "user_id": 77,
  "total_amount": 1490.00
}
```

### Таблица проекции

```sql
create table order_projection (
  order_id bigint primary key,
  user_id bigint not null,
  total_amount numeric(12,2) not null,
  status text not null
);
```

### Идемпотентная обработка

```sql
begin;

with registered as (
  insert into processed_events (consumer_name, event_id)
  values ('order-projection', 'evt-123')
  on conflict do nothing
  returning 1
)
insert into order_projection (order_id, user_id, total_amount, status)
select 1001, 77, 1490.00, 'created'
where exists (select 1 from registered)
on conflict (order_id) do nothing;

commit;
```

Если событие придёт второй раз:
- `processed_events` уже содержит `evt-123`;
- `registered` будет пустым;
- повторного бизнес-изменения не произойдёт.

## Где это особенно важно

### Ситуация: списание денег

Если одно и то же событие повторно инициирует charge, ошибка дорогая и заметная. Здесь идемпотентность обязательна.

### Ситуация: отправка email или push

Дубль менее критичен, но всё равно неприятен. Часто выгодно делать отдельный idempotency key и защищать отправку.

### Ситуация: обновление projection

Это один из самых естественных сценариев. Read model почти всегда должна уметь безопасно переваривать повторы.

## Ошибки и цена решения

### 1. Проверка и запись не в одной транзакции

Плохая идея:

1. отдельно проверить, был ли `event_id`;
2. потом отдельно выполнить update;
3. потом отдельно отметить событие как обработанное.

Так появляется race condition.

### 2. Надежда на "дубликатов почти не бывает"

В message-driven системах так лучше не думать. Повторная доставка должна считаться штатной частью дизайна.

### 3. Путаница между deduplication и exact-once

Идемпотентность не делает систему magically exact-once. Она делает повторную обработку безопасной.

### 4. Идемпотентный producer, но неидемпотентный consumer

Даже если publisher очень аккуратен, consumer всё равно должен быть готов к повторам.

Цена решения:
- ещё одна таблица или строгий бизнес-ключ;
- хранение `event_id` и retention policy;
- более строгая дисциплина транзакций и replay.

## Отдельная таблица или бизнес-ключ

### Отдельная таблица `processed_events` хороша, если

- нужно явно отслеживать факт обработки;
- один и тот же aggregate может получать много разных событий;
- нужен общий и понятный механизм для разных consumers.

### Уникальный бизнес-ключ хорош, если

- дубль естественно сводится к одной записи;
- инвариант уже выражен в схеме;
- отдельная таблица была бы только лишней обвязкой.

## Что важно продумать

### 1. Гранулярность ключа

Нужно понимать, что именно считается "тем же самым":
- тот же `event_id`;
- то же действие для `aggregate_id`;
- тот же request / command id.

### 2. Retention

Если событий очень много, `processed_events` тоже растёт. Нужна политика:
- сколько хранить;
- можно ли архивировать;
- не сломает ли это reprocessing старых событий.

### 3. Replay

Если вы хотите когда-нибудь переигрывать историю, нужно заранее понять:
- надо ли игнорировать старые `event_id`;
- или replay идёт в другую таблицу / другой consumer namespace.

## Практическое правило

Consumer в event-driven системе по умолчанию проектирую как идемпотентный, если:
- получает события из брокера;
- пишет в БД;
- вызывает внешний side effect;
- строит projection;
- обрабатывает retry и redelivery.

## Связи

- [[Transactional outbox]]
- [[Дедупликация событий]]
- [[Dead letter queue]]
- [[Saga]]
- [[Доменные события]]
- [[00 Event-driven и distributed flow]]
- [[Паттерны нагруженных backend-систем]]
- [[План изучения Postgres]]
