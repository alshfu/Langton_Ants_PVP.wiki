# Database Schema

---

## PostgreSQL — основная БД

### users
```sql
CREATE TABLE users (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  username      VARCHAR(20) UNIQUE NOT NULL,  -- case-insensitive
  email         VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255),                  -- argon2id
  color_id      SMALLINT,
  shape_id      SMALLINT,
  is_guest      BOOLEAN DEFAULT false,
  is_banned     BOOLEAN DEFAULT false,
  created_at    TIMESTAMPTZ DEFAULT now(),
  last_seen_at  TIMESTAMPTZ
);
```

### user_progress
```sql
CREATE TABLE user_progress (
  user_id          UUID PRIMARY KEY REFERENCES users(id),
  level            INTEGER DEFAULT 1,
  xp               BIGINT DEFAULT 0,
  sr               INTEGER DEFAULT 1000,   -- ELO-подобный рейтинг
  peak_sr          INTEGER DEFAULT 1000,
  matches_played   INTEGER DEFAULT 0,
  wins             INTEGER DEFAULT 0,
  current_streak   SMALLINT DEFAULT 0
);
```

### matches
```sql
CREATE TABLE matches (
  id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  status         VARCHAR(16),   -- 'live', 'finished', 'aborted'
  mode           VARCHAR(16),   -- 'ranked', 'casual', 'sandbox'
  seed           BIGINT,        -- для детерминированного воспроизведения
  grid_size      SMALLINT,
  started_at     TIMESTAMPTZ,
  finished_at    TIMESTAMPTZ,
  replay_s3_key  VARCHAR(255),
  server_version VARCHAR(32)
);
```

### match_participants
```sql
CREATE TABLE match_participants (
  match_id        UUID REFERENCES matches(id),
  user_id         UUID REFERENCES users(id),
  final_place     SMALLINT,
  cells_captured  INTEGER,
  kills           SMALLINT,
  deaths          SMALLINT,
  combo_max       SMALLINT,
  sr_before       INTEGER,
  sr_after        INTEGER,   -- delta = sr_after - sr_before
  squad_rules     JSONB,     -- ['classic', 'spiral']
  PRIMARY KEY (match_id, user_id)
);
```

### Социальные таблицы
```sql
CREATE TABLE friendships (user_id UUID, friend_id UUID, status VARCHAR(16));
CREATE TABLE blocks      (blocker_id UUID, blocked_id UUID);
CREATE TABLE reports     (reporter_id UUID, reported_id UUID, reason TEXT, match_id UUID);
```

---

## Redis — структуры данных

| Ключ | Тип | TTL | Содержимое |
|------|-----|-----|-----------|
| `mm:queue:{region}` | SORTED SET | — | userId → SR (score) |
| `online:{userId}` | STRING | 60 сек | heartbeat |
| `session:{token}` | HASH | 30 дней | userId, ip, createdAt |
| `refresh_family:{familyId}` | SET | 30 дней | список токенов в цепочке |
| `leaderboard:top100` | ZSET | 1 мин | userId → SR |
| `ratelimit:{ip}:{window}` | STRING | window | счётчик запросов |
| `match:{matchId}:worker` | STRING | — | адрес game-worker |

---

## ClickHouse — аналитика

### match_events
```sql
CREATE TABLE match_events (
  match_id   UUID,
  tick       UInt32,
  ts         DateTime64(3),
  event_type LowCardinality(String),  -- capture, kill, death, clash
  actor_id   Nullable(UUID),
  payload    String                    -- JSON
)
ENGINE = MergeTree()
PARTITION BY toYYYYMM(ts)
ORDER BY (match_id, tick)
TTL ts + INTERVAL 90 DAY;
```

### Materialized Views (агрегаты — постоянно)

```sql
-- Ежедневная статистика игрока
CREATE MATERIALIZED VIEW player_daily_stats AS
SELECT
  toDate(ts)                          AS day,
  actor_id                            AS user_id,
  countIf(event_type = 'capture')     AS captures,
  countIf(event_type = 'kill')        AS kills,
  countIf(event_type = 'death')       AS deaths
FROM match_events
GROUP BY day, user_id;
```

Запросы выполняются за миллисекунды даже на 10M+ событий.
