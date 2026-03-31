---
type: note
created_at: 2026-03-22
theme: Программирование
topics:
  - Программирование
  - Backend
  - Архитектура
  - Postgres
status: active
aliases:
  - Outbox pattern
  - Transactional outbox pattern
---

# Transactional outbox

## Коротко

`Transactional outbox` нужен, когда сервис должен и сохранить изменения в своей базе, и опубликовать событие в брокер, но без риска потерять событие между `commit` в БД и отправкой в очередь.

## Когда это нужно

- когда локальная запись в БД и публикация события должны жить как один надёжный сценарий;
- когда допустима асинхронная доставка, но недопустима тихая потеря события;
- когда сервис остаётся source of truth в своей базе, а не в брокере.

## Главная идея

Плохой сценарий выглядит так:

1. сервис записал заказ в Postgres;
2. `commit` прошёл;
3. потом сервис попытался отправить событие в Kafka или RabbitMQ;
4. публикация упала;
5. в базе заказ есть, а события о нём нет.

Или наоборот:

1. сервис сначала отправил событие;
2. потом транзакция в БД откатилась;
3. другие сервисы уже думают, что заказ создан, хотя в источнике истины его нет.

`Transactional outbox` разрывает эту проблему так:
- бизнес-изменение и запись события в `outbox` происходят в одной транзакции БД;
- публикация в брокер делается отдельным relay-процессом уже после коммита.

## Пример

Вместо “сохранить в БД и сразу отправить в брокер” сервис делает:

1. пишет бизнес-данные;
2. пишет запись в таблицу `outbox`;
3. коммитит одну транзакцию;
4. отдельный publisher читает `outbox`;
5. публикует событие в брокер;
6. помечает запись как отправленную.

## Визуализация

```mermaid
flowchart LR
    A["API / Command"] --> B["Приложение"]
    B --> C["Транзакция в Postgres"]
    C --> D["orders"]
    C --> E["outbox_events"]
    E --> F["Outbox relay / publisher"]
    F --> G["Kafka / RabbitMQ / NATS"]
    G --> H["Другие сервисы"]
```

## Базовая схема таблиц

```sql
create table orders (
  id bigint primary key,
  user_id bigint not null,
  status text not null,
  total_amount numeric(12,2) not null,
  created_at timestamptz not null default now()
);

create table outbox_events (
  id bigint generated always as identity primary key,
  aggregate_type text not null,
  aggregate_id text not null,
  event_type text not null,
  payload jsonb not null,
  headers jsonb not null default '{}'::jsonb,
  created_at timestamptz not null default now(),
  published_at timestamptz,
  status text not null default 'pending'
);

create index outbox_events_pending_idx
  on outbox_events (status, created_at)
  where status = 'pending';
```

## Как выглядит запись в одной транзакции

```sql
begin;

insert into orders (id, user_id, status, total_amount)
values (1001, 77, 'created', 1490.00);

insert into outbox_events (
  aggregate_type,
  aggregate_id,
  event_type,
  payload
)
values (
  'order',
  '1001',
  'order.created',
  jsonb_build_object(
    'order_id', 1001,
    'user_id', 77,
    'status', 'created',
    'total_amount', 1490.00
  )
);

commit;
```

Если транзакция откатывается, откатываются и `orders`, и `outbox_events`. Это и есть главное свойство паттерна.

## Как работает publisher

Обычно отдельный процесс делает что-то вроде:

1. выбирает пачку `pending`-событий;
2. лочит их через `FOR UPDATE SKIP LOCKED`;
3. публикует в брокер;
4. помечает как `published`.

Пример идеи:

```sql
begin;

select id, event_type, payload
from outbox_events
where status = 'pending'
order by created_at
for update skip locked
limit 100;

-- публикация во внешний брокер вне SQL

update outbox_events
set status = 'published',
    published_at = now()
where id = any($published_ids);

commit;
```

## Почему это работает

- между бизнес-данными и outbox нет “дыры” по времени;
- Postgres гарантирует атомарность транзакции;
- публикация становится повторяемой фоновой задачей;
- если relay падает, событие не потеряно, оно всё ещё лежит в outbox.

## Где паттерн особенно удачен

### Ситуация: order service

Нужно:
- создать заказ;
- потом уведомить payment service и notification service.

Почему outbox хорош:
- заказ в своей БД остаётся source of truth;
- событие уходит только после успешного коммита;
- временное падение брокера не ломает запись заказа.

### Ситуация: user service

Нужно:
- обновить профиль пользователя;
- отправить событие `user.updated` для search index и analytics.

Почему outbox хорош:
- аналитика и индексация могут отстать;
- важнее не потерять событие совсем;
- eventually consistent сценарий здесь естественен.

## Где паттерн подобран неудачно

### Ситуация: нужен синхронный результат прямо сейчас

Например:
- после платежа вы обязаны сразу получить подтверждение от внешнего PSP;
- без ответа от внешней системы операция считается незавершённой.

Почему outbox не решает задачу:
- outbox даёт надёжную асинхронную доставку;
- но не делает внешний side effect частью одной ACID-транзакции;
- если нужен строгий sync workflow, нужен другой протокол.

### Ситуация: событие не связано с локальной транзакцией

Если вы не сохраняете локальные изменения в своей БД, а просто хотите отправить событие наружу, outbox может быть лишним усложнением.

## Ошибки и цена решения

- появляется таблица outbox и отдельный relay;
- доставка почти всегда `at-least-once`, значит потребителю нужна идемпотентность;
- нужна очистка старых записей;
- нужно следить за лагом публикации;
- может появиться hot table, если outbox очень активен.

## Что важно продумать в реальной системе

### 1. Идемпотентность

Событие может быть опубликовано повторно. Значит:
- у события должен быть стабильный `event_id`;
- consumer должен уметь переваривать дубли.

### 2. Порядок событий

Если важен порядок, его надо проектировать явно:
- по aggregate;
- по partition key;
- по strategy публикации.

Outbox сам по себе не гарантирует “идеальный глобальный порядок”.

### 3. Ретрай и мониторинг

Нужно видеть:
- сколько событий в `pending`;
- каков lag между `created_at` и `published_at`;
- сколько ошибок публикации;
- не завис ли relay.

### 4. Очистка

Нужна политика retention:
- хранить опубликованные события ограниченное время;
- архивировать или удалять батчами;
- не делать outbox бесконечно растущей таблицей.

## Практическое правило

Беру `transactional outbox`, если:
- у сервиса есть своя Postgres-база;
- изменение данных и публикация события должны быть логически связаны;
- допустима асинхронная доставка;
- важнее надёжность, чем мгновенная публикация.

Не беру его автоматически, если:
- нужен жёсткий synchronous workflow;
- у системы вообще нет локальной транзакционной БД;
- цена отдельного relay и idempotency выше, чем ценность паттерна.

## Связи

- [[Паттерны нагруженных backend-систем]]
- [[Transactional boundary]]
- [[Unit of work]]
- [[Доменные события]]
- [[Интеграционное событие]]
- [[At-least-once delivery]]
- [[00 Event-driven и distributed flow]]
- [[Идемпотентность в event-driven системах]]
- [[Дедупликация событий]]
- [[Saga]]
- [[Observability для backend-сервиса]]
- [[План изучения Postgres]]
