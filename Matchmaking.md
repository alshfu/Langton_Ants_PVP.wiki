# Matchmaking

---

## Алгоритм

Matchmaker запускается каждые **500 мс** и пытается сформировать матчи из очереди.

### Очередь (Redis SORTED SET)

```
ZADD mm:queue:eu  1247  "user-uuid-1"
ZADD mm:queue:eu  1253  "user-uuid-2"
ZADD mm:queue:eu   998  "user-uuid-3"
```

Score = SR рейтинг игрока. `ZRANGEBYSCORE` выдаёт игроков в диапазоне SR за O(log N).

---

## Expanding Window

Чем дольше игрок ждёт — тем шире диапазон SR для поиска:

```
t = 0  сек   →  ±50 SR   (очень строго)
t = 10 сек   →  ±100 SR
t = 20 сек   →  ±200 SR
t = 30 сек   →  ±300 SR
t = 60 сек   →  ±500 SR  (максимум)
```

```ts
// srWindow.ts
export function getSrWindow(waitSeconds: number): number {
  return Math.min(50 + Math.floor(waitSeconds / 10) * 50, 500)
}
```

---

## Жизненный цикл

```
1. mm:join  →  добавить в Redis SORTED SET
2. каждые 500 мс:
     for player in queue:
       window = getSrWindow(player.waitTime)
       candidates = ZRANGEBYSCORE(queue, player.sr - window, player.sr + window)
       if candidates.count >= MIN_PLAYERS:
         → CREATE_MATCH → game-worker
         → mm:found → всем игрокам через WS
3. Игроки: mm:accept в течение 15 сек
4. Если кто-то mm:decline или таймаут → матч отменяется, остальные возвращаются в очередь
```

---

## Защита от смурфинга

Первые 20 матчей: агрессивный рост SR:
- Победа → **+200 SR** (вместо обычных +25)
- Поражение → обычное изменение

Быстро выводит новые аккаунты на реальный уровень.

---

## Backfill (замена дисконнектов)

Если игрок дисконнектится в первые 30 секунд матча:

```
1. Отметить слот как "требует backfill"
2. Опубликовать в Redis: "нужен игрок ~SR X в регионе EU"
3. Matchmaker проверяет очередь — если есть подходящий → вставить в матч
4. Таймаут 30 сек → матч продолжается без замены
```

---

## SR (Skill Rating) формула

Основана на ELO, адаптирована для нескольких игроков:

```
ΔSR = K × (actual_score - expected_score)

K = 32 для новых игроков (<100 матчей)
K = 16 для опытных (≥100 матчей)

expected_score = 1 / (1 + 10^((opponent_avg_sr - player_sr) / 400))
actual_score   = (N - place) / (N - 1)   // 1.0 за 1 место, 0.0 за последнее
```
