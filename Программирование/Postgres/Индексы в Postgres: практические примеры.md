---
type: reference
created_at: 2026-03-23
theme: Программирование
topics:
  - Программирование
  - Postgres
  - Backend
status: active
aliases:
  - Индексы в Postgres
---

# Индексы в Postgres: практические примеры

## Коротко

Эта заметка нужна не для абстрактного “что такое индекс”, а для практики: взять запрос, подготовить данные, построить индекс, прогнать `EXPLAIN ANALYZE` и понять, почему стало лучше или почему индекс вообще не помог.

## Параллельное чтение

- Для первого визуального входа в таблицы, поиск и ускорение запросов полезна [[Занимательная манга. Базы данных]].

## Как пользоваться

- Делать эксперименты на локальной тестовой базе, а не на production.
- Сначала зафиксировать запрос и его план без индекса.
- Потом добавить один индекс и снова смотреть план.
- Не добавлять несколько индексов одновременно, иначе трудно понять, что реально помогло.
- Помнить, что `EXPLAIN ANALYZE` запускает запрос по-настоящему.

## Что смотреть в `EXPLAIN ANALYZE`

- `Seq Scan` против `Index Scan` / `Bitmap Index Scan` / `Index Only Scan`
- сколько строк ожидается и сколько реально читается
- где происходит `Sort`
- где происходит `Hash Join`, `Nested Loop`, `Merge Join`
- сколько времени уходит на чтение строк, а сколько на сортировку или агрегацию

## Предварительная миграция для тестирования

Ниже база, на которой можно разыграть почти все типичные сценарии: фильтры, составные и частичные индексы, пагинацию, сортировку, `JOIN` и агрегации.

```sql
drop table if exists payments cascade;
drop table if exists order_items cascade;
drop table if exists orders cascade;
drop table if exists products cascade;
drop table if exists users cascade;

create table users (
    id bigserial primary key,
    tenant_id bigint not null,
    email text not null,
    country_code text not null,
    status text not null,
    created_at timestamptz not null default now()
);

create table products (
    id bigserial primary key,
    tenant_id bigint not null,
    sku text not null,
    category_id int not null,
    price_cents int not null,
    active boolean not null default true,
    created_at timestamptz not null default now()
);

create table orders (
    id bigserial primary key,
    tenant_id bigint not null,
    user_id bigint not null references users(id),
    status text not null,
    total_cents int not null,
    created_at timestamptz not null default now(),
    paid_at timestamptz,
    deleted_at timestamptz
);

create table order_items (
    id bigserial primary key,
    order_id bigint not null references orders(id),
    product_id bigint not null references products(id),
    quantity int not null,
    price_cents int not null
);

create table payments (
    id bigserial primary key,
    order_id bigint not null references orders(id),
    provider text not null,
    status text not null,
    amount_cents int not null,
    created_at timestamptz not null default now()
);
```

## Наполнение тестовыми данными

