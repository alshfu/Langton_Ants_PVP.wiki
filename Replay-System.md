# Replay System

---

## Идея

Матч детерминирован: один и тот же `seed` + одинаковые `inputs` = битовой идентичный результат.

Вместо записи каждого кадра (30 МБ) сохраняется только **лог входов** (5–15 КБ).

---

## Формат файла `.lreplay`

```json
{
  "version": "1.0",
  "match_id": "uuid",
  "server_version": "v1.2.3",
  "seed": 1234567890,
  "grid_size": 100,
  "players": [
    { "id": "uuid", "username": "Player1", "sr": 1250, "rules": ["classic"] }
  ],
  "inputs": [
    { "tick": 0,   "type": "match:start" },
    { "tick": 145, "player_id": "uuid", "type": "select_ant", "data": { "antIndex": 0 } },
    { "tick": 312, "player_id": "uuid", "type": "change_rule", "data": { "rule": "spiral" } }
  ],
  "result": {
    "winner_id": "uuid",
    "duration_ticks": 1800,
    "scores": { "uuid1": 3420, "uuid2": 1850 }
  }
}
```

---

## Хранение

```
game-worker → replayLog.ts → gzip → MinIO/S3
                                     bucket: replays
                                     key: {year}/{month}/{match_id}.lreplay.gz
```

**Размер:** 5–15 КБ (сжатый) vs 30 МБ для покадровой записи  
**Retention:** бесплатно 30 дней, premium — без ограничений

---

## Воспроизведение

```ts
// Клиент скачивает .lreplay.gz, распаковывает и запускает симуляцию заново
const replay = await fetchReplay(matchId)
const sim = createSim(replay.seed, replay.grid_size, replay.players)

for (const input of replay.inputs) {
  // Прокрутить симуляцию до нужного тика
  while (sim.tick < input.tick) {
    stepLangton(sim)
  }
  applyInput(sim, input)
}
```

Поскольку движок детерминирован — результат всегда совпадает с оригиналом.

---

## Версионирование

В `.lreplay` хранится `server_version`. При воспроизведении клиент загружает **тот же движок** что использовался в матче. Это гарантирует корректность даже если правила изменились в новых версиях.
