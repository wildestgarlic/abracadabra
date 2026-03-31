---
type: plan
created_at: 2026-03-22
theme: Программирование
topics:
  - Программирование
  - Go
  - Backend
status: active
---

# План изучения Go

## Коротко

Этот план не про базовый Go. Он про то, что действительно даёт прирост senior-разработчику: глубокое понимание runtime, точную работу с concurrency, предсказуемую производительность, устройство больших сервисов и инженерные компромиссы в production.

## Главный порядок

1. Runtime, scheduler, memory model и GC.
2. Продвинутая concurrency и cancellation.
3. Производительность, профилирование и allocation discipline.
4. Архитектура больших Go-сервисов.
5. Надёжность, observability и эксплуатационное поведение.
6. Глубокое чтение stdlib и зрелых production-кодовых баз.

## Тема 1. Runtime, scheduler и memory model

Что изучать:
- GMP scheduler;
- preemption;
- stack growth;
- escape analysis;
- memory model;
- happens-before;
- устройство GC на прикладном уровне;
- как runtime влияет на latency и throughput.

Как понять, что освоено:
- понятно, почему одна и та же логика по-разному ведёт себя под нагрузкой;
- получается связывать поведение сервиса с работой scheduler и GC;
- `go build -gcflags=-m`, `GODEBUG` и runtime-эффекты перестают быть магией.

Что практиковать:
- разбирать escape analysis на реальном коде;
- смотреть, как аллокации влияют на hot path;
- связывать latency spikes с GC и конкурентной нагрузкой.

## Тема 2. Продвинутая concurrency

Что изучать:
- fan-in / fan-out под реальной нагрузкой;
- bounded concurrency;
- worker pools и backpressure;
- `context` как контракт жизненного цикла;
- leak prevention;
- race conditions, deadlocks, starvation;
- coordination без лишних channels;
- когда `sync.Mutex` лучше channel-based orchestration.

Как понять, что освоено:
- concurrency проектируется осознанно, а не “как получилось”;
- получается замечать и предотвращать goroutine leaks;
- понятна цена конкуренции по памяти, CPU и сложности дебага.

Что практиковать:
- разбирать существующие пайплайны на предмет cancellation gaps;
- строить сервисные операции с bounded parallelism;
- отдельно сравнивать решения на channel, mutex и atomic.

## Тема 3. Производительность и профилирование

Что изучать:
- CPU profile;
- heap profile;
- alloc profile;
- block и mutex profiles;
- benchmarking без самообмана;
- влияние layout данных на allocations;
- `sync.Pool`;
- zero-copy и переиспользование буферов там, где это оправдано.

Как понять, что освоено:
- оптимизация не делается наугад;
- bottleneck локализуется в CPU, памяти, lock contention или IO;
- понятно, когда оптимизация действительно окупает усложнение кода.

Что практиковать:
- разбирать production-like `pprof` профили;
- писать benchmark'и на горячие участки;
- сравнивать несколько вариантов реализации по allocs/op и latency.

## Тема 4. Архитектура больших Go-сервисов

Что изучать:
- границы пакетов;
- internal vs shared abstractions;
- dependency direction;
- error propagation;
- transport / app / domain / persistence boundaries;
- кодогенерация там, где она реально помогает;
- anti-patterns больших codebase на Go;
- как не скатиться в over-abstraction.

Как понять, что освоено:
- сервис остаётся понятным после роста команды и функциональности;
- проще удалять или менять слои, чем обходить старую архитектуру;
- интерфейсы и пакеты появляются как следствие границ, а не как ритуал.

Что практиковать:
- разбирать layout зрелых сервисов;
- пересобирать реальный модуль с упором на ясные границы;
- фиксировать типовые anti-patterns: god packages, premature interfaces, shared util hell.

## Тема 5. Надёжность и эксплуатационное поведение

Что изучать:
- graceful shutdown;
- deadlines и cancellation across boundaries;
- connection pooling;
- поведение под деградацией зависимостей;
- structured logging;
- tracing;
- метрики;
- как Go-сервис ведёт себя при high load, partial failure и slow downstream.

Как понять, что освоено:
- вы проектируете не только happy path;
- поведение сервиса при перегрузке и остановке становится предсказуемым;
- observability встроена в дизайн, а не прикручена после инцидента.

Что практиковать:
- разбирать shutdown path сервиса;
- моделировать slow downstream и timeout storms;
- проектировать минимально полезный observability contract для сервиса.

## Тема 6. Stdlib и зрелые кодовые базы

Что изучать:
- `net/http`;
- `context`;
- `database/sql`;
- `sync`;
- `runtime`;
- хорошие production-репозитории на Go;
- эволюцию решений в стандартной библиотеке.

Как понять, что освоено:
- вы начинаете видеть, почему stdlib устроена именно так;
- меньше спорите на вкусах и больше опираетесь на реальные trade-off;
- легче читать и критиковать архитектурные решения в больших сервисах.

Что практиковать:
- читать stdlib не фрагментами, а модулями;
- конспектировать design trade-offs;
- сравнивать свои привычные решения с тем, как это сделано в зрелом Go-коде.

## Практический маршрут

### Первая волна

- runtime
- memory model
- advanced concurrency
- profiling

### Вторая волна

- service architecture
- backpressure
- cancellation across layers
- observability

### Третья волна

- stdlib deep dives
- production code reading
- targeted optimization
- reliability under failure

## Как лучше учить это на senior-уровне

- брать реальные production-проблемы и разбирать их до механики runtime;
- вести заметки не “что делает пакет”, а “какой trade-off он выбирает”;
- регулярно читать stdlib и зрелые сервисы;
- измерять поведение кода, а не опираться на интуицию;
- связывать Go-решения с backend-архитектурой, Postgres, очередями и деградацией зависимостей.

## Как понять, что трек реально двигается

- вы лучше понимаете, почему сервис ведёт себя так под нагрузкой, а не иначе;
- архитектурные решения в Go становятся более осознанными и менее ритуальными;
- вы быстрее находите bottleneck, leak, contention или неудачную границу абстракции;
- язык начинает помогать проектировать системы, а не просто реализовывать handlers.