```sql
insert into users (tenant_id, email, country_code, status, created_at)
select
    (g % 50) + 1,
    'user' || g || '@example.com',
    (array['RU', 'DE', 'KZ', 'PL', 'GE'])[(g % 5) + 1],
    (array['active', 'blocked', 'new'])[(g % 3) + 1],
    now() - ((g % 1000) || ' hours')::interval
from generate_series(1, 300000) as g;

insert into products (tenant_id, sku, category_id, price_cents, active, created_at)
select
    (g % 50) + 1,
    'sku-' || g,
    (g % 100) + 1,
    ((g % 1000) + 1) * 100,
    (g % 10) <> 0,
    now() - ((g % 500) || ' hours')::interval
from generate_series(1, 100000) as g;

insert into orders (tenant_id, user_id, status, total_cents, created_at, paid_at, deleted_at)
select
    ((g - 1) % 50) + 1,
    ((g - 1) % 300000) + 1,
    (array['new', 'paid', 'cancelled', 'shipped'])[(g % 4) + 1],
    ((g % 2000) + 1) * 100,
    now() - ((g % 3650) || ' hours')::interval,
    case when g % 4 in (1, 3) then now() - ((g % 3000) || ' hours')::interval end,
    case when g % 25 = 0 then now() - ((g % 2000) || ' hours')::interval end
from generate_series(1, 1000000) as g;

insert into order_items (order_id, product_id, quantity, price_cents)
select
    ((g - 1) % 1000000) + 1,
    ((g - 1) % 100000) + 1,
    (g % 5) + 1,
    (((g - 1) % 1000) + 1) * 100
from generate_series(1, 3000000) as g;

insert into payments (order_id, provider, status, amount_cents, created_at)
select
    ((g - 1) % 1000000) + 1,
    (array['stripe', 'paypal', 'bank'])[(g % 3) + 1],
    (array['pending', 'done', 'failed'])[(g % 3) + 1],
    ((g % 2000) + 1) * 100,
    now() - ((g % 3650) || ' hours')::interval
from generate_series(1, 1200000) as g;

analyze users;
analyze products;
analyze orders;
analyze order_items;
analyze payments;
```

## Базовый принцип выбора индекса

Запрос обычно выигрывает от индекса, если:

- фильтр достаточно селективен;
- `JOIN` идёт по полям, где реально есть поиск;
- сортировка совпадает с префиксом индекса;
- индекс соответствует реальному паттерну чтения, а не “вообще полезному полю”.

Индекс часто не помогает или помогает мало, если:

- запрос и так читает слишком большую долю таблицы;
- выражение в `WHERE` не даёт использовать индекс;
- порядок полей в составном индексе не совпадает с фильтрацией;
- проблема не в поиске, а в тяжёлой агрегации, сортировке или плохом `JOIN`-графе.

## Что важно понять до отдельных кейсов

### 1. Индекс нужен не колонке, а паттерну чтения

Плохой вопрос:

- "какие поля у нас важные?"

Хороший вопрос:

- "какие конкретно запросы у нас горячие?"

Индекс почти всегда проектируется под комбинацию:

- `where`
- `join`
- `order by`
- `limit`

То есть под форму чтения, а не под абстрактно полезное поле.

### 2. Селективность важнее интуиции

Если условие отбирает слишком большую долю таблицы, planner часто предпочитает `Seq Scan`, даже если индекс есть.

Именно поэтому:

```sql
where status = 'paid'
```

может оказаться плохим кандидатом для одиночного индекса по `status`, если строк со статусом `paid` очень много.

### 3. Composite index живёт по правилу левого префикса

Если индекс:

```sql
create index orders_tenant_status_created_idx
    on orders (tenant_id, status, created_at desc);
```

то он особенно хорош для:

- `tenant_id`
- `tenant_id + status`
- `tenant_id + status + created_at`

И уже заметно хуже для:

- только `status`
- только `created_at`
- `status + created_at` без `tenant_id`

### 4. Слишком “универсальные” индексы часто проигрывают

Желание сделать один индекс на 5-6 полей под всё сразу почти всегда заканчивается так:

- индекс большой;
- запись дорожает;
- совпадение с реальными запросами всё равно плохое;
- planner использует его не там, где вы ожидали.

### 5. `ORDER BY` так же важен, как и фильтрация

Для запроса:

```sql
where tenant_id = 7
order by created_at desc
limit 50
```

индекс только по `tenant_id` часто уже недостаточен. Если хотите раннюю остановку на `limit`, индекс должен совпасть и с порядком сортировки.

### 6. `LIMIT` особенно хорошо раскрывает хороший индекс

Когда индекс совпадает с фильтром и сортировкой, база может:

- быстро найти нужный диапазон;
- взять только верхнюю часть;
- остановиться рано.

Это особенно ценно для:

- feed-like запросов;
- админских списков;
- API-эндпоинтов со страницами и сортировкой.

---

## Кейс 1. Простая фильтрация по равенству

### Запрос

```sql
explain analyze
select *
from users
where email = 'user250000@example.com';
```

