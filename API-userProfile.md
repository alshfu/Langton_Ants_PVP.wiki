# API · User Profile

Stage 11.1 endpoints для отображения профиля игрока.

## Server — `mvp-server/src/userApi.ts`

### `GET /api/user/:id`

Возвращает публичный профиль (**без PII**: убраны `email`, `sub`, `deviceId`).

Response:
```json
{
  "id": "user_abc",
  "nickname": "Alex",
  "picture": "https://...",
  "rating": 1547,
  "wins": 12,
  "losses": 8,
  "draws": 2,
  "totalMatches": 22,
  "rank": 7,
  "verified": true,
  "createdAt": 1730000000000
}
```

- `rank` — global rank (используется `getUserRank(userId, minMatches=1)`). Если matches < minMatches → `rank: null` (unranked).
- 404 если user не найден.

### `GET /api/user/:id/matches?limit=20`

Recent matches пользователя. `outcome` посчитан **для запрошенного user** (территория > противника = `won`).

Response item:
```json
{
  "matchId": "match-123",
  "tickCount": 480,
  "finishedAt": 1735000000000,
  "outcome": "won",
  "myTerritory": 0.512,
  "opponent": { "id": "user_xyz", "nickname": "Bob", "picture": "..." },
  "opponentTerritory": 0.487
}
```

`outcome`: `'won' | 'lost' | 'draw'`. Limit max 50.

405 для non-GET. 404 для неизвестных `/api/user/*` paths.

## Persistence

- `getMatchesByUser(userId: string, limit: number): MatchRecord[]` — фильтрует `matches.json` по `players[].userId === userId`, sort `finishedAt DESC`.
- `getUserRank(userId: string, minMatches: number): number | null` — берёт leaderboard sort, возвращает index+1 или null.

NoOp + JsonFile implementations.

## Client — `lib/userProfile.ts`

```ts
fetchUserProfile(userId: string): Promise<UserProfile>
fetchUserMatches(userId: string, limit?: number): Promise<UserMatch[]>
```

## UI — `screens/ProfileScreen.tsx`

Mode определяется query string:
- `?user=ID` → чужой профиль (read-only)
- иначе мой профиль (если залогинен), либо CTA "Sign in"

Layout:
- **Header**: avatar + nickname + rank chip (#N or "unranked") + verified ✓ (Google users).
- **Stats grid** 4 tiles: ELO, Matches, Wins, Win%. `repeat(auto-fit, minmax(140px, 1fr))` → 2×2 mobile / 1×4 desktop.
- **Recent matches table**: outcome (won/lost/draw, цветной), territory %, opponent name (clickable → их профиль).

См. также: [[API-leaderboard]] · [[API-auth]] · [[Devlog]]
