# API: auth (Stage 9.6)

Google OAuth + HS256 session JWT. Опциональный layer над anonymous device-id системой (Stage 9.2).

## Архитектура

```
┌──────────┐   1. Google ID    ┌──────────┐  2. POST          ┌──────────┐
│ Client   │ ───────token───► │ Google   │  /api/auth/google │ Server   │
│ (GIS)    │                  │ IS popup │ ◄─────────────────│ (mvp)    │
└──────────┘                  └──────────┘                    └──────────┘
                                                                    │
                                              3. session JWT (HS256) ▼
                                              { userId, sub, name, iat, exp }
                                                                    │
            4. join_room.authToken / find_match.authToken           │
            ──────────────────────────────────────────────────────► │
                                                                    │
                                              5. router verifies, sets conn.userId
                                                                    │
                                              6. Match recorded against authed user
```

## Файлы

### Server
| Файл | Назначение |
|------|-----------|
| `services/mvp-server/src/auth.ts` | HS256 JWT sign/verify, Google ID token verifier (google-auth-library) |
| `services/mvp-server/src/authApi.ts` | HTTP endpoints — `POST /api/auth/google`, `GET /api/auth/me` |
| `services/mvp-server/src/persistence.ts` | `User.googleSub/email/picture`, `upsertGoogleUser`, `getUserById`, `userByGoogle` index |
| `services/mvp-server/src/router.ts` | `verifyAuthToken` helper; `join_room`/`find_match` берут identity из payload |

### Client
| Файл | Назначение |
|------|-----------|
| `langton-arena-web/src/lib/auth.ts` | Storage, decodeJwt, GIS loader, `getGoogleIdToken`, `exchangeGoogleIdToken`, `fetchMe` |
| `langton-arena-web/src/state/AuthContext.tsx` | React provider — `status`, `user`, `token`, `signIn`, `signOut`, `refresh` |
| `langton-arena-web/src/components/AuthChip.tsx` | Header chip — Sign in / avatar + dropdown |
| `langton-arena-web/src/screens/MatchScreen.tsx` | `authTokenRef` → join_room.authToken |
| `langton-arena-web/src/screens/MatchmakingScreen.tsx` | `authTokenRef` → find_match.authToken |

## HTTP API

### POST `/api/auth/google`

Обмен Google ID токена на наш session JWT.

**Request:**
```json
{
  "idToken": "<google ID JWT>",
  "deviceId": "<optional anonymous device-id>"
}
```

**Response 200:**
```json
{
  "token": "<HS256 session JWT, 30 days TTL>",
  "user": {
    "id": "u-...",
    "nickname": "Alex S",
    "email": "alex@example.com",
    "picture": "https://lh3.googleusercontent.com/...",
    "rating": 1500,
    "wins": 0, "losses": 0, "draws": 0, "totalMatches": 0
  }
}
```

**Errors:**
- `400 missing_idToken` — body не содержит idToken
- `401 invalid_idToken` — Google verifier rejected
- `503 auth_disabled` — `GOOGLE_CLIENT_ID` или `AUTH_JWT_SECRET` не настроены

**Linking logic:**
1. Если `userByGoogle[sub]` существует — возвращаем его (refresh meta).
2. Если `deviceId` маппится на anonymous user (без googleSub) — link'аем googleSub к нему. Сохраняем существующую rating/wins/losses.
3. Иначе создаём нового user.

### GET `/api/auth/me`

Header: `Authorization: Bearer <session JWT>`

**Response 200:** `{ "user": PublicUser }` — see above.

**Errors:**
- `401 missing_token` — no Bearer
- `401 invalid_token` — bad signature / expired
- `404 user_not_found` — JWT валидный, но `userId` отсутствует в persistence

## WebSocket protocol

### join_room

```ts
{
  type: 'join_room',
  roomCode, nickname, locale,
  deviceId?: string,
  resumeToken?: string,
  spectator?: boolean,
  authToken?: string,   // NEW Stage 9.6
}
```

Если `authToken` валиден: `conn.userId = payload.userId`, `conn.nickname = payload.name` (overrides msg.nickname). Иначе — fallback на deviceId path.

### find_match

```ts
{ type: 'find_match', nickname, deviceId?, authToken?: string }
```

С `authToken`: matchmaker берёт реальный `user.rating` для ELO-based pairing.

## HS256 session JWT

- **Alg:** HS256 (HMAC-SHA256), via `node:crypto`.
- **Secret:** `process.env.AUTH_JWT_SECRET` — минимум 32 байта. Rotation инвалидирует все existing sessions.
- **Payload:** `{ userId, sub, name, iat, exp }`. Default TTL: 30 дней.
- **Verify:** timing-safe `crypto.timingSafeEqual`. Rejects: malformed, bad_signature, bad_alg, bad_payload, expired.

## Env vars

| Var | Where | Required for auth |
|-----|-------|------|
| `AUTH_JWT_SECRET` | server (`/etc/langton-arena.env`) | yes — 32+ bytes |
| `GOOGLE_CLIENT_ID` | server + client | yes — same value |
| `VITE_GOOGLE_CLIENT_ID` | client (Vite build-time) | yes |

Без любого — server вернёт 503 на `/api/auth/*`, `AuthChip` скрыт.

## Тесты

| File | Тесты |
|------|------|
| `tests/auth.test.ts` | 10 — sign/verify, expired, bad sig, bad alg, isAuthEnabled |
| `tests/authApi.test.ts` | 10 — POST/GET endpoints, linking, 503 disabled |
| `tests/wsAuth.test.ts` | 3 — join_room/find_match authToken paths |
| `src/lib/auth.test.ts` (web) | 10 — decode, expire, storage round-trip |

## Известные ограничения

- **One-tap popup только.** Manual button (`renderButton`) пока не используется — если One-Tap cooldown, sign-in fails через 60s timeout.
- **No refresh tokens.** TTL 30 дней — после expiry user должен sign-in заново.
- **No server-side blacklist.** Logout = только client-side clear localStorage. Украденный токен валиден до exp.
- **Stats merge не происходит.** Если у user'a два anonymous device, каждое из них linked к разному Google sub — побеждает первый, второй создаёт нового user'а.