### Миграция под тест

```sql
create index users_email_idx on users (email);
analyze users;
```

### Что ожидать

- без индекса часто будет `Seq Scan`;
- с индексом ожидаем `Index Scan` или `Index Only Scan`;
- это хороший кейс для точного поиска по уникальному или почти уникальному значению.

### Когда подходит

- поиск пользователя по email;
- lookup по внешнему идентификатору;
- быстрые admin-queries по точному ключу.

### Когда не стоит делать “на всякий случай”

- если поле почти не используется в фильтрах;
- если таблица маленькая и выгоды почти нет;
- если индекс дублирует уже существующий уникальный индекс.

---

## Кейс 2. Фильтр по нескольким полям и составной индекс

### Запрос

```sql
explain analyze
select id, user_id, total_cents, created_at
from orders
where tenant_id = 7
  and status = 'paid'
order by created_at desc
limit 50;
```

### Миграция под тест

```sql
create index orders_tenant_status_created_idx
    on orders (tenant_id, status, created_at desc);

analyze orders;
```

### Что ожидать

- без индекса возможны `Seq Scan` + `Sort`;
- с индексом Postgres может сразу читать подходящий диапазон в нужном порядке;
- `limit` особенно хорошо раскрывает такой индекс.

### Почему порядок полей важен

Для запроса выше полезен именно префикс:

- `tenant_id`
- `status`
- `created_at desc`

Если индекс будет `(created_at, tenant_id, status)`, он уже гораздо хуже совпадает с паттерном чтения.

### Хороший мысленный тест

Индекс должен соответствовать не “полям таблицы”, а форме запроса:

- чем фильтруем в первую очередь;
- по чему сортируем;
- нужен ли `limit`.

---

## Кейс 3. Частичный индекс

### Запрос

```sql
explain analyze
select id, user_id, total_cents, created_at
from orders
where tenant_id = 7
  and deleted_at is null
  and status = 'paid'
order by created_at desc
limit 100;
```

### Миграция под тест

```sql
create index orders_active_paid_idx
    on orders (tenant_id, created_at desc)
    where deleted_at is null and status = 'paid';

analyze orders;
```

### Что ожидать

- индекс будет заметно меньше полного;
- он особенно хорош, если `paid` и `deleted_at is null` покрывают только рабочее подмножество данных;
- частичный индекс полезен там, где запросы почти всегда смотрят на “живые” записи.

### Где особенно удачен

- активные заказы;
- незавершённые задачи;
- непрочитанные уведомления;
- неархивные документы.

### Где ошибаются

- строят partial index, а запрос не повторяет predicate;
- надеются, что индекс для `status = 'paid'` поможет и запросам по `status = 'new'`;
- плодят много узких partial index без реального профиля запросов.

---

## Кейс 4. Составной индекс и разные формы фильтрации

Пусть есть индекс:

```sql
create index orders_tenant_status_created_idx
    on orders (tenant_id, status, created_at desc);
```

### Запрос, который использует его хорошо

```sql
explain analyze
select id
from orders
where tenant_id = 7
  and status = 'shipped'
order by created_at desc
limit 20;
```

### Запрос, который использует его хуже

```sql
explain analyze
select id
from orders
where status = 'shipped'
order by created_at desc
limit 20;
```

### Почему

У составного индекса важен левый префикс. Если ведущий столбец `tenant_id`, то запрос без `tenant_id` уже не может так же эффективно использовать индекс.

### Практический вывод

- не делать составной индекс только потому, что “эти поля часто вместе встречаются”;
- сначала смотреть на самые частые запросы и их реальный `WHERE`.

---

## Кейс 5. `JOIN` с фильтрацией по одной стороне

### Запрос

```sql
explain analyze
select
    o.id,
    o.status,
    o.created_at,
    u.email
from orders o
join users u on u.id = o.user_id
where o.tenant_id = 7
  and o.status = 'paid'
  and u.country_code = 'RU'
order by o.created_at desc
limit 100;
```

