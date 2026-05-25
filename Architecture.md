# Architecture

## Общая схема

```
                    ┌─────────────────┐
                    │   Client (React) │
                    │  localhost:5173  │
                    └────────┬────────┘
                             │ HTTP / WebSocket
              ┌──────────────┴──────────────┐
              │                             │
      ┌───────▼──────┐            ┌────────▼────────┐
      │  api-gateway │            │   ws-gateway    │
      │  REST :3000  │            │  WebSocket :3001│
      └───────┬──────┘            └────────┬────────┘
              │                            │
              └──────────┬─────────────────┘
                         │ Redis pub/sub
              ┌──────────┼──────────────────┐
              │          │                  │
     ┌────────▼───┐  ┌───▼──────┐  ┌───────▼────┐
     │ game-worker│  │matchmaker│  │ analytics  │
     │  (матчи)   │  │  (очередь│  │ -consumer  │
     └────────────┘  └──────────┘  └────────────┘
              │                         │
     ┌────────┴────────┐       ┌────────▼────────┐
     │   PostgreSQL    │       │   ClickHouse    │
     │     Redis       │       │   Redpanda      │
     │     MinIO       │       └─────────────────┘
     └─────────────────┘
```

---

## Ключевые принципы

### 1. Server-Authoritative
Сервер — единственный источник истины. Клиент только рендерит. Читинг исключён на уровне архитектуры.

### 2. Детерминированная симуляция
```
seed + inputs → всегда одинаковый результат
```
- Используется seeded PRNG (mulberry32), никогда `Math.random()`
- Нет операций с плавающей точкой в игровой логике
- Реплеи хранятся как лог входов (5–15 КБ), не как снапшоты состояния (30 МБ)

### 3. Shared Game Engine
Один и тот же TypeScript-код работает и на бэкенде (авторитет), и на фронтенде (предсказание клиента):

```
langton-arena-backend/core/   ← canonical source
langton-arena-web/src/core/   ← frontend copy (sync manually until workspace is set up)
```

### 4. Client-Side Prediction
Клиент предсказывает результат хода не дожидаясь сервера (скрывает 100 мс задержки). При расхождении — плавная интерполяция.

### 5. Event Sourcing
Каждое действие → событие в логе. Текущее состояние = свёртка всех событий. Полный аудит и возможность реплея.

---

## Технологический стек

| Слой | Технология | Причина выбора |
|------|-----------|----------------|
| REST API | Fastify | 2–3× быстрее Express |
| WebSocket | `ws` library | Нативный, без overhead Socket.io |
| Сериализация | MessagePack | −40% трафика vs JSON |
| Auth | JWT RS256 | Без секрета на клиенте |
| Пароли | Argon2id | Лучший современный KDF |
| БД | PostgreSQL 16 | ACID, JSON, logical replication |
| Кэш/очереди | Redis 7 | SORTED SET для SR-очереди |
| Аналитика | ClickHouse | Миллисекунды на 1M+ событий |
| Стриминг | Redpanda | Kafka API без JVM |
| Хранилище | MinIO/R2 | S3-совместимый |
| Мониторинг | Prometheus + Grafana | Стандарт индустрии |

---

## Масштабирование

| Сервис | Стратегия |
|--------|-----------|
| api-gateway | Stateless → горизонтальное масштабирование |
| ws-gateway | Sticky sessions (consistent hashing по user_id) |
| game-worker | ~50 матчей/процесс, горизонтальное масштабирование |
| matchmaker | 1 инстанс/регион (v1), multi-region в v1.5 |
| analytics | Kafka consumer group |
