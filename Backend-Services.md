# Backend Services

Бэкенд — pnpm monorepo с 5 микросервисами и общим ядром `@langton/core`.

```
langton-arena-backend/
├── core/              ← @langton/core (shared game engine)
└── services/
    ├── api-gateway/
    ├── ws-gateway/
    ├── game-worker/
    ├── matchmaker/
    └── analytics-consumer/
```

---

## api-gateway — REST API

**Порт:** 3000  **Фреймворк:** Fastify

### Эндпоинты

| Группа | Маршруты |
|--------|----------|
| `/auth` | `POST /register`, `POST /login`, `POST /refresh`, `POST /logout` |
| `/me` | `GET /me`, `PATCH /me`, `GET /me/history` |
| `/players/:id` | Публичный профиль, статистика |
| `/matches` | История матчей, реплеи |
| `/leaderboard` | Топ-100 (обновляется каждую минуту из Redis) |
| `/social` | Друзья, блокировки |
| `/store` | Косметика, покупки |
| `/meta` | Статистика баланса игры |
| `/reports` | Жалобы на игроков |

### Middlewares
- **auth.ts** — JWT RS256 верификация
- **ratelimit.ts** — 100 RPS/IP, 1000 RPS/auth (Redis counters)
- **validation.ts** — JSON Schema валидация входных данных

---

## ws-gateway — WebSocket

**Порт:** 3001  **Библиотека:** `ws`  **Ёмкость:** ~10 000 соединений/процесс

### Жизненный цикл соединения

```
connect → auth:hello (JWT) → [matchmaking | lobby | match] → disconnect
```

### Обработчики

| Handler | Сообщения |
|---------|----------|
| auth.ts | `auth:hello` |
| matchmaking.ts | `mm:join`, `mm:leave` |
| lobby.ts | `lobby:ready`, `lobby:chat`, `lobby:squad` |
| match.ts | `match:input`, `match:hello` (reconnect) |
| ping.ts | `ping` / `pong` (latency measurement) |

### Backpressure
Медленным клиентам сбрасываются старые снапшоты — отправляется только последний + критические события.

---

## game-worker — Симуляция матчей

**Ёмкость:** ~50 матчей/процесс  **Tick rate:** 10 TPS (100 мс/тик)

### Жизненный цикл матча

```
CREATE_MATCH (Redis) → MatchState в памяти → tick loop →
  → вычислить дельты → broadcast в Redis → WS Gateway →
  → завершение → Postgres + S3 → освободить память
```

### Файлы

| Файл | Назначение |
|------|-----------|
| `worker.ts` | Получает задания, управляет MatchState |
| `match.ts` | MatchState объект в памяти |
| `tickLoop.ts` | setInterval 100 мс, вызывает stepLangton() |
| `deltaComputer.ts` | Diff состояний для экономии трафика |
| `broadcast.ts` | Публикует дельты в Redis → WS Gateway |
| `replayLog.ts` | Пишет replay JSON → S3/MinIO |

### Производительность
- 1 тик (сетка 100×100, 100 муравьёв) = 0.5–2 мс
- Память: ~512 МБ/воркер
- CPU: 5–10%/воркер

---

## matchmaker — Подбор игроков

**Алгоритм:** каждые 500 мс берёт игроков из Redis SORTED SET

### SR Window (expanding search)

```
Старт:       ±50 SR
После 10 сек: ±100 SR
После 20 сек: ±200 SR
...
После 60 сек: ±500 SR (максимум)
```

### Файлы

| Файл | Назначение |
|------|-----------|
| `queue.ts` | Redis SORTED SET (score = SR рейтинг) |
| `matcher.ts` | Главный цикл формирования матчей |
| `srWindow.ts` | Expanding window по времени ожидания |
| `backfill.ts` | Замена дисконнектов из очереди (30 сек) |

---

## analytics-consumer — Аналитика

**Pipeline:** Redpanda → ClickHouse

Каждое игровое событие (захват клетки, убийство, смерть) публикуется game-worker в Redpanda. analytics-consumer читает поток и батчами пишет в ClickHouse.

**Латентность:** почти реальное время (батч каждые несколько секунд)  
**Хранение:** 90 дней сырые события, постоянно — агрегаты (materialized views)