### Миграции под тест

```sql
create index orders_tenant_status_created_user_idx
    on orders (tenant_id, status, created_at desc, user_id);

create index users_country_id_idx
    on users (country_code, id);

analyze orders;
analyze users;
```

### Что ожидать

- индексы нужны не только по `JOIN`-ключу, но и по полям фильтрации;
- если фильтр узкий на стороне `users`, planner может начать с `users`, а потом идти в `orders`;
- если узкий фильтр на стороне `orders`, план может идти наоборот.

### Практический смысл

Смотреть нужно на всю форму запроса:

- где селективный фильтр;
- где сортировка;
- сколько строк проходит в `JOIN`.

---

## Кейс 6. Большой `JOIN`-граф

### Запрос

```sql
explain analyze
select
    o.id,
    u.email,
    p.provider,
    sum(oi.quantity * oi.price_cents) as computed_total
from orders o
join users u on u.id = o.user_id
join order_items oi on oi.order_id = o.id
left join payments p on p.order_id = o.id and p.status = 'done'
where o.tenant_id = 7
  and o.created_at >= now() - interval '30 days'
  and o.status in ('paid', 'shipped')
group by o.id, u.email, p.provider
order by o.created_at desc
limit 100;
```

### Миграции под тест

```sql
create index orders_tenant_created_status_idx
    on orders (tenant_id, created_at desc, status, id, user_id);

create index order_items_order_id_idx
    on order_items (order_id);

create index payments_order_done_idx
    on payments (order_id)
    where status = 'done';

analyze orders;
analyze order_items;
analyze payments;
```

### Что ожидать

- почти всегда нужен индекс на foreign key-стороне больших `JOIN`;
- partial index по `payments(status = 'done')` часто лучше полного;
- даже хороший индекс не отменяет цену большой агрегации;
- если строк слишком много, bottleneck может быть уже не в поиске, а в `HashAggregate` или `Sort`.

### Важный вывод

Индексы ускоряют доступ к данным, но не обязаны магически решить тяжёлую агрегацию на огромном наборе строк.

---

## Кейс 7. Пагинация через `OFFSET`

### Запрос

```sql
explain analyze
select id, created_at, total_cents
from orders
where tenant_id = 7
order by created_at desc
offset 20000
limit 50;
```

### Миграция под тест

```sql
create index orders_tenant_created_idx
    on orders (tenant_id, created_at desc);

analyze orders;
```

### Что ожидать

- индекс помогает, но `OFFSET` всё равно заставляет пропускать много строк;
- на больших смещениях запрос становится всё дороже;
- это проблема не только индекса, но и самой модели пагинации.

### Практический вывод

Если страница может уходить далеко, лучше переходить к keyset pagination.

---

## Кейс 8. Keyset pagination

### Запрос

```sql
explain analyze
select id, created_at, total_cents
from orders
where tenant_id = 7
  and created_at < timestamptz '2026-03-20 18:00:00+00'
order by created_at desc
limit 50;
```

### Миграция под тест

```sql
create index orders_tenant_created_id_idx
    on orders (tenant_id, created_at desc, id desc);

analyze orders;
```

### Для стабильного курсора

```sql
explain analyze
select id, created_at, total_cents
from orders
where tenant_id = 7
  and (created_at, id) < (timestamptz '2026-03-20 18:00:00+00', 900000)
order by created_at desc, id desc
limit 50;
```

### Почему это сильнее `OFFSET`

- база не пропускает тысячи строк зря;
- можно опираться на порядок индекса;
- производительность стабильнее на глубоких страницах.

---

## Кейс 9. Сортировка без фильтра и с фильтром

### Запрос

```sql
explain analyze
select id, created_at
from orders
where tenant_id = 7
order by created_at desc
limit 100;
```

### Хороший индекс

```sql
create index orders_tenant_created_desc_idx
    on orders (tenant_id, created_at desc);
```

### Похожий, но хуже подходящий запрос

