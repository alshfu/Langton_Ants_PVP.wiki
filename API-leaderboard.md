# API · Leaderboard

Stage 11 endpoint для отображения top игроков по ELO.

## Server — `mvp-server/src/leaderboardApi.ts`

### `GET /api/leaderboard`

Query params:
- `limit` (default 25, max 100) — page size
- `offset` (default 0) — pagination
- `minMatches` (default 1) — минимум сыгранных матчей; убирает чистых guests без матчей

Response:
```json
{
  "items": [
    {
      "rank": 1,
      "id": "user_abc",
      "nickname": "Alex",
      "picture": "https://...",
      "rating": 1547,
      "wins": 12,
      "losses": 8,
      "draws": 2,
      "totalMatches": 22,
      "verified": true
    }
  ],
  "total": 134,
  "limit": 25,
  "offset": 0
}
```

- `rank` — позиция в global leaderboard (после фильтра minMatches).
- `verified: true` — пользователь зашёл через Google (provider='google'). Guests — `false`.
- Sort: `rating DESC`, ties broken by `totalMatches DESC`.

CORS: same headers как `/api/replays` (`Access-Control-Allow-Origin: *`, `GET, OPTIONS`).
Не-GET → 405. Неизвестный path под `/api/leaderboard/*` → 404.

## Persistence — `queryLeaderboard(query: LeaderboardQuery): User[]`

In-memory или JsonFile реализация. Полный sort + filter в JS — для масштаба до ~10k users достаточно. При росте мигрировать на индекс/SQL.

## Client — `lib/leaderboard.ts`

```ts
fetchLeaderboard({ limit?: number; offset?: number; minMatches?: number }):
  Promise<LeaderboardResponse>
```

Same-origin fetch (`/api/leaderboard` → nginx → :8080).

## UI — `screens/LeaderboardScreen.tsx`

Table: `40px(rank) 1fr(name) 64px(elo) 70px(W-L-D) 70px(matches)` — помещается в 390px viewport.

- **Gold / silver / bronze** ranks #1-3 (цветовые акценты).
- **"(you)"** подсветка для своей записи (`auth.user.id === item.id`).
- Verified ✓ badge рядом с nickname для Google users.
- Click row → push `?user=ID` + setScreen('profile').
- Hover + keyboard Enter — accessible nav.

См. также: [[API-userProfile]] · [[Devlog]]
