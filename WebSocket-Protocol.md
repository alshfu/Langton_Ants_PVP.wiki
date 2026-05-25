# WebSocket Protocol

Весь realtime-обмен идёт через WebSocket с бинарной сериализацией MessagePack (-40% трафика vs JSON).

**Endpoint:** `ws://host:3001`

---

## Формат сообщения

```ts
interface WsMessage {
  type:    string    // тип сообщения
  seq:     number    // порядковый номер (для упорядочивания)
  ts:      number    // server timestamp (ms)
  payload: unknown   // данные конкретного типа
}
```

---

## Client → Server (15 типов)

| Тип | Когда | Payload |
|-----|-------|---------|
| `auth:hello` | При подключении | `{ token: string }` |
| `ping` | Каждые 5 сек | `{ clientTs: number }` |
| `mm:join` | Войти в очередь | `{ mode: string, region: string }` |
| `mm:leave` | Покинуть очередь | — |
| `mm:accept` | Принять найденный матч | `{ matchId: string }` |
| `mm:decline` | Отклонить матч | `{ matchId: string }` |
| `lobby:ready` | Готов к матчу | — |
| `lobby:not_ready` | Отменить готовность | — |
| `lobby:squad` | Выбрать набор правил | `{ rules: string[] }` |
| `lobby:chat` | Сообщение в лобби | `{ text: string }` |
| `match:input` | Игровое действие | `{ action: string, data: unknown }` |
| `match:hello` | Переподключение | `{ matchId: string, lastSeq: number }` |
| `match:chat` | Чат в матче | `{ text: string }` |
| `match:emote` | Эмодзи-реакция | `{ emoteId: string }` |
| `match:surrender` | Сдаться | — |

---

## Server → Client (17 типов)

| Тип | Когда | Payload |
|-----|-------|---------|
| `auth:ok` | JWT принят | `{ userId, username, sr }` |
| `auth:error` | JWT отклонён | `{ code, message }` |
| `pong` | Ответ на ping | `{ serverTs, clientTs }` |
| `mm:queued` | Встали в очередь | `{ position, eta }` |
| `mm:found` | Матч найден | `{ matchId, players[], acceptDeadline }` |
| `mm:cancelled` | Матч отменён | `{ reason }` |
| `lobby:state` | Снапшот лобби | `{ players[], countdown }` |
| `lobby:player_ready` | Игрок готов | `{ userId }` |
| `lobby:chat` | Сообщение в чате | `{ userId, text, ts }` |
| `match:start` | Матч начался | `{ matchId, seed, players[], gridSize }` |
| `match:tick` | Дельта состояния | `{ tick, delta }` (каждые 10 тиков — полный снапшот) |
| `match:event` | Игровое событие | `{ tick, type, actorId, data }` |
| `match:hello` | Ответ на reconnect | `{ snapshot, missedEvents[] }` |
| `match:end` | Матч завершён | `{ rankings[], srDeltas[], replayId }` |
| `match:chat` | Чат | `{ userId, text }` |
| `match:emote` | Эмодзи | `{ userId, emoteId }` |
| `error` | Общая ошибка | `{ code, message }` |

---

## match:tick — дельта vs снапшот

Для экономии трафика каждый тик отправляется только дельта (изменённые клетки):

```ts
// Каждый тик (100 мс)
{ type: 'match:tick', payload: { tick: 142, delta: { cells: [[x,y,owner,color], ...], ants: [...] } } }

// Каждый 10-й тик (1 сек) — полный снапшот для синхронизации
{ type: 'match:tick', payload: { tick: 150, snapshot: { grid: [...], ants: [...], scores: {...} } } }
```

---

## Rate Limits

| Направление | Лимит |
|------------|-------|
| Client → Server | 50 сообщений/сек |
| Превышение | Предупреждение × 3, затем disconnect |

---

## Reconnect

При разрыве соединения клиент отправляет `match:hello` с `lastSeq`. Сервер отвечает снапшотом + пропущенными событиями.

**Окно восстановления:** 30 секунд. После — матч продолжается без игрока (DC = поражение если >30 сек).