```sql
explain analyze
select id, created_at
from orders
where tenant_id = 7
order by total_cents desc
limit 100;
```

### Что это показывает

Один и тот же фильтр не означает, что один и тот же индекс поможет всем сортировкам. Сортировка должна совпадать с индексом, иначе Postgres всё равно будет сортировать результат отдельно.

---

## Кейс 10. Агрегации

### Запрос

```sql
explain analyze
select
    status,
    count(*) as orders_count,
    sum(total_cents) as total_revenue
from orders
where tenant_id = 7
  and created_at >= now() - interval '30 days'
group by status;
```

### Миграция под тест

```sql
create index orders_tenant_created_status_sum_idx
    on orders (tenant_id, created_at, status);

analyze orders;
```

### Что важно понять

- индекс может уменьшить объём чтения, если `tenant_id` и период достаточно узкие;
- но если всё равно читается большая часть данных, planner может предпочесть `Seq Scan`;
- агрегация не всегда становится быстрой только из-за индекса.

### Когда думать дальше

Если такие запросы постоянны и тяжёлые, рассматривать:

- summary tables;
- materialized view;
- pre-aggregation;
- отдельную read-model.

См. [[Materialized view]] и [[CQRS]].

---

## Кейс 11. `INCLUDE` и покрывающий индекс

### Запрос

```sql
explain analyze
select id, status, total_cents, created_at
from orders
where tenant_id = 7
  and user_id = 150007
order by created_at desc
limit 30;
```

### Миграция под тест

```sql
create index orders_tenant_user_created_cover_idx
    on orders (tenant_id, user_id, created_at desc)
    include (status, total_cents);

analyze orders;
```

### Что это даёт

- ключ индекса обслуживает фильтр и сортировку;
- дополнительные поля можно взять без лишнего чтения heap, если planner выберет `Index Only Scan`;
- это особенно полезно для read-heavy endpoint'ов с коротким стабильным набором колонок.

### Важная оговорка

`Index Only Scan` зависит не только от индекса, но и от visibility map и общего состояния таблицы.

---

## Кейс 12. Антипример: функция на индексируемом поле

### Запрос

```sql
explain analyze
select *
from users
where lower(email) = 'user250000@example.com';
```

### Почему обычный индекс не поможет

Если есть только:

```sql
create index users_email_idx on users (email);
```

то выражение `lower(email)` уже не совпадает с индексом по `email`.

### Миграция под тест

```sql
create index users_lower_email_idx on users ((lower(email)));
analyze users;
```

### Практический вывод

- следить, не ломает ли запрос использование индекса сам по себе;
- выражение в `WHERE` иногда требует expression index, а не обычный.

---

## Кейс 13. Антипример: индекс есть, но селективность слабая

### Запрос

```sql
explain analyze
select *
from orders
where status = 'paid';
```

### Возможный индекс

```sql
create index orders_status_idx on orders (status);
analyze orders;
```

### Почему план может не впечатлить

Если `paid` покрывает большую долю таблицы, чтение по индексу плюс heap lookup может оказаться не лучше последовательного сканирования.

### Практический вывод

Индекс по низкокардинальному полю сам по себе не гарантирует ускорение. Гораздо сильнее он часто работает:

- в составе composite index;
- в partial index;
- когда вместе с ним есть более селективное условие.

---

## Кейс 14. `OR`-условия и распад паттерна чтения

### Запрос

```sql
explain analyze
select id, tenant_id, status, created_at
from orders
where tenant_id = 7
  and (status = 'paid' or status = 'shipped')
order by created_at desc
limit 100;
```

### Что важно понять

`OR` не автоматически убивает индекс, но сильно усложняет задачу planner'у. Он может:

- использовать bitmap strategy;
- использовать индекс частично;
- посчитать, что итоговая стоимость всё равно слишком велика.

### Антипример

```sql
where tenant_id = 7
  and (
      status = 'paid'
      or status = 'shipped'
      or total_cents > 100000
      or created_at >= now() - interval '3 days'
  )
```

