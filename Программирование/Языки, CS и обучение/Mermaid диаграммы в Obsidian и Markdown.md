---
type: reference
created_at: 2026-03-23
theme: Разработка и системы
topics:
  - Разработка и системы
  - Mermaid
  - Документация
status: active
aliases:
  - Mermaid диаграммы
  - Mermaid в Obsidian
---

# Mermaid диаграммы в Obsidian и Markdown

## Коротко

`Mermaid` удобен, когда хочется быстро рисовать схемы прямо в заметке: без картинок, без внешних редакторов и с возможностью редактировать всё как текст.

## Базовый принцип

Диаграмма вставляется в fenced code block:

```mermaid
flowchart TD
    A["Старт"] --> B["Дальше"]
```

Если Obsidian поддерживает `Mermaid`, блок отрисуется как схема, а не как обычный код.

## Когда Mermaid особенно хорош

- объяснить архитектуру сервиса;
- показать flow запроса или события;
- быстро набросать зависимость шагов;
- зафиксировать состояние машины;
- нарисовать sequence между сервисами.

## Когда он не лучший выбор

- очень сложная визуальная схема с ручной компоновкой;
- красивый финальный артефакт для презентации;
- диаграмма, где важен дизайнерский контроль над каждым пикселем.

## Полезные правила

- Короткие подписи почти всегда лучше длинных.
- Если в тексте узла есть скобки или пунктуация, безопаснее брать подпись в кавычки.
- Лучше 5 небольших схем, чем одна гигантская.
- В технических заметках схема должна объяснять структуру, а не заменять текст.

## 1. Flowchart

Самый универсальный тип.

```mermaid
flowchart TD
    A["Пользователь"] --> B["API"]
    B --> C["Postgres"]
    B --> D["Redis"]
    B --> E["Kafka"]
```

Где полезен:
- request flow;
- бизнес-процесс;
- high-level архитектура.

### Направления

- `TD` или `TB` — сверху вниз
- `LR` — слева направо

Пример:

```mermaid
flowchart LR
    A["Client"] --> B["Gateway"]
    B --> C["Backend"]
    C --> D["Database"]
```

### Условия

```mermaid
flowchart TD
    A["Есть токен?"] -->|Да| B["Проверить подпись"]
    A -->|Нет| C["401"]
    B -->|Валиден| D["Продолжить"]
    B -->|Нет| C
```

## 2. Sequence diagram

Лучший вариант, когда важно показать порядок сообщений между участниками.

```mermaid
sequenceDiagram
    participant U as User
    participant API as Backend API
    participant DB as Postgres

    U->>API: POST /orders
    API->>DB: insert order
    DB-->>API: order_id
    API-->>U: 201 Created
```

Где полезен:
- HTTP flow;
- взаимодействие сервисов;
- сценарии с retry и timeout;
- outbox / saga / webhook flow.

### Пример с внешним сервисом

```mermaid
sequenceDiagram
    participant API as Backend
    participant PSP as Payment Provider
    participant DB as Postgres

    API->>DB: reserve payment row
    API->>PSP: create payment
    PSP-->>API: success
    API->>DB: mark payment as paid
```

## 3. State diagram

Подходит для сущностей с переходами состояний.

```mermaid
stateDiagram-v2
    [*] --> new
    new --> paid
    new --> cancelled
    paid --> shipped
    shipped --> delivered
```

Где полезен:
- статусы заказа;
- lifecycle job;
- статусы платежа;
- workflow тикета.

### Пример для job worker

```mermaid
stateDiagram-v2
    [*] --> ready
    ready --> running
    running --> done
    running --> failed
    failed --> ready
```

## 4. Mindmap

Удобен для обзора темы и декомпозиции знаний.

```mermaid
mindmap
  root((Postgres))
    Indexes
      B-Tree
      Partial
      Composite
    Transactions
      MVCC
      Isolation levels
      Locks
    Operations
      Vacuum
      Bloat
      pg_stat_statements
```