Здесь уже смешаны разные паттерны фильтрации, и один “красивый” индекс почти наверняка не решит всё сразу.

### Практический вывод

Если ветки `OR` реально разные по смыслу, иногда лучше:

- разбить запрос на несколько;
- использовать `union all`;
- строить отдельные индексы под разные read-case.

---

## Кейс 15. Optional filters из ORM через `param is null or ...`

Это один из самых частых антипримеров в ORM и query-builder.

### Запрос

```sql
explain analyze
select id, user_id, status, created_at
from orders
where tenant_id = $1
  and ($2 is null or status = $2)
  and ($3 is null or user_id = $3)
  and ($4 is null or created_at >= $4)
order by created_at desc
limit 50;
```

### Почему это плохо

Для приложения удобно иметь “один универсальный SQL на все случаи”.

Для planner это часто плохо, потому что:

- форма запроса слишком общая;
- одна и та же SQL-форма обслуживает очень разные сценарии;
- planner сложнее правильно оценить селективность;
- итоговый план часто получается компромиссным, а не лучшим.

### Что происходит на практике

- когда optional filters реально пустые, запрос широкий;
- когда они заполнены, запрос узкий;
- но SQL остаётся тем же самым;
- индексная стратегия для этих двух случаев может быть принципиально разной.

### Что лучше

Часто лучше генерировать SQL динамически:

- если `status` есть, добавить `and status = ...`;
- если `status` нет, не тащить этот кусок в `where`;
- если есть `user_id`, строить более конкретный запрос;
- если нет, использовать другую форму SQL.

### Практический вывод

Для горячих запросов чуть более сложный query-builder почти всегда лучше, чем “универсальный SQL”, который плохо индексируется.

---

## Кейс 16. Optional sorting из ORM

### Запрос

```sql
explain analyze
select id, total_cents, created_at
from orders
where tenant_id = 7
order by
  case when $2 = 'created_at' then created_at end desc,
  case when $2 = 'total_cents' then total_cents end desc
limit 50;
```

### Почему это плохой паттерн

Такой SQL “умеет всё”, но planner уже не может так же хорошо использовать конкретный индекс под конкретную сортировку.

То есть вы теряете сильную сторону варианта:

- `order by created_at desc`
- или `order by total_cents desc`

### Что лучше

Для реально используемых сортировок обычно лучше иметь несколько конкретных SQL-форм и соответствующие индексы.

---

## Кейс 17. Optional search + filter + pagination

Типичный admin list endpoint.

### Запрос

```sql
explain analyze
select id, email, status, created_at
from users
where tenant_id = 7
  and ($1 is null or status = $1)
  and ($2 is null or country_code = $2)
  and ($3 is null or email ilike '%' || $3 || '%')
order by created_at desc
limit 50 offset 5000;
```

### Почему это тяжёлый случай

Тут смешаны сразу несколько разных проблем:

- optional filters;
- текстовый поиск;
- сортировка;
- глубокий `offset`.

Это уже не “один запрос”, а несколько разных сценариев, случайно собранных в одну форму.

### Практический вывод

Нужно сначала разделить случаи:

1. обычный список без поиска;
2. список с точными фильтрами;
3. текстовый поиск;
4. глубокая пагинация.

Индексировать стоит каждый из этих паттернов отдельно, а не надеяться на одну универсальную конструкцию.

---

## Кейс 18. Префиксный поиск и поиск по подстроке

### Префикс

```sql
explain analyze
select id, email
from users
where email like 'user25%';
```

### Подстрока

```sql
explain analyze
select id, email
from users
where email ilike '%2500%';
```

### Почему это разные задачи

- префиксный поиск ещё может дружить с обычным индексом в части сценариев;
- поиск по подстроке вида `'%foo%'` обычно требует уже другой подход, например `pg_trgm`.

### Антипример

Создать обычный индекс по `email` и ожидать, что он ускорит любой `ilike '%...%'`.

### Что лучше

```sql
create extension if not exists pg_trgm;

create index users_email_trgm_idx
    on users using gin (email gin_trgm_ops);
```

Это уже другой индекс под другой паттерн поиска.

---

## Кейс 19. Фильтр после `JOIN` ломает ожидаемый индекс

### Запрос

```sql
explain analyze
select
    o.id,
    u.email
from orders o
join users u on u.id = o.user_id
where o.tenant_id = 7
  and lower(u.email) = 'user250000@example.com';
```

### Почему это обманчиво

Можно подумать:

- “у нас же есть индекс на `users.email`”.

Но фактически фильтр уже другой:

```sql
lower(u.email)
```

И обычный индекс по `email` ему не соответствует.

### Что может понадобиться

```sql
create index users_lower_email_idx
    on users ((lower(email)));
```

И только после этого уже смотреть, как planner строит весь join-path.

---

## Кейс 20. `LEFT JOIN`: индекс вроде логичен, но не бьёт в паттерн

### Запрос

```sql
explain analyze
select
    o.id,
    p.status
from orders o
left join payments p on p.order_id = o.id and p.status = 'done'
where o.tenant_id = 7
order by o.created_at desc
limit 100;
```

### Антипример

```sql
create index payments_status_idx on payments (status);
```

Почему это слабый индекс:

- join идёт по `order_id`;
- `status` здесь только часть predicate;
- planner обычно сильнее выиграет от индекса, который соответствует и join-ключу, и фильтру.

### Лучше

```sql
create index payments_done_order_idx
    on payments (order_id)
    where status = 'done';
```

### Практический вывод

Для join-сценариев индекс почти всегда надо проектировать по полному паттерну доступа, а не по “самой заметной колонке”.

---

## Как мыслить про ORM и индексы

### Хороший подход

- ORM помогает собирать SQL, но не отменяет понимания SQL.
- Для горячих запросов полезно видеть итоговый generated SQL.
- Optional filters и generic list endpoints надо проектировать осознанно.

### Плохой подход

- “ORM сам всё оптимизирует”.
- “проиндексируем все поля, по которым можно фильтровать”.
- “один универсальный запрос проще поддерживать, значит он и для БД хороший”.

### Практический компромисс

ORM отлично работает, если:

- вы смотрите на итоговый SQL;
- различаете 3-4 реальных паттерна чтения;
- для самых горячих мест готовы делать более конкретный query builder или писать SQL явнее.

---

## Мини-порядок работы с медленным запросом

1. Зафиксировать сам запрос и его параметры.
2. Прогнать `explain analyze`.
3. Понять, где основная стоимость:
   - чтение,
   - сортировка,
   - `JOIN`,
   - агрегация,
   - слишком большой объём строк.
4. Подобрать один индекс под конкретный паттерн.
5. Снова прогнать `explain analyze`.
6. Проверить, не ухудшили ли мы запись и не создали ли дублирующий индекс.

## Частые ошибки

- индексируют каждое поле по отдельности, хотя нужен один хороший составной индекс;
- копируют индекс из другого запроса без анализа своей фильтрации;
- не учитывают сортировку;
- ждут, что индекс решит проблему плохой пагинации через большой `offset`;
- лечат тяжёлую read-модель индексом вместо materialized view или precompute;
- забывают про цену индекса на `insert`, `update`, `delete`.

## Что полезно завести рядом

- [[Как читать EXPLAIN ANALYZE в Postgres]];
- [[Безопасное создание индексов в production]];
- [[pg_stat_statements]];
- [[VACUUM, autovacuum и bloat в Postgres]].

## Связи

- [[00 Postgres и данные]]
- [[План изучения Postgres]]
- [[Уровни изоляции транзакций]]
- [[Read replica]]
- [[Materialized view]]
- [[Как читать EXPLAIN ANALYZE в Postgres]]
- [[Безопасное создание индексов в production]]
- [[pg_stat_statements]]
- [[VACUUM, autovacuum и bloat в Postgres]]