Где полезен:
- учебные заметки;
- карта темы;
- обзор раздела.

## 5. Class diagram

В технических заметках нужен реже, но полезен для моделей и отношений между сущностями.

```mermaid
classDiagram
    class User {
        +id: bigint
        +email: text
        +status: text
    }

    class Order {
        +id: bigint
        +user_id: bigint
        +status: text
    }

    User "1" --> "*" Order : places
```

Где полезен:
- доменная модель;
- объектные отношения;
- быстрое объяснение структуры данных.

## 6. Entity-Relationship diagram

Очень полезен для схем данных.

```mermaid
erDiagram
    USERS ||--o{ ORDERS : places
    ORDERS ||--o{ ORDER_ITEMS : contains
    PRODUCTS ||--o{ ORDER_ITEMS : appears_in

    USERS {
        bigint id
        text email
        text status
    }

    ORDERS {
        bigint id
        bigint user_id
        text status
    }
```

Где полезен:
- схема БД;
- объяснение связей между таблицами;
- быстрый обзор предметной области.

## 7. Journey

Редкий, но удобный тип для пользовательских сценариев.

```mermaid
journey
    title Покупка билета
    section Поиск
      Открыть сайт: 5: User
      Найти событие: 4: User
    section Оплата
      Ввести карту: 3: User
      Получить билет: 5: User
```

Где полезен:
- UX-путь;
- customer flow;
- разбор болевых точек пользовательского пути.

## 8. Gantt

Подходит для планов и расписаний.

```mermaid
gantt
    title План внедрения
    dateFormat  YYYY-MM-DD
    section Postgres
    Индексы           :a1, 2026-03-24, 2d
    EXPLAIN ANALYZE   :a2, after a1, 2d
    section Backend
    Retry policy      :b1, 2026-03-28, 2d
```

Где полезен:
- rollout plan;
- учебный маршрут;
- этапы рефакторинга.

## 9. Git graph

Полезен, когда хочется показать ветвление и merge flow.

```mermaid
gitGraph
    commit
    branch feature
    checkout feature
    commit
    commit
    checkout main
    merge feature
    commit
```

## Практические паттерны для Obsidian

### Архитектура сервиса

```mermaid
flowchart LR
    U["User"] --> API["Backend API"]
    API --> PG["Postgres"]
    API --> R["Redis"]
    API --> K["Kafka"]
```

### Event-driven flow

```mermaid
sequenceDiagram
    participant API as Backend
    participant DB as Postgres
    participant Relay as Outbox Relay
    participant Broker as Kafka

    API->>DB: write business data + outbox
    Relay->>DB: read pending outbox rows
    Relay->>Broker: publish event
```

### Состояния заказа

```mermaid
stateDiagram-v2
    [*] --> created
    created --> paid
    created --> cancelled
    paid --> shipped
    shipped --> delivered
```

## Частые ошибки

- писать слишком длинные подписи узлов;
- делать одну огромную диаграмму вместо нескольких маленьких;
- забывать про кавычки в сложных подписях;
- пытаться через Mermaid рисовать вообще всё подряд;
- использовать схему без поясняющего текста.

## Хороший рабочий шаблон

Когда делаете новую техническую заметку, полезно держать такой порядок:

1. Короткое текстовое описание.
2. Одна high-level схема.
3. Ниже 1-2 более конкретные схемы, если нужно.
4. Потом уже SQL, API, код или правила.

## Что полезно завести рядом

- заметку с вашими любимыми mermaid-шаблонами;
- отдельные схемы для Postgres, event-driven и backend-паттернов;
- шаблон “архитектурная заметка”, где mermaid уже встроен.

## Связи

- [[00 Разработка и системы]]
- [[00 Архитектурные паттерны backend-систем]]
- [[00 Event-driven и distributed flow]]
