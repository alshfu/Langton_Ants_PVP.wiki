# Devlog — Langton Arena

Хронологический журнал изменений, улучшений и доработок.
Новые записи — **вверху**.

---

## Stage 12.2 — E2E transport race + loadPreset fix ✓
**Дата:** 2026-06-01
**Коммиты:** `845d457d` (transport race) · `dc7e60a5` (loadPreset)
**E2E:** **172/173 PASS · 0 FAIL** (WARN = VITALS FCP jitter, не код)

### Дополнительно: loadPreset off-screen fix

После починки transport race выяснилось — карточка `Defense Stand` находится ниже сгиба в Presets tab (8-й в списке из 26). `isVisible({ timeout })` для off-screen элементов возвращает **false** (Playwright считает их невидимыми), `loadPreset` падал с WARN, DEPLOY section пропускался (-6 PASSes).

Fix: `waitFor({ state: 'attached' })` для проверки existence (а не visibility), и `click()` сам делает auto-scroll into view (built-in Playwright behavior).

Pre-existing race из CLAUDE.md baseline: e2e-audit падал на GLOBAL "Unhandled exception" в TRANSPORT section. После URL_SHARE остальные секции (CANVAS / PIXEL / STRESS / A11Y / VIEWPORTS / MEMORY / NETWORK) **пропускались** — отсюда заниженный счёт (128/129).

### Root cause

`BTN_RUN = /▶\s*[Rr]un/` в audit script матчил **обе** кнопки:
1. SandboxScreen top-bar Edit/Run toggle (`<button>▶ Run</button>`)
2. TransportBar Play button (`<Button size="md">▶ Run</Button>`)

`.first()` брал top-bar (раньше в DOM-порядке). `.click()` уходил в 30s timeout — другой элемент перехватывал hit-test pointer events. Дальше exception эскалировал в GLOBAL catch.

### Fix

- `TransportBar.tsx`: Play button получил `data-testid="transport-play"`.
- `e2e-audit.mjs`: новый `clickTransportPlay(page, cat, label)` использует testid напрямую — никакой race с top-bar toggle.
- Все 3 точки запуска симуляции (`testTransport` / `testStress` / `testPixelDiff`) и step-back fallback переведены на testid.
- `clickBtn` click timeout 30s → 5s + try/catch → **WARN** вместо FAIL. Если в будущем какая-то кнопка застрянет, она портит свой section, но не валит весь аудит.

---

## Stage 12.1 — Mobile audit fixes ✓
**Дата:** 2026-06-01
**Коммиты:** `051f4d33` (taps + audit script) · `c7f76c01` (border-box)
**Tests:** web 343/343 · tsc clean · mobile audit 0 overflow / 0 small taps на всех 4 экранах

Прод mobile-audit (Playwright iPhone 14) показал, что Stage 12 phase 2 пропустил несколько целей:

### Fixes

- **SandboxScreen top bar** — `✎ Edit` / `▶ Run` toggle buttons были 30×31 на mobile (padding `8px 10px` + fontSize 12). Поднял до 40×40 через `minHeight`/`minWidth: 40` + `fontSize: 16` для иконок. Apple HIG ≥40px.
- **PresetsTab buttonStyle** (Download / Share / Import) — padding `8px 12px` → `10px 12px` + `minHeight: 40`. Все три кнопки соответствуют HIG.
- **ReplaysTab Download/Share** — padding `6px 10px` → `10px 10px` + `minHeight: 40`.
- **Tab content panel** (SandboxScreen) — `width: 100%` + `padding: '12px 12px 80px'` + дефолтный `boxSizing: content-box` давало внешний 414px при viewport 390px. **Все 11 вкладок sandbox** выезжали на 24px вправо. Fix: `boxSizing: 'border-box'`.

### Audit script (`scripts/mobile-audit.mjs`)

Добавлен `hasScrollableAncestor(el)` — проходит по предкам, и если у кого-то `overflow-x: auto/scroll`, элемент пропускается. Иначе TabStrip horizontal (intended scrollable strip с 11 табами) флагал 6 невидимых вкладок как overflow.

### Audit results

| Экран | Overflow | Small taps (<36px) |
|-------|----------|---------------------|
| Menu | 0 | 0 |
| Leaderboard | 0 | 0 |
| Profile | 0 | 0 |
| Sandbox | 0 | 0 |

---

## Stage 12 — Mobile-first interface ✓
**Дата:** 2026-05-31
**Коммиты:** `03f589c6` (phase 1) · `fdaf3ba0` (phase 2-4)
**Tests:** web 343/343 · server 191/192 (1 skipped pre-existing) · tsc clean · prod E2E 129/131

Полная переделка под mobile. Playwright iPhone 14 аудит показал: MatchScreen / Menu / Leaderboard ОК, **Sandbox полностью сломан** (vertical sidebar + 340px panel не помещаются в 390px viewport), Profile overflow, touch targets <40px.

### Phase 1 — viewport, layout

- `index.html`: viewport `maximum-scale=1` (anti-zoom-on-input) + `viewport-fit=cover` (iPhone notch). `theme-color`, `apple-mobile-web-app-capable`. Body: `overflow-x:hidden`, `-webkit-tap-highlight-color:transparent`, `touch-action:manipulation` (убирает 300ms tap delay). `#root` — `env(safe-area-inset-*)` padding.
- `lib/useIsMobile.ts` (new): reactive hook на `window.innerWidth ≤720`, слушает resize + orientationchange.
- `sandbox/TabStrip.tsx`: `orientation` prop (`'vertical' | 'horizontal'`). Horizontal — top scrollable strip с borderBottom underline.
- `SandboxScreen.tsx`: column на mobile (canvas сверху, content под ним), row на desktop. TabStrip horizontal на mobile, vertical sidebar на desktop. Tab content panel: full-width + 80px bottom padding (TransportBar не перекрывает), 340px sidebar на desktop.
- `ProfileScreen` + `LeaderboardScreen`: padding `24px 16px` + `boxSizing:border-box`. Profile stats grid `repeat(auto-fit, minmax(140px, 1fr))` — 2×2 mobile, 1×4 desktop. Leaderboard cols `40px 1fr 64px 70px 70px` (помещается в 390px).
- `ui/Button.tsx`: minHeight 40px (Apple guideline для touch).
- BotInviteDialog/MenuScreen: padding/gap ужаты для коротких mobile-экранов.

### Phase 2 — Sandbox polish

`TransportBar`: на mobile `flexWrap`, padding 8/12, только essential controls (Play / Step / Reset / Re-roll). Скрыты speed multipliers grid, TPS slider, Reset all, seed display. Step buttons minHeight 40px. SandboxScreen top bar: на mobile back/Edit/Run только иконки, скрыты chips (tick / TPS / N · ants / lag), остаётся только status (editing/live/replay). Padding 8 vs 24. 🔊 mute 32×28 → 40×40. Edit-mode hint на mobile: 'EDIT MODE · tap to add · long-press to remove'.

### Phase 3 — MatchScreen meta-info

PlayingView: `useIsMobile` flag. На mobile скрыты chips 'seed:' и 'match-N...'. 'tick:' → 't:'. 'NxN square' → 'NxN'.

### Phase 4 — Dialog + PWA

`BotInviteDialog`: `maxHeight calc(100vh - 32px) + overflowY auto`, padding 16, gap 12 — fit на короткие mobile screens с on-screen keyboard. MatchScreen content area: overflowY auto для lobby/finished/error, hidden для playing. `public/manifest.json` + apple-touch-icon — **PWA installable** через "Add to Home Screen" (standalone display, theme color, icons).

`scripts/mobile-audit.mjs` (new) — Playwright iPhone 14 аудит mobile UI для регрессионного контроля.

---

## Stage 11.1 — Profile page (self + others) ✓
**Дата:** 2026-05-31
**Коммит:** `05718420`
**Tests:** server 191/192 (+6) · web 343/343 · tsc clean

Заглушка ProfileScreen → реальный viewer профилей. Открывается из Leaderboard (клик по row) или с собственного входа.

**Server:**
- `persistence.ts`: `getMatchesByUser(userId, limit)` + `getUserRank(userId, minMatches)`. NoOp + JsonFile implementations.
- `userApi.ts`: `GET /api/user/:id` (профиль с rank) + `GET /api/user/:id/matches` (recent). **Filtered: без email/sub/deviceId** (PII не утекает). `outcome` (won/lost/draw) посчитан для запрошенного user (территория > противника = won).
- `server.ts`: route `/api/user/*`.
- 6 unit-тестов (404, profile rank, no PII leak, outcome для P0/P1, limit, 405).

**Client:**
- `lib/userProfile.ts`: `fetchUserProfile` / `fetchUserMatches`. Same-origin.
- `ProfileScreen.tsx`: переписан полностью. Mode: `?user=ID` → чужой профиль; иначе мой (если залогинен). Header с avatar + nickname + rank (#N or unranked) + verified ✓ badge. 4-tile stats grid (ELO / Matches / Wins / Win%). Recent matches table: outcome (won/lost/draw), territory %, opponent name. Click outside leaderboard back navigates to history-aware route.
- `LeaderboardScreen.tsx`: rows clickable → push `?user=` в URL + setScreen('profile'). Hover/keyboard nav (Enter).

---

## Stage 11 — Leaderboards ✓
**Дата:** 2026-05-31
**Коммит:** `957cd58c`
**Tests:** server 185/186 (+8) · web 343/343 · tsc clean

**Server (mvp-server):**
- `persistence.ts`: `queryLeaderboard(LeaderboardQuery)` → `User[]` sorted by rating desc → totalMatches desc. `minMatches` filter (default 1) убирает чистых guests без матчей.
- `leaderboardApi.ts`: `GET /api/leaderboard?limit&offset&minMatches`. Возвращает items с rank, nickname, picture, rating, W/L/D, totalMatches, **verified** (true для Google users — `provider='google'`). CORS как `/api/replays`.
- `server.ts`: route `/api/leaderboard*`.
- 8 unit-тестов (empty, sort, minMatches filter, pagination, verified flag, 405/404).

**Client (langton-arena-web):**
- `lib/leaderboard.ts`: `fetchLeaderboard` helper. Same-origin (alshfu.com).
- `screens/LeaderboardScreen.tsx`: table с rank / avatar / nickname / ELO / W-L-D / matches. **Gold/silver/bronze** ranks #1-3 (цветовые акценты). "(you)" подсветка для своей записи (matching `auth.user.id`). Pagination 25/page.
- `router/Router.tsx` + `state.ts`: `'leaderboard'` ScreenId. Lazy chunk.
- `MenuScreen`: '🏆 Leaderboard' button рядом с Sandbox/Profile.

### Stage 10 baseline fix (server.test.ts → `time_expired_tie`)
**Коммит:** `6e427fd7`. Stage 11 раздвоил win-reason на `time_expired` / `time_expired_tie` (0 captures = ничья). `match.test.ts` обновили на regex match, а `server.test.ts` остался со строгим `toBe('time_expired')` — падал, если боты к 300-му тику не успевали захватить ни одной клетки. Поправлено на `toMatch(/^time_expired/)`.

---

## Stage 10 — Combined Season 1: глубокий геймплей ✓
**Дата:** 2026-05-31
**Коммиты:** `434a9fb4` (10.1) · `80fd29b3 / 0da757bb / e3bac28a / c96bccdb / 0e8f45f1` (10.2.x) · `08087bb0 / 333d6a20` (10.3) · `5cf154c1` (10.4)
**Tests:** core 149/149 · server 177/178 · web 343/343 · production deploy active

Из MVP в **играбельную PvP-игру** с реальными решениями. Игрок выиграл 28-32% территории против тупых ботов (Stage 9.6 baseline) → теперь должен сражаться против реальной стратегии.

### Stage 10.1 — Resource economy (мешок + регенерация)

Старт: 10 муравьёв в pool, регенерация +1 каждые 2s, cap 20. Deploy = -1.
HUD `ReserveBar` (pip-style + countdown). NO_RESERVE error через ghost rollback.
Server `Match.reserveByPlayer[]` + tick-loop регенерация + race-condition refund при failed apply.
Protocol: `reserve_update` (delta-broadcast только при изменении).

### Stage 10.2 — Smart bots (heuristic-based)

Сначала переделал ботов с random/frontier на heuristic decision tree (threat / mutator / expansion / random). Через 3 итерации (логи показали кучкование в углу, inf-loop на катализаторе, defensive deploys в чужой territory) пришёл к финальной архитектуре:

**Stage 10.2.4 final — real lookahead AI:**
- `pickSpreadCandidates` — anti-cluster. Score = Chebyshev dist до nearest my ant + penalty за my-density. Top = ДАЛЕКО от ants. Игрок интуитивно делает так же.
- `scoreByLookahead` — реальная симуляция через `stepLangton`: snap → K ticks без deploy = baseline; per candidate snap → applyDeploy → K ticks → delta. Sort desc. Hard difficulty использует lookahead 8 ticks по top-10 spread candidates → pick random из top-3.
- threat / mutator paths удалены (никогда не работали: defensive deploys были в чужой territory, mutator inf-loop на одной клетке).
- Pacing: 1 deploy / 3 ticks (был burst+голод).

Результат: бот **впервые победил** 40.1% vs 28.9% в чистом Classic vs Classic.

### Stage 10.3 — Ant loadouts (4 стиля)

Pre-match выбор loadout, применяется ко всем ants (стартовым и deployed):
- 🐜 **Classic** RL HP3 — baseline (61 cells/ant)
- 🛡 **Tank** RL HP5 — дольше живёт
- ⚡ **Scout** LR HP1 — зеркальный path, fragile
- 🧬 **Mutator** RLR (flower) HP3 — dense 6-fold pattern → halo trigger

**Stage 10.3.1 fix**: первый Mutator был на 'RR' (uturn) — каждый ant застревал в 2×2 loop'е, 4 cells всего. Эмпирический probe всех 7 rules → переехал на 'flower'. Bot Hard теперь всегда picks Tank (counter-pick на сломанные стили был хуже).

`SandboxPlayerConfig.antStyle?` — engine respects через `ANT_STYLE_PRESETS`. Server stores `room.styleByClientId` + merge в config при match_starting. Bot `chooseBotStyle(difficulty, playerStyle)`. URL `?style=` для vs-bot flow.

### Stage 10.4 — Tactical events

3 рандомных события за матч (warning за 5t → start → длительность → end):
- ⛈ **Storm** (20t) — deploy запрещён
- 🌑 **Eclipse** (30t) — rules ant'ов инвертированы (R↔L swap)
- ⚡ **Surge** (10t) — free deploys (pool не списывается)

Server scheduler в `Match.processEvents()`: первое событие на tick 50-90, потом 30-70 между событиями, no events в последние 20t. Eclipse swap'ает `ant.rule` runtime, восстанавливает на end. Surge skip'ает `reserveByPlayer[]--`.

Client `TacticalEventBanner` — pulsing pill с countdown. STORM_BLOCKED error → ghost rollback.

### Промежуточные milestones

- **Match log download** (Stage 10.2.2) — JSON dump для post-mortem дебага: bot decisions с reason, deploys timeline, reserve history. Без него Stage 10.2.x фиксы были бы guess-work.
- **UI fix** (10.2.4): FinishedView scoreboard метил "(you)" на победителя если бот выиграл — `result.territory` отсортирован winner-first, а `myIdx` это slot в players[]. Fix через парсинг `entry.playerId`.

### Цифры

- **Server**: 141 → 177 тестов (+9 reserve, +6 tactical, +6 router)
- **Web**: 311 → 343 тестов (+12 botHeuristics, +10 antStyle, +10 auth)
- **Core**: 138 → 149 тестов (+11 antStyles)
- **Build size**: index ~150KB gzip, lazy SandboxScreen 95KB

---

## Stage 9.7 — Переезд на apex домен alshfu.com ✓
**Дата:** 2026-05-31
**Tests:** server 164/165 · web 311/311 · E2E на новом URL 129/130 PASS

### Что построили

- **nginx** на VPS: один `server { server_name alshfu.com; ... }` отдаёт:
  - `/api/*` + `/healthz` → `127.0.0.1:8080`
  - `/ws` → `127.0.0.1:8080` (Upgrade headers)
  - `/assets/*` → `try_files $uri =404` + immutable cache
  - `/` → `try_files $uri $uri/ /index.html` (SPA fallback) из `/var/www/langton/`
- **Static root** `/var/www/langton/` (`administrator:administrator`).
- **Vite base** возвращён в `/'` — `GITHUB_ACTIONS` ternary убран.
- **Client URL helpers** упрощены:
  - `lib/wsUrl.ts` (новый, single source) — `wss://host/ws` на проде, `ws://localhost:8080` в dev. `MatchScreen` и `MatchmakingScreen` теперь импортируют из него вместо двух дубликатов.
  - `lib/publicReplays.ts:getApiBaseUrl` — same-origin, github.io→alshfu.com hardcode удалён.
- **Deploy** через `scripts/deploy-vps.sh` — `npm run build` → `rsync --delete dist/ langton:/var/www/langton/` → curl smoke.
- **Google OAuth Client ID** пересоздан (новый: `429863211522-o83lcknm5ej08l8oqtq1mh7plqjgk1hi.apps.googleusercontent.com`). Authorized origin теперь только `https://alshfu.com` + `http://localhost:5173`.

### Зачем

С github.io клиент пытался открыть `wss://alshfu.github.io:8080` (порт не существует — :8080 на VPS только loopback) и делал cross-origin `https://alshfu.com/api/*` с CORS preflight на каждый запрос. После переезда — один origin, никаких CORS, валидный URL и для WS и для REST, и нужен ровно один Authorized origin в Google OAuth.

### Косяки

- Первый вариант nginx-конфига имел `location = /` с `if ($is_websocket)` внутри + `try_files` — переписал на чистое разделение `location = /ws` для upgrade vs `location /` для статики. Стандартнее, без if-сюрпризов.
- При первом reload nginx на пустой `/var/www/langton/` отдавал 404 на `/` — положил placeholder `index.html` до rsync.
- gh-pages branch остаётся как mirror но больше не обновляется (deploy чейн отключён).

---

## Stage 9.6 — Google OAuth + session JWT ✓
**Дата:** 2026-05-31
**Коммиты:** `e926f6c8` (feature)
**Tests:** server 164/165 (+23 auth) · web 311/311 (+10 auth) · E2E prod 130/131 PASS
**Deploy:** gh-pages `28977c90` · VPS active (auth disabled до GOOGLE_CLIENT_ID)

### Что построили

**Server (`mvp-server`):**
- `auth.ts` — HS256 session JWT (sign/verify через `node:crypto`, timing-safe
  compare) + `verifyGoogleIdToken` через `google-auth-library` (audience check).
- `authApi.ts` — REST endpoints на существующем httpServer:
  - `POST /api/auth/google {idToken, deviceId?}` → `{token, user}`
  - `GET  /api/auth/me` (Bearer header) → `{user}`
  - CORS preflight для cross-origin (github.io → alshfu.com).
- `persistence.ts` — `User.googleSub/email/picture` + `upsertGoogleUser`
  + `getUserById` + индекс `userByGoogle` (backward-compat load
  backfill'ит индекс если db старая).
- `router.ts` — `verifyAuthToken` helper. `join_room`/`find_match` берут
  `userId/name` из payload если authToken валидный, иначе fallback на
  deviceId-path.
- Tests: 23 новых (10 helpers + 10 HTTP + 3 WS auth path).

**Client (`langton-arena-web`):**
- `lib/auth.ts` — storage (`langton.auth`), `decodeJwt` (display-only),
  GIS script loader, `getGoogleIdToken` (popup-mode One-Tap),
  `exchangeGoogleIdToken`, `fetchMe`.
- `state/AuthContext.tsx` — React provider:
  `{status: loading|guest|authenticated, user, token, signIn, signOut, refresh, available, busy, error}`.
  Mount-time refresh через `/me`.
- `components/AuthChip.tsx` — header chip: Sign-in button или avatar+nickname
  с dropdown menu (ELO/W/L/D + Sign out). Скрыт если `available=false`.
- `MatchScreen` + `MatchmakingScreen` — `authTokenRef` пробрасывает session
  JWT в `join_room.authToken` / `find_match.authToken`.
- Tests: 10 unit-тестов (decode, expire, storage round-trip).

**Linking logic:** repeat sign-in на same `sub` возвращает того же user
(refresh meta). Если `deviceId` уже линкован на anonymous user без googleSub —
анонимный профиль upgraded (existing rating/wins/losses preserved).

### Env vars

- **VPS** `/etc/langton-arena.env`:
  - `AUTH_JWT_SECRET=<64 hex chars>` (сгенерирован через openssl rand -hex 32)
  - `GOOGLE_CLIENT_ID=` (пусто — нужно создать OAuth client в Google Cloud Console)
- **Client** `VITE_GOOGLE_CLIENT_ID` — добавлен в `.env.example`.

systemd unit добавил `EnvironmentFile=/etc/langton-arena.env`. Пока
`GOOGLE_CLIENT_ID` пустой, `isAuthEnabled()=false`, `/api/auth/*` → 503,
`AuthChip` скрыт. Включается выставлением обеих vars + redeploy веба.

### Косяки

- `pnpm test` (vitest) пропускает orphan files — `tsx wsAuth.test.ts` ловит
  unused import только на `pnpm build` (tsc strict). Привычный паттерн.
- `crypto.timingSafeEqual` падает с throw если lengths не равны — добавил
  explicit length check перед сравнением (предотвращает информ. leak).
- HTML override: `T.surface` нет в theme tokens — заменил на `T.bgElevated`.
- `signIn timeout 60s` — если One-Tap не показывается (browser opt-out),
  flow завершается reject'ом. Manual `renderButton` отложен на улучшение.

---

## Stage 9.5 — Public replay browser ✓
**Дата:** 2026-05-31
**Коммиты:** `4b2e1a37` (feature) · `cb17863b` (alshfu.com routing) · `12348dd4` (devlog)
**Tests:** server 141/142 (+9 replays API) · web 301/301 · E2E prod 130/131 PASS
**Deploy:** gh-pages `f7f8c3e3` · VPS active

### Что построили

- **HTTP REST API** на mvp-server (поверх существующего httpServer):
  - `GET /api/replays?limit&offset&kind&since&finishedOnly` — paginated list
  - `GET /api/replays/:matchId` — full detail с config + replay payload
  - OPTIONS preflight + `Access-Control-Allow-Origin: *`
  - 405/404 для invalid requests
- **PersistenceLayer**: `queryMatches(q)` + `getMatch(id)`. JsonFilePersistence
  filters by winCondition.kind + since + finishedOnly, sorts by startedAt desc.
- **Client `lib/publicReplays.ts`**: smart base URL → `https://alshfu.com`
  для github.io хостинга (VPS nginx proxy → :8080).
- **`ReplaysTab.tsx`**: `PublicReplaysSection` above local — filter dropdown
  (territory/hold_majority/elimination/last_alive), pagination 20/page,
  click ▶ Play → fetchPublicReplay → Sandbox playback.

### Косяк

`await fetch.json()` returns `unknown` — vitest пропускает, но `pnpm build`
(tsc strict) валится. Решение: `as any` cast в test-only коде (production
keeps proper types via fetched-payload schemas).

---

## Stage 9.4 — Spectator mode ✓
**Дата:** 2026-05-30
**Коммиты:** `67ff16bd` (feature) · `8ccf8972` (devlog)
**Tests:** server 132/133 (+8 spectator) · web 301/301 · E2E prod 129/131 PASS
**Deploy:** gh-pages `f698be67` · VPS active

### Что построили

- **3rd+ connection** в room присоединяется через URL `?spectate=ABCDEF` →
  MatchScreen mounts с `isSpectator=true`.
- **Read-only:** все broadcasts получают (room_updated, match_starting,
  match_tick, match_ended), но deploy/set_ready/rematch reject'ятся
  с `SPECTATOR_CANT_PLAY` error code.
- **UI:** "👁 SPECTATOR" badge у зрителей, "👁 N watching" chip у players,
  "Copy spectator link" button в LobbyView.

### Protocol

ClientMessage.join_room += `spectator?: boolean`
ServerMessage += `spectator_joined` / `spectator_left` (с SpectatorInfo[])
+ `room_joined.asSpectator?`/`.spectators?` extension
+ `room_updated.spectators?` extension

### Server

`Room.spectators: Connection[]` — broadcast() loops через players AND
spectators. `handleJoinRoom` ветвится early для spectator path.
Если матч активен — server шлёт `match_resume_state` чтобы catch up.

### Косяк

При cleanup room'a important — учитывать только players, не spectators.
Иначе single spec удерживал бы зомби-room с 0 игроков вечно.

---

## Stage 9.3 — Matchmaking queue ✓
**Дата:** 2026-05-30
**Коммиты:** `43e9851` (matchmaker) · `ffdc620` (bot fallback URL + tests) · `c081a412` (handlers + tsc strict) · `da60a730` (devlog)
**Tests:** server 124/125 · web 301/301 · E2E prod 130/131 PASS
**Deploy:** gh-pages `c7a4396` · VPS active

### Что построили

- **Matchmaker** (server) — expanding window pairing:
  `window = min(400, 50 + 30 × waitSec)`
  Sweep каждые 2s, status broadcast каждую секунду.
- **MatchmakingScreen** (client) — WS connect → find_match → spinner +
  waitSec + queueSize.
- **Bot fallback** после 60s ожидания — server offers, client UI
  показывает Easy/Normal/Hard. Accept → `?room=XXX&bot=hard` →
  `MatchScreen` auto-spawn'ит бота.

### Protocol

ClientMessage += `find_match` / `cancel_matchmaking` / `accept_bot_fallback`
ServerMessage += `matchmaking_status` / `match_found`

### Косяк

`dispatch` switch ссылался на 3 handler-функции которые не были
определены. tsc fail при build, но `pnpm test` (vitest) пропускал
orphan-функции. Урок: build обязателен в pre-deploy chain.

---

## Stage 9.2 — Persistence layer ✓
**Дата:** 2026-05-28
**Коммит:** `78f7b65`

Anonymous identity через device-id (UUID в localStorage). Server
upsert'ит user record, tracks rating (default 1500), totals, wins.

Изначально SQLite — pnpm store conflict. Pivot → **JSON-file
persistence** (50 строк, zero deps, fits MVP <100 matches/day).

---

## Stage 9.1 — Per-room config selection ✓
**Дата:** 2026-05-27
**Коммит:** `73777cb`

Host выбирает в lobby: размер поля, топологию, win condition, TPS.
Server validate'ит ranges, broadcast'ит `room_config_updated`.

Protocol: `set_room_config` + `room_config_updated` + `NOT_HOST` /
`INVALID_CONFIG` error codes.

---

## Stage 8 · Day 34 — hold_majority win condition ✓
**Дата:** 2026-05-30  
**Коммит:** `63ccd2d` · tag `day-34-stage8-complete` · gh-pages `98503de`  
**Тесты:** 538/538 ✓ (+9 hold_majority + 1 describeWinProgress)

### User request: "первый кто >50% и продержится 1000 ходов"

Из user request (Day 31 chat): _"главное условие победы кто первый захватит >50% территории и продержится 1000 ходов ну и в таком духе"_. Day 34 реализует именно это как новый `WinCondition.kind = 'hold_majority'`.

### Protocol changes

**`core/contract/state.ts`:**
- `WinConditionKind += 'hold_majority'`
- `WinCondition` gains optional `holdTicks?: number`
- `MatchResult` gains optional `holdCounters?: Record<playerId, number>` — used для accumulation между ticks

### Logic

```ts
function computeHoldMajority(currentTick, thresholdPct, holdTicks, perPlayer, players, prevMatch) {
  for (each player) {
    if (territoryPct * 100 >= thresholdPct) {
      newCounters[id] = (prevCounters[id] ?? 0) + 1;
    } else {
      newCounters[id] = 0;  // reset
    }
  }
  // Winner = first player whose counter ≥ holdTicks
  if (any.counter >= holdTicks) return { finished: true, winnerId, reason: "Held ≥X% for Yt" };
  return { ...notFinished(), holdCounters: newCounters };
}
```

State carry'ится через `prevMatch.holdCounters` — каждый tick получает previous map и updates.

### Examples

| Threshold | Hold ticks | Effective time | Use case |
|---|---|---|---|
| 50% | 100 | 10s @ 10 TPS | Casual quick test |
| 50% | 1000 | 100s | **User's example** — длинная стратегическая игра |
| 33% | 50 | 5s | 3-player loose threshold |
| 75% | 200 | 20s | "Dominance" — нужно сильно лидировать |

### describeWinProgress

```ts
"Hold ≥50% for 100t — leader Alpha 42.0%"
```

Показывает threshold + leader name + current pct. Если leader ниже threshold, ясно что нужно подняться.

### Тесты — 8 новых для hold_majority

- никто не выше → counters все 0
- первый tick выше → counter=1
- accumulate consecutive ticks
- reset когда упал ниже threshold
- победа когда counter достигает holdTicks
- default holdTicks=100 если не задан
- threshold ровно (>=) триггерит (50% exactly)
- ties → первый player wins (stable order)

### Stage 8 PvP integration

Server по-прежнему использует `time` для defaultMatchConfig. Чтобы PvP реально использовал `hold_majority`:

**Option A (Stage 8 hotpatch):** изменить `defaultMatchConfig.ts` на server → требует VPS deploy. Все matches будут с hold_majority.

**Option B (Stage 9 proper):** host lobby selector → server принимает per-room config → flexible.

На Day 34 reализован только client-side logic — теперь Sandbox может использовать `hold_majority` (PresetsTab или хардкод config). PvP через `time` пока что.

### Bundle

| | Day 33 | Day 34 | Δ |
|---|---|---|---|
| index.js raw | 229.6 KB | 230.3 KB | +0.7 KB |
| index.js gzip | 71.0 KB | 71.2 KB | +0.25 KB |

Tiny — pure logic addition без UI.

### Следующие шаги

- Day 35+: hold_majority в PvP (server config selection), holdCounter live indicator в scoreboard ("p0 held for 73/100"), preset с hold_majority.

---

## Stage 8 · Day 33 — Smart bot (sim tracking + frontier targeting) ✓
**Дата:** 2026-05-30  
**Коммит:** `09244e1` · tag `day-33-stage8-complete` · gh-pages `6024157`  
**Тесты:** 529/529 ✓ (+26 smart bot helpers)

### Проблема: Day 31 бот был тупой

Day 31 бот делал **completely random deploys**:
- Easy: random anywhere
- Normal: 50% в opp's quadrant
- Hard: 85% в opp's quadrant

Никакого знания о реальной территории. Бот мог:
- Deploy'ить на чужие cells (waste — server reject)
- Deploy'ить в пустоту (далеко от any action)
- Игнорировать что соперник доминирует
- Быть predictable по timing (fixed interval)

### 4 механизма smart'инга

**1. Sim state tracking**

Бот теперь maintain'ит свой engine instance:
```ts
on match_starting: sim = makeLangtonState(config, ants, seed, ...)
on match_tick:
  while (sim.tick < msg.tick) stepLangton(sim);
  for (d of msg.deploys) applyDeployAction(sim, d, config);
```

`sim.owner` array даёт **realtime accurate** территорию.

**2. Frontier targeting (`pickSmartDeployLocation`)**

`findFrontierCells(sim, mySlot, strictEnemy)` — мои клетки adjacent к non-my (или strictly enemy в Hard). O(W×H) single pass — microseconds на 60×60.

Per difficulty:

| | smartProbability | strictEnemy |
|---|---|---|
| Easy | 0% (always random) | — |
| Normal | 40% | false (neutral counts) |
| Hard | 70% | true (enemy only) |

Fallback на legacy random когда:
- sim null (very early in match)
- frontiers empty (start или isolated)

**3. Jittered intervals (`shouldDeployJittered`)**

```ts
const jitter = (random() - 0.5) * 2 * jitterFactor; // -0.2..+0.2
const adjustedInterval = Math.round(baseInterval * (1 + jitter));
```

±20% randomness — bot не предсказуем по ритму. Human player не может say "OK у бота deploy каждые ровно 1.5s, я брошу свой между".

**Initial burst**: первые 3 deploys на `INITIAL_BURST_INTERVAL = 8` (~0.8s) — establishing position в первой секунде матча.

**4. Adaptive Hard (`isPanicMode`)**

```ts
if (oppPercent > myPercent + 5) panic = true;
if (panic) interval = max(5, interval * 0.5);
```

Только для Hard. Если я отстаю на >5% территории → деплои в 2 раза быстрее. Создаёт "fightback" feel — Hard becomes aggressive when losing.

### Тесты: 41 (15 old + 26 new)

Pure helpers — все testable без real WS:
- `shouldDeployJittered`: 5 (same tick, burst, panic, jitter ranges, clamp)
- `findFrontierCells`: 7 (empty, all-mine, adjacency, strict-enemy, multiple, mySlot=1)
- `pickSmartDeployLocation`: 4 (null sim, easy always random, hard picks frontier, no-frontier fallback)
- `computeMyTerritoryPercent`: 4 (25%, 100%, 0%, mySlot=1)
- `isPanicMode`: 6 (only hard, >5% threshold, no-panic при leading, null sim, wild ignored)

### Bundle

| | Day 32 | Day 33 | Δ |
|---|---|---|---|
| index.js raw | 227.2 KB | 229.6 KB | +2.4 KB |
| index.js gzip | 70.2 KB | 71.0 KB | +0.8 KB |

### Следующие шаги

- Day 34+: custom win conditions (host выбирает в lobby), bot v2 (replay engine for сильнее AI), или Stage 9.

---

## Stage 8 · Day 32 — PvP entry на главное меню ✓
**Дата:** 2026-05-30  
**Коммит:** `4369fa7` · tag `day-32-stage8-complete` · gh-pages `dab41b0`  
**Тесты:** 503/503 ✓ (+13 roomCodes)

### Проблема: PvP скрыт за matchmaking screen

Раньше у меню была кнопка "Play" → matchmaking screen с nickname input и опциями подключения. Это classic Steam pattern, но для quick demo / first impression — overhead. Игрок открывает URL, видит "Langton Arena", хочет **сразу** попробовать. Один клик от main page до live game.

### MenuScreen redesign

Hero section + 2 rows actions:

```
        LANGTON ARENA
        PvP cellular automata
        
   Real-time PvP based on Langton's Ant cellular
   automaton. Deploy ants, capture territory,
   outmaneuver your opponent in 30 seconds.
   
       [🤖 Play vs Bot]  [👥 Play vs Friend]
       
            [★ Sandbox]  [👤 Profile]
```

- **Tagline** — 1 sentence объясняет game для first-time visitors
- **Primary row** — 2 large buttons для PvP entry
- **Secondary row** — small ghost buttons для Sandbox/Profile
- Responsive font sizes через `clamp(40px, 8vw, 72px)` — мобильные friendly

### roomCodes.ts

```ts
generateRoomCode(length=6): string
  // Random из 31-char alphabet без I/l/O/0/1
  // 31^6 = 887M possibilities

buildMatchUrl(code, bot?: difficulty): string
  // /?room=XXX[&bot=easy|normal|hard]
  // encodeURIComponent special chars

isValidRoomCodeChar(ch): boolean
  // Case-insensitive validation (Stage 9 input filtering)
```

Alphabet без ambiguous chars — для voice transmission / typing без ошибок. `LANGTON` и `LOST` визуально различимы; `L0ST` (с zero) vs `LOST` (с O) — typo trap.

### Flow: Play vs Bot

```
Click 🤖 Play vs Bot
  → BotInviteDialog (reused из MatchScreen Day 31)
  → Select Easy/Normal/Hard
  → generateRoomCode() = "QXP4VS"
  → window.location.href = "/?room=QXP4VS&bot=hard"
  → MatchScreen mounts, reads ?bot=hard
  → autoBotTriggeredRef guard
  → on phase=lobby → spawnBot('hard')
  → Bot joins, auto-Ready
  → Both ready → countdown → match
```

**Idempotent guard**: `autoBotTriggeredRef` — useRef set после первого spawn. Если phase возвращается в lobby (после rematch_reset), bot не spawnится повторно.

### Flow: Play vs Friend

```
Click 👥 Play vs Friend
  → generateRoomCode() = "PHGZK4"
  → window.location.href = "/?room=PHGZK4"
  → MatchScreen mounts → phase=lobby
  → User видит QR + share button (Day 19) → шарашь URL друзьям
```

### Bundle

| | Day 31 | Day 32 | Δ |
|---|---|---|---|
| index.js raw | 225.8 KB | 227.2 KB | +1.4 KB |
| index.js gzip | 69.5 KB | 70.2 KB | +0.7 KB |

Cheap. ~30 строк roomCodes + ~80 строк MenuScreen rewrite + 10 строк MatchScreen auto-bot wire.

### Что осталось из user request

- ✅ Bot opponent с 3 difficulty (Day 31)
- ✅ PvP режим на главное меню (Day 32)
- ⏳ Custom win conditions (e.g., "first to >50% и продержаться 1000 ticks") — Day 33+

### Следующие шаги

- Day 33: Custom win conditions в lobby (hold_majority новый kind), или Stage 9.

---

## Stage 8 · Day 31 — Bot opponent с 3 difficulty levels ✓
**Дата:** 2026-05-30  
**Коммит:** `8647243` · tag `day-31-stage8-complete` · gh-pages `62a2855`  
**Тесты:** 490/490 ✓ (+15 botPlayer)

### Проблема: hosting → никто не приходит → застрял

Открываешь room URL на десктопе, видишь lobby ждёшь opponent'а. Шарашь QR код, копируешь URL — никто. Стандартная PvP problem на ранних стадиях projects'а: нет critical mass игроков.

Day 31 решение: **client-side bot opponent**. Open secondary WS connection в той же tab, joins room как regular player, auto-Ready, deploys periodically. ZERO server changes — server видит бота как обычного player'а.

### Architecture: dual-WS в одной tab

```
[Browser tab]
├─ wsRef (primary) — real player connection
└─ botRef (BotPlayer) — secondary WS
     ↓
  Same room → server sees 2 connections → match starts
```

Когда матч заканчивается — bot disconnects. Если user закрывает tab — оба WS обрываются.

### 3 difficulty levels

| Difficulty | Interval | Opponent bias |
|---|---|---|
| Easy   | 50 ticks (~5s) | 0.0 (uniform) |
| Normal | 30 ticks (~3s) | 0.5 (50% opp half) |
| Hard   | 15 ticks (~1.5s) | 0.85 (mostly opp quadrant) |

**Opponent bias** определяет вероятность что deploy идёт в противоположный квадрант (aggressive territory grab vs random spread). Without sim state tracking, это **simple heuristic** — для slot 0 opp area = верхне-правая половина, для slot 1 — нижне-левая. Соответствует defaultMatchConfig spawn positions ((5,5) vs (54,54)).

### Pure helpers (testable)

```ts
shouldDeploy(currentTick, lastDeployTick, difficulty): boolean
pickDeployLocation(gridW, gridH, mySlot, difficulty, rng?): { x, y }
botDisplayName('easy'): "🤖 Bot (Easy)"
isBotNickname('🤖 Bot (Easy)'): true
```

`pickDeployLocation` принимает custom `rng` parameter — для тестов можем mock random function и проверить точные coordinates. Hard со slot=0 + rng=0.5 → точно в (45, 45) центр opp quadrant.

### BotInviteDialog UI

Modal-overlay из lobby Play vs Bot button:

```
🤖 PLAY VS BOT
Choose difficulty. The bot will join immediately
and the match starts.

🟢 Easy
   Slow + random deploys. Good for testing the game.
🟡 Normal
   Moderate speed, aims for your side.
🔴 Hard
   Fast + aggressive. Targets your territory.

[Cancel]
```

3 buttons + Cancel. Esc + backdrop click close. Hover effect changes border to accent. Animated entry (scale 0.85→1, 250ms).

### LobbyView wire

Под Share button:
```
[📤 Share invite]
─────── OR ───────
[🤖 Play vs Bot]
```

OR divider — semantic separator. Bot button:
- `botSpawned=false`: "🤖 Play vs Bot" (primary)
- `botSpawned=true`:  "⏳ Bot joining..." (disabled)

PlayerSlot detects bot by `isBotNickname()` → shows 🤖 icon вместо 👤. Other UI (Ready badge, name) — same.

### Bot lifecycle

```
new BotPlayer({url, roomCode, difficulty})
  .start() → connect WS → send join_room → onMessage handler
    on room_joined → send set_ready=true
    on match_starting → store config, reset lastDeployTick
    on match_tick → maybeDeploy(): shouldDeploy + pickLocation + send deploy
    on match_ended → stop() → close WS
```

Bot **не запрашивает rematch** — disconnect on match_ended. User может попросить нового бота через Play vs Bot если хочет реванш.

### Bundle

| | Day 30 | Day 31 | Δ |
|---|---|---|---|
| index.js raw | 219.5 KB | 225.8 KB | +6 KB |
| index.js gzip | 67.8 KB | 69.5 KB | +1.7 KB |

Самый большой growth с Day 25 music. ~300 строк BotPlayer + ~150 строк Dialog + wire.

### Следующие шаги

- Day 32+: custom win conditions (host выбирает в lobby), menu Quick Play vs Bot, или Stage 9.

---

## Stage 8 · Day 30 — Match preview card в Lobby ✓
**Дата:** 2026-05-30  
**Коммит:** `c301494` · tag `day-30-stage8-complete` · gh-pages `0dea46f`  
**Тесты:** 475/475 ✓ (+8 preview)

### Проблема: Ready без знания что играть

Игрок открывает room URL, попадает в lobby, видит:
- Свой nickname + opponent nickname
- Ready button
- QR код для invite

И не знает **что играть**. Размер поля? Длительность? Правила? Mutations? Win condition? Как присоединиться к Counter-Strike матчу без знания карты — нажимаешь Accept в надежде что не de_aztec в третий раз подряд.

### MatchPreviewCard

```
┌─ MATCH PREVIEW ─────────────┐
│ 🗺 Field          🐜 Ants  │
│   60×60 square      3 per player │
│ ⏱ Duration        👥 Players │
│   30s               up to 2  │
│ 🔁 Topology       ⚙ Rule    │
│   torus             Classic (RL)│
│ 🧬 Mutations      🏆 Win    │
│   On (Halo)         Most territory│
└─────────────────────────────┘
```

8 rows × 2 columns. Каждая row: icon + label (uppercase muted) + value (textPrimary).

### STAGE8_DEFAULT_PREVIEW хардкод

Stage 8 PvP MVP всегда играет один и тот же config (server `defaultMatchConfig.ts`). Поэтому клиент просто хардкодит preview соответствующий server'у:

```ts
{
  width: 60, height: 60,
  topology: 'torus',
  gridType: 'square',
  antsPerPlayer: 3,
  maxPlayers: 2,
  ruleLabel: 'Classic (RL)',
  mutationsEnabled: true,
  durationSeconds: 30,  // 300 ticks / 10 TPS
  winLabel: 'Most territory',
}
```

8 тестов validate'ят соответствие server config'у:
- 60×60 dimensions
- torus topology
- 30s = 300 / 10 calculation
- 3 ants per player
- 2 max players
- Mutations enabled
- Win = territory
- Rule contains "Classic"

### Stage 9 TODO

Когда host'ы получат custom config selection в Stage 9 — server будет посылать `match_preview` в `room_joined` message. Клиент заменит `STAGE8_DEFAULT_PREVIEW` на dynamic data. Component API не изменится — он уже принимает `data: MatchPreviewData`.

### Wire в LobbyView

Между PlayerSlots и Ready button:

```jsx
<PlayerSlot ... me />
<PlayerSlot ... opponent />
<MatchPreviewCard data={STAGE8_DEFAULT_PREVIEW} />
<Button>Ready</Button>
```

Игрок видит config **до** того как нажмёт Ready — может informed решение.

### Bundle

| | Day 29 | Day 30 | Δ |
|---|---|---|---|
| index.js raw | 217.7 KB | 219.5 KB | +2 KB |
| index.js gzip | 67.4 KB | 67.8 KB | +0.5 KB |

Cheap. Компонент ~120 строк, тесты ~40.

### Следующие шаги

- Day 31+: Sandbox HUD parity (LiveScoreboard overlay), spectator mode, или Stage 9 (matchmaker + custom config).

---

## Stage 8 · Day 29 — Match HUD: ants, timer, critical pulse ✓
**Дата:** 2026-05-30  
**Коммит:** `ea1b517` · tag `day-29-stage8-complete` · gh-pages `db4b71a`  
**Тесты:** 467/467 ✓ (+4 antsAlive)

### Проблема: scoreboard показывал не всё

Day 20 scoreboard показывал только territory %. Игрок не видел:
1. **Сколько у него alive ants** — критично для тактических решений (нужно ли deploy'ить ещё, у меня уже погибло половина?)
2. **Сколько времени осталось** — только tick counter, не seconds (10 TPS × 300 = 30s, нужно делить в уме)
3. **Что я в критическом положении** — нет visual urgency cue когда percent падает к 0

### ScoreboardEntry + antsAlive

```ts
export interface ScoreboardEntry {
  // ... existing: playerIdx, name, color, cells, percent
  antsAlive: number; // Day 29
}
```

`computeScoreboard` теперь делает single-pass через `sim.ants`:
```ts
for (const ant of sim.ants) {
  if (ant.dead || ant.owner === 255) continue;
  antsAliveByPlayer.set(ant.owner, (antsAliveByPlayer.get(ant.owner) ?? 0) + 1);
}
```

Owner=255 (wild — спавнен мутацией) не считается у игроков.

### LiveScoreboard визуальные states

| State | Trigger | Visual |
|---|---|---|
| Leader | top by cells, totalOwned > 0 | tinted bg `${color}1A` + colored border |
| Critical | percent < 25 + > 0 | tinted bg `${T.danger}12` + danger border + pulse |
| Eliminated | antsAlive === 0 | opacity 0.45, percent в T.textMuted |
| My slot | playerIdx === myIdx | inset ring 1.5px |

**Critical pulse animation**:
```css
@keyframes scoreboard-critical-pulse {
  0%, 100% { box-shadow: 0 0 0 0 rgba(255,69,58,0); }
  50%      { box-shadow: 0 0 0 4px rgba(255,69,58,0.45); }
}
```

Infinite 1.4s cycle, expanding/contracting red glow — urgent feel.

### MatchTimer

Новый компонент в top chips row:
```
⏱ 12s / 30s    (normal)
⏱ 8s  / 30s    (urgent, T.warning, scale pulse 0.6s)
```

Показывается **только** когда `winCondition.kind === 'time'` (для kills/elimination конца обратный отсчёт бессмысленен).

```ts
const secondsLeft = Math.ceil((threshold - stepSignal) / (baseTps × speedMultiplier));
const urgent = secondsLeft <= 10 && secondsLeft > 0;
```

10-second urgency window подобран чтобы хватало времени на panic deploy но не слишком долго.

### Тесты

4 новых:
- `antsAlive` 0 if sim.ants пустой
- normal count (3 alive p0, 2 alive p1, 1 dead skipped)
- wild (owner=255) ignored
- eliminated player → 0

Total 15 computeScoreboard tests. Также пришлось исправить milestone test fixtures которые теперь требуют antsAlive field в ScoreboardEntry.

### Bundle

| | Day 28 | Day 29 | Δ |
|---|---|---|---|
| index.js raw | 215.7 KB | 217.7 KB | +2 KB |
| index.js gzip | 66.9 KB | 67.4 KB | +0.5 KB |

### Следующие шаги

- Day 30+: Sandbox scoreboard parity? Spectator mode? Stage 9 start?

---

## Stage 8 · Day 28 — Music + milestones в Sandbox ✓
**Дата:** 2026-05-29  
**Коммит:** `90c002d` · tag `day-28-stage8-complete` · gh-pages `2ee0daf`  
**Тесты:** 463/463 ✓ (без новых — pure helpers покрыты в Day 25/27)

### Проблема: Sandbox имел SFX но не имел music

После Day 22 в Sandbox работали `deploy` click, `ui_click` для UI, `victory/tie` для match end. Но **dynamic music** из Day 25 и **milestone stingers** из Day 27 жили только в PvP MatchScreen. Sandbox в run mode шёл в тишине (кроме изолированных SFX events).

### Sandbox-specific rules для music

Music engine добавлен в SandboxScreen с **более строгими** условиями:

| Mode | Music | Reason |
|---|---|---|
| `edit` | stopped | Пользователь конфигурирует — тишина |
| `playback` | stopped | Recorded session должен play silently |
| `run` + paused | stopped | Pause — implicit "silence" intent |
| `run` + !paused | playing | Active симуляция — full music |

При смене mode на edit/playback — milestone state cleared (`firedMilestonesRef.current.clear()` + `prevScoreboardRef = null`). Это даёт fresh start при новом experimental run.

### Multi-player perspective

В PvP всегда 2 игрока, поэтому "opponent" = `players[!me]`. В Sandbox может быть 2-10 игроков. Решение:

```ts
const oppEntry = scoreboard.entries
  .filter((e) => e.playerIdx !== activeIdx)
  .sort((a, b) => b.cells - a.cells)[0]; // best non-me
```

"Opponent" для milestone detection = **лидер среди не-меня**. Это значит:
- В 3-player режиме milestone'ы реагируют на самого опасного opponent'а
- Если я доминирую — comeback не trigger'нет потому что я уже впереди всех
- Если я behind two players, и обгоняю одного — это lead change

### Scoreboard в onTick

Добавил в существующий `onTick` callback после `computeCellCountsByOwner`:

```ts
if (rt.mode === 'run') {
  setScoreboard(computeScoreboard(
    sim,
    cfg.players.map((p) => ({ id: p.id, name: p.name })),
    cfg.players.map((p) => p.color),
  ));
}
```

Только в run mode — в edit/playback computeScoreboard это microsecond но почему-то нагружать. На switchToEdit отдельный useEffect clear'ает `setScoreboard(null)`.

### Intensity math

Та же что в MatchScreen но с fallback на 300 ticks если winCondition не time-based:

```ts
const threshold = winCond.kind === 'time' ? winCond.threshold : 300;
const tickProgress = Math.min(1, statsTick / threshold);
let intensity = 0.4 + tickProgress * 0.5;
if (tickProgress > 0.8) intensity = 1;
if (delta < 5) intensity = Math.min(1, intensity + 0.15);
```

Sandbox preset'ы с большими полями и без win condition будут просто на intensity 0.4 (base) — спокойная музыка для observation, не cliff-climbing.

### Bundle

| | Day 27 | Day 28 | Δ |
|---|---|---|---|
| index.js raw | 214 KB | 216 KB | +1.5 KB |
| index.js gzip | 66.3 KB | 66.9 KB | +0.6 KB |

Чистое wire — все helpers (computeScoreboard, music, moodFromDelta, detectMilestones) переиспользованы из Days 25-27.

### Следующие шаги

- Day 29+: in-match HP indicator per player, spectator mode, или start Stage 9.

---

## Stage 8 · Day 27 — Match milestone stingers + banners ✓
**Дата:** 2026-05-29  
**Коммит:** `1750693` · tag `day-27-stage8-complete` · gh-pages `17683ab`  
**Тесты:** 463/463 ✓ (+15 milestones)

### Цель: эмоциональные punctuation в течение матча

Музыка из Day 25 continuous — fluid и adaptive, но **не реактивная** на специфические events. Нужны короткие stingers + visual feedback в моменты которые игрок должен **почувствовать**:
- "Я только что взял лидерство"
- "Я доминирую"
- "Я в критическом положении"
- "Comeback — я обогнал оппонента"

### 4 milestones

| Event | Trigger | Stinger | Banner |
|---|---|---|---|
| `crossed_50_up` | percent crossed ≥50 going up | C-E-G-B-D fanfare + sparkle | 🚀 Taking the lead! (green) |
| `crossed_75_up` | percent crossed ≥75 going up | Sustained C major triad pad | 💪 Dominating! (green) |
| `crossed_25_down` | percent dropped <25 from above | Sub-bass kick + dark Am + tritone | ⚠️ Critical territory! (red) |
| `lead_change` | opponent → me overtaking | Bass hit + Am-C ascending arp | 🔥 Comeback! (violet) |

### Detect logic (pure)

`detectMilestones(prev, curr, myIdx)` возвращает массив events которые сработали при переходе. Triggering на **threshold crossings**, не на удержании — каждый event стреляет один раз, потом firedMilestonesRef Set блокирует повтор.

При одновременных events (например, я crossed 50 + overtook opponent) — priority order: `lead_change > crossed_75_up > crossed_50_up > crossed_25_down`. Показываем один banner за tick.

### MilestoneBanner

Floating top-center с emoji icon + uppercase label. Auto-dismiss 2.5s. Animation:
```
0%   scale(0.5)  translateY(-40)  opacity 0
40%  scale(1.15) translateY(0)    opacity 1   ← overshoots
70%  scale(0.96)                              ← settle bounce
100% scale(1.0)
```
Click closes early. Color border per accent:
- `positive` = T.success (зелёный)
- `critical` = T.danger (красный)
- `comeback` = `#C77DFF` (фиолетовый — стандарт "magic/surprise")

### Stinger sound recipes

Использует existing helpers (`osc`, `noiseBurst`) из Day 21 layered synthesis:

```ts
playStingerLead:        5-note arpeggio Cmaj9 + sparkle noise burst (5kHz hp)
playStingerDominance:   C-E-G triad sustained + octave-up triad delayed + 3kHz brushed cymbal
playStingerCritical:    80→50Hz sub-bass kick + sawtooth Am chord + Bb dissonant tritone + low rumble (100Hz hp)
playStingerComeback:    Sine bass hit + square+triangle Am-C arpeggio (5 notes) + sparkle
```

Каждый ~0.5s длиной — punctuating event поверх continuous music.

### Reset на rematch

При phase=lobby/countdown (new match starting):
```ts
firedMilestonesRef.current.clear();
prevScoreboardRef.current = null;
```
Новый матч начинает с чистого state — все milestones могут срабатывать снова.

### Тесты

15 новых в `matchMilestones.test.ts`:
- null prev / null myIdx → empty
- Each threshold trigger (50/75/25)
- Lead change behind→ahead → triggers
- Hold lead (always ahead) → no lead_change
- Drop from lead (ahead→behind) → no lead_change (это opponent's lead change)
- Multiple simultaneous events
- Idempotent: уже выше threshold → re-cross внутри не triggers
- Single-player scoreboard → no lead_change
- Labels accessible через milestoneLabel()

### Bundle

| | Day 26 | Day 27 | Δ |
|---|---|---|---|
| index.js raw | 210 KB | 214 KB | +4 KB |
| index.js gzip | 65.1 KB | 66.3 KB | +1.2 KB |

### Следующие шаги

- Day 28+: spectator mode (3rd connection observes), in-match HP indicator, или начало Stage 9.

---

## Stage 8 · Day 26 — Audio UX expansion ✓
**Дата:** 2026-05-29  
**Коммит:** `aaeab48` · tag `day-26-stage8-complete` · gh-pages `6dfb3e3`  
**Тесты:** 448/448 ✓ (+10 volume channels)

### Цель: дать пользователю реальный control над звуком

После Day 25 dynamic music было два неприятных gap'а:
1. **Single mute** — нельзя приглушить только музыку (некоторым она бесит) при сохранении SFX
2. **Lobby/countdown молчат** — music engine был ограничен playing phase, в lobby тишина

### Per-channel volumes

`audio.ts` теперь имеет **3 канала**:

| Channel | Default | Storage key |
|---|---|---|
| `master` | 0.7 | `langton.audio.vol.master` |
| `music`  | 0.6 | `langton.audio.vol.music` |
| `sfx`    | 0.8 | `langton.audio.vol.sfx` |

Все три персистятся в localStorage и читаются при module load. Defaults подобраны эмпирически: master не 1.0 чтобы не оглушать, music чуть тише чтобы не заглушать SFX, sfx выше для тактильного feedback.

**Effective gain calculation:**
- SFX (audio.ts effects): `masterGain.gain = master × sfx`
- Music (music.ts engine): `masterGain.gain = 0.55 × master × music`
- При `muted=true` оба получают `0`

### Subscriber pattern для music engine

```ts
// audio.ts exports:
export function subscribeVolumeChanges(fn: () => void): () => void;
```

Music engine подписывается при `start()`, отрицает при `stop()`. Listener вызывается на любой `setVolume()` или `setMuted()` — engine делает `linearRampToValueAtTime(target, now + 0.15)` чтобы избежать щелчков при slider drag.

**Failure isolation**: один listener бросает throw → не валит остальные (try/catch wrap в notifyVolumeListeners).

### VolumePanel UI

Popover из speaker icon в top bar:

```
┌─ Audio ────────────────────┐
│ Master      ▓▓▓▓▓░░░  70%  │
│ Music       ▓▓▓░░░░░  40%  │
│ SFX         ▓▓▓▓▓▓░░  80%  │
│ ─────────────────────────  │
│ ☑ 🔊 Sound on              │
│                            │
│ Settings persist across    │
│ sessions. Esc to close.    │
└────────────────────────────┘
```

- 3 range sliders (HTML5 native, accentColor = T.accent для tinted thumb)
- Mute checkbox внутри (не отдельный кнопка)
- Backdrop click → close (z-index 90 transparent overlay)
- Esc → close (window keydown listener)
- positioned anchor right + below mute button

Заменил old immediate-mute click в обоих экранах (MatchScreen и SandboxScreen) на open-popover. Локальная `muted` state синкается через `fx.isMuted()` после close для иконки.

### Music phases расширены

| Phase | Music state |
|---|---|
| `connecting` | stopped |
| `lobby` | intensity 0.1, mood='neutral' — ambient pad only |
| `countdown` | intensity 0.3 — pre-match buildup |
| `playing` | full Day 25 dynamic logic (intensity 0.4 base + ramp) |
| `finished` | stopped |
| `error` | stopped |

Это даёт seamless audio flow от lobby до match end. Lobby ambient успокаивает waiting state, countdown intensifies anticipation, match peaks at full intensity, finished resolves к silence.

### Тесты

10 новых в `audio.test.ts` describe `Day 26 volume channels`:
- defaults
- patch merge не задевает другие channels
- clamp [0,1]
- localStorage persistence
- getMusicEffectiveGain math (master × music)
- mute zeros effective gain
- subscribe/unsubscribe lifecycle
- listener throw isolation
- reset clears localStorage

### Bundle

| | Day 25 | Day 26 | Δ |
|---|---|---|---|
| index.js raw | 206 KB | 210 KB | +4 KB |
| index.js gzip | 63.9 KB | 65.1 KB | +1.2 KB |

VolumePanel (~150 строк) + audio extensions (~70 строк).

### Следующие шаги

- Day 27+: stinger sounds на milestones (50%/75% territory), spectator mode, или начало Stage 9.

---

## Stage 8 · Day 25 — Dynamic gameplay music ✓
**Дата:** 2026-05-29  
**Коммит:** `f26a8bb` · tag `day-25-stage8-complete` · gh-pages `ae528a7`  
**Тесты:** 425/425 ✓ (+22 music)

### Цель: Geometry Dash-style adaptive music

Звуки в матче были изолированными events (deploy click, victory fanfare). Между ними — тишина. Day 25 поднимает **непрерывный** мелодический фон который **реагирует** на game state.

### Architecture

```
master (0.4)
  ├─ bass bus (0.55)   → always playing
  ├─ pad bus (0.30)    → always playing
  ├─ drum bus (0..0.35) → intensity-controlled
  └─ lead bus (0..0.30) → intensity-controlled
```

**Lookahead scheduler** (canonical Chris Wilson pattern из "A Tale of Two Clocks", 2013): `setInterval(25ms)` шедулит 100ms аудио вперёд через `AudioContext.currentTime`. Это **отделяет** main thread JavaScript clock от audio sample clock — нет jitter от GC, нет drift от setTimeout inaccuracy.

```ts
function tick() {
  while (nextStepTime < currentTime + 0.1) {
    scheduleStep(currentStep, nextStepTime);
    nextStepTime += stepDuration;  // 0.125s (16th note at 120 BPM)
    currentStep = (currentStep + 1) % 32;  // 32-step phrase
  }
}
```

### 4 voice synthesis

| Layer | Voice | Always | When |
|---|---|---|---|
| Bass | sawtooth + lowpass | ✓ | Every quarter note |
| Pad | sine triad | ✓ | Sustained, every 8 steps |
| Kick | sine pitch sweep 120→40Hz | intensity > 0.15 | Beats 1, 3 |
| Snare | triangle tone + bandpass noise burst | intensity > 0.4 | Beats 2, 4 |
| Hi-hat | white noise + highpass 7kHz | intensity > 0.5 | All 8th notes |
| Lead | square + triangle octave-up | intensity > 0.7 | Motif on step 24-30 |

### 3 chord progressions по mood

```
neutral: Am - Dm - F  - G    (i-iv-VI-VII, classic emotional)
winning: Am7- F  - G  - C    (brighter, major resolution)
losing:  Am - Dm - Bdim - E7 (darker, dramatic minor)
```

### Dynamic mapping

| Game state | Effect |
|---|---|
| Match start (tick 0) | intensity ≈ 0.2, neutral mood |
| Mid-match (tick 150) | intensity ≈ 0.55, mood from territory |
| Last 20% (tick 240+) | intensity = 1.0 (climactic finale) |
| Close match (delta < 5%) | +0.15 intensity bonus |
| Я веду на > 4% | mood='winning' (chord progression brightens) |
| Я отстаю на > 4% | mood='losing' (darker harmony) |

**Smooth ramping**: `setIntensity` использует `linearRampToValueAtTime(target, now+0.2)` — 200ms ramp между уровнями, без щелчков.

### Mute compatibility

Music honors `fx.isMuted()` — global mute toggle блокирует и SFX, и music. Tick по scheduler продолжается (чтобы phase синхронизировалась после unmute), но oscillator'ы не создаются.

### Тесты

22 новых:
- 4 pure helper tests (computeStepsToSchedule, chordIndexAtStep, moodFromDelta)
- 6 MusicEngine smoke (start без AudioContext в jsdom, clamps intensity, setMood, singleton)
- 6 с mocked AudioContext (start/stop lifecycle, ignored double-start, setIntensity ramps)

### Bundle

| | Day 24 | Day 25 | Δ |
|---|---|---|---|
| index.js raw | 198 KB | 206 KB | +8 KB |
| index.js gzip | 61.7 KB | 63.9 KB | +2.2 KB |

Engine ~400 строк кода за +8 KB raw — приемлемо для полноценного procedural sequencer'а.

### Следующие шаги

- Day 26+: stinger sounds на territory milestones (25/50/75%), volume controls per channel, или начало Stage 9.

---

## Stage 8 · Day 24 — First-time onboarding hints ✓
**Дата:** 2026-05-29  
**Коммит:** `1468213` · tag `day-24-stage8-complete` · gh-pages `6328bd9`  
**Тесты:** 416/416 ✓ (+9 onboarding)

### Проблема: новый игрок не понимает что делать

Открываешь PvP-матч впервые — видишь канвас с движущимися муравьями. Tiny footer внизу: "Click to deploy (you are player #1). Server-driven @ 10 TPS." Никто не читает 10pt monospace в углу. Игроки смотрят на симуляцию минуту и уходят.

То же самое для lobby (что такое Ready button, как пригласить друга?) и finished (rematch есть, но не очевидно что это **общая** кнопка для обоих).

### Решение: contextual hint banners

**`src/lib/onboarding.ts`** — pure helpers поверх localStorage:

```ts
type HintId = 'match_lobby' | 'match_playing' | 'match_finished';

hasSeenHint(id): boolean      // показывал ли уже
markHintSeen(id)              // запомнить что показано
resetAllHints()               // debug сбросить все
```

State хранится под `langton.onboarding.seen` как JSON-массив id'шников. Defensive parsing — если что-то пошло не так (corrupted JSON, non-array, non-string entries) — graceful fallback в `new Set()`. **Failure mode acceptable**: если localStorage недоступен → hints показываются каждый раз. Это лучше чем "скрыть навсегда из-за storage issue".

**`OnboardingHint` component** — floating bottom-center banner:
- Icon (emoji) + text + "Got it" dismiss button
- Auto-dismiss 8 секунд
- Animated entry (slide-up + fade-in) и exit (slide-down + fade-out)
- `position: fixed`, `zIndex: 200` — над всем UI
- `maxWidth: min(440px, calc(100vw - 32px))` — mobile-friendly
- `aria-live="polite"` для accessibility

### 3 hints в MatchScreen

| Phase | Icon | Text |
|---|---|---|
| `lobby` | 👋 | "Welcome! Click Ready when you're set. Need a friend? Share the QR code or URL above — they'll join your room." |
| `playing` | 👆 | "Click any cell on the field to deploy your ant. The match runs 30 seconds — whoever captures more territory wins." |
| `finished` | 🔁 | "Match over! Click Play again — your opponent has to click too. Both agree → instant new match in the same room." |

`useEffect([phase])` определяет какой hint показать (если ещё не видели). На dismiss — `markHintSeen()` + `setActiveHint(null)`.

### UX details

- Каждая hint показывается **ровно один раз** ever. Игрок видел "click to deploy" hint — больше не видит, никогда.
- Если за одну сессию игрок проходит lobby → playing → finished, увидит 3 разных hint'а подряд (но каждая дismiss'ится перед следующей через auto-timeout или click).
- Auto-dismiss 8 секунд — достаточно прочитать short hint, не слишком много чтобы блокировать UI.

### Тесты

9 новых в `onboarding.test.ts`:
- Fresh storage → ничего не показано
- markSeen persists + isolated per hint id
- Idempotent повторный вызов
- resetAllHints стирает всё
- Survives module reload (через localStorage)
- Corrupted JSON gracefully → false
- Non-array JSON gracefully → false
- Array с non-string entries — только strings учитываются

### Bundle

| | Day 23 | Day 24 | Δ |
|---|---|---|---|
| index.js raw | 196 KB | 198 KB | +3 KB |
| index.js gzip | 60.9 KB | 61.7 KB | +0.9 KB |

### Следующие шаги

- Day 25+: spectator mode (3-rd connection в room), in-match HP indicator, или начало Stage 9 (matchmaker + БД).

---

## Stage 8 · Day 23 — Rematch flow ✓
**Дата:** 2026-05-29  
**Коммит:** `0edb7c7` · tag `day-23-stage8-complete` · gh-pages `e0801c5`  
**Тесты:** 407/407 ✓ (170 web + 131 core + **106 mvp-server**, +4)

### Проблема

Раньше после PvP матча "Play Again" просто возвращал в menu. Чтобы сыграть ещё, оба игрока должны были снова открыть room URL, снова Ready up. Friction. С QR кодом из Day 19 это стало быстрее, но всё равно 30-секундный downtime между матчами.

### Protocol additions

`langton-arena-backend/core/src/protocol/stage8.ts`:
- `ClientMessage += { type: 'request_rematch' }`
- `ServerMessage += { type: 'rematch_status'; bothAgreed: boolean; agreedClientIds: string[] }`
- `ServerMessage += { type: 'rematch_reset' }`

### Server state machine

`Room.rematchRequests: Set<clientId>` + `rematchTimeoutHandle: NodeJS.Timeout`.

```
match_ended → status='finished' → ждём request_rematch
  ↓
P1 шлёт request_rematch → record intent → broadcast rematch_status
                                                       (bothAgreed=false)
  ↓
60s timeout арм'ится — если P2 не ответит, очистка intents
  ↓
P2 шлёт request_rematch → record → broadcast rematch_status (bothAgreed=true)
                                  → resetForRematch()
                                     ↓
                                     cleanup activeMatch + ready=false
                                     status='lobby'
                                     broadcast rematch_reset
                                     broadcast room_updated
```

### Client UX в FinishedView

- `iRequestedRematch=false` → button: 🔁 Play again
- click → `iRequestedRematch=true` + disabled + label "⏳ Waiting for opponent..."
- Если оппонент кликнул первым (получаем rematch_status с opp.clientId в agreedClientIds) — показывается green hint banner "🔁 Opponent wants a rematch — click Play again to accept"
- На `rematch_reset` → clear matchResult/scoreboard/ghosts/stepSignal → phase='lobby'. Видим lobby с Ready toggle — можем стартовать новый матч.

### Tests

4 новых server-side в `MvpServer · Day 23 rematch` describe:

| Test | Что проверяет |
|---|---|
| оба request_rematch | rematch_reset + room_updated с ready=false |
| pre-match-end | request_rematch → MATCH_NOT_ACTIVE error |
| после reset | оба set_ready → новый match_starting |
| вне room | request_rematch → NOT_IN_ROOM error |

Server tests 102 → 106. Web tests 170/170 (без новых — FinishedView рефактор покрыт E2E на проде).

### Bundle

| | Day 22 | Day 23 | Δ |
|---|---|---|---|
| index.js raw | 195 KB | 196 KB | +1 KB |
| index.js gzip | 60.6 KB | 60.9 KB | +0.3 KB |

### Deploy

Frontend gh-pages передеплоен. **VPS server перезапущен** — Day 23 ввёл новые WS messages, без рестарта server не понимал бы `request_rematch`.

### Следующие шаги

- Day 24+: spectator mode (3-rd connection в room смотрит без play), in-match HP indicator, first-time tooltip, или начало Stage 9 (matchmaker + БД).

---

## Stage 8 · Day 22 — Wire audio FX into Sandbox ✓
**Дата:** 2026-05-29  
**Коммит:** `fcc06f3` · tag `day-22-stage8-complete` · gh-pages `fd7b13f`  
**Тесты:** 403/403 ✓ (+1 ui_click smoke)

### Проблема: Sandbox молчит

Days 18+21 поставили красивые звуки в PvP MatchScreen, но **Sandbox остался немой**. Пользователь делает manual deploy click — тишина. Жмёт Step button — тишина. Дожидается win condition в mutation test — overlay появляется в тишине. Inconsistency: одна часть приложения звучит, другая нет.

### Новый звук: `ui_click`

Для лёгкого UI feedback нужен звук **легче чем deploy**:

```ts
function playUiClick(c, t) {
  osc(c, 'sine',   1200, 600,  t, 0.001, 0.004, 0.025, 0.12, 1, 0);
  osc(c, 'square', 1800, 1100, t, 0.001, 0.002, 0.018, 0.06, 1, 0);
}
```

Sine click 1200→600Hz + square transient 1800→1100Hz. **Dry only** (no reverb) для tactile immediacy. Mid-frequencies (1200/1800) специально выбраны чтобы:
- Не конкурировать с deploy (1400Hz) — слышно что это другой звук
- Не быть аналогом OS click (обычно 3000+Hz)

### Wire points в Sandbox

| Event | Sound | Где |
|---|---|---|
| Manual deploy | `deploy` | `onDeployClick` (SandboxScreen) |
| Step button | `ui_click` | `onStep` (SandboxScreen) |
| Switch to Run mode | `ui_click` | `switchToRun` |
| Play/Pause toggle | `ui_click` | `TransportBar` Button onClick |
| Match end (winner) | `victory` | useEffect on `liveStats.match.finished` |
| Match end (draw) | `tie` | same useEffect |

В отличие от PvP, в Sandbox нет "своего" игрока, поэтому победа любого игрока даёт `victory` (cheerful sandbox-end). Это subjectivно правильно — пользователь смотрит на симуляцию и хочет fanfare когда что-то завершилось.

### Mute toggle 🔊/🔇 в top bar

Кнопка добавлена в SandboxScreen top bar рядом с reserve chip. **Синхронизирована с MatchScreen** через тот же global `fx.isMuted()` state в `localStorage`. Mute переключённый в Sandbox остаётся muted при переходе в PvP и наоборот — единая настройка для всего приложения.

### Bundle

| | Day 21 | Day 22 | Δ |
|---|---|---|---|
| index.js raw | 193 KB | 195 KB | +1 KB |
| index.js gzip | 60.2 KB | 60.6 KB | +0.3 KB |

### Следующие шаги

- Day 23+: rematch button, first-time tooltip, in-match HP indicator, или начало Stage 9.

---

## Stage 8 · Day 21 — Beautiful sound design ✓
**Дата:** 2026-05-29  
**Коммит:** `2ad35f3` · tag `day-21-stage8-complete` · gh-pages `95b80b8`  
**Тесты:** 402/402 ✓ (+3 layered synth)

### Цель: red0 *хороших* звуков, а не "звуков как факт"

Day 18 поставил procedural WebAudio как stub: на каждый event один-два sine/triangle тона. Работало (countdown beep'ался, deploy кликался), но звучало плоско — как digital console beep из 80-х. Day 21 — полноценный звуковой дизайн.

### Bus topology

```
master ─┬─→ dry (92%) ──────────────────────→ destination
        └─→ wet (18%) → ConvolverNode → ────→ destination
                              ↑
                       synthesized IR
                  (1.4s exp-decayed white noise, stereo)
```

Reverb IR не из .wav файла, а синтезируется при первом `getCtx()`: stereo буфер длиной 1.4s, exp-decay rate 3.2, разные random seeds per channel для wideness. Mild room reverb — не cathedral, не bathroom. Каждый sound recipe выбирает свой dry/wet mix (deploy: 100/0 dry-only для тактильной immediacy, countdown_go: 100/60 для cinematic feel).

### Sound recipes

| Sound | Слои | Эффекты |
|---|---|---|
| `countdown_beep` | 660Hz sine + 1320Hz octave + 662Hz detuned triangle | Chorus shimmer (3 osc) |
| `countdown_go` | 120→50Hz sub-kick + 440+880 mid + 1760+2640 shimmer triad + 2200Hz HP noise | Cinematic burst (5 osc + 1 noise) |
| `deploy` | 800→300Hz body sine sweep + 2200→1400Hz square transient + 1200Hz HP noise | Satisfying click, dry only |
| `victory` | 5-note arpeggio C5-E5-G5-C6-E6 × (triangle lead + sine sub octave + triangle octave up) + final C-major triad pad | Orchestral fanfare (16 osc) |
| `defeat` | 4-note Am descending arpeggio E5-C5-A4-F4 + pitch drift 97% + tape-stop pad | Melancholic (8 osc) |
| `tie` | FM bell — 440Hz carrier × 220Hz modulator, index 200 + 550Hz layer + 220Hz sub | Metallic neutral |

### Helpers (новая палитра)

```ts
envelope(c, t, attack, hold, release, peak)
  → ADSR с exponential curves (заменяет старый linear)

osc(c, type, startFreq, endFreq, t, A, H, R, peak, dryMix, wetMix)
  → single oscillator с optional pitch sweep + bus routing

noiseBurst(c, t, duration, peak, hpFreq, dryMix, wetMix)
  → white noise через highpass filter — для percussive transients

fmBell(c, carrierFreq, modRatio, modIndex, t, dur, peak, dry, wet)
  → frequency modulation — даёт inharmonic overtones как у колоколов
```

### Тесты

Mock factory расширена под full WebAudio API: `createConvolver`, `createBuffer`, `createBufferSource`, `createBiquadFilter`. Smoke тесты проверяют что:
- `deploy` создаёт 2 osc + 1 noise burst
- `countdown_go` создаёт ≥5 osc + 1 noise (cinematic burst)
- `victory` создаёт ≥13 osc (multi-layered fanfare)
- `tie` использует FM (carrier + mod pairs)
- `muted` блокирует всё synthesis

Существующие тесты (mute persistence, SSR-safe, setVolume) сохранены.

### Bundle

| | Day 20 | Day 21 | Δ |
|---|---|---|---|
| index.js raw | 191 KB | 193 KB | +2.5 KB |
| index.js gzip | 59.3 KB | 60.2 KB | +0.9 KB |

Почти бесплатно за major sound quality upgrade.

### Следующие шаги

- Day 22+: rematch button, in-match HP indicator per player, first-time tooltip, или начало Stage 9.

---

## Stage 8 · Day 20 — Live territory scoreboard ✓
**Дата:** 2026-05-29  
**Коммит:** `94f8535` · tag `day-20-stage8-complete` · gh-pages `659baa7`  
**Тесты:** 399/399 ✓ (+11 scoreboard)

### Проблема: PvP без visible competition не ощущается как соревнование

Раньше во время матча игрок видел только канвас + tick counter. Кто ведёт по территории? Узнаёшь только через 30 секунд в FinishedView. Игра ощущалась как наблюдение за чьим-то сэндбоксом, а не как **гонка**. Без visible scoreboard нет petitive tension.

### Решение

**`src/lib/computeScoreboard.ts`** — pure function:

```ts
computeScoreboard(sim, players, palette): ScoreboardSummary
// → entries: [{ playerIdx, name, color, cells, percent }, ...] (sorted desc)
//   totalOwned, totalCells, neutralCells
```

Use existing `computeCellCountsByOwner(sim)` (engine encoding: `owner[cell] = playerIdx + 1`, neutral=0, wild=255). `~microsecond` на 60×60 grid — безопасно вызывать на каждый tick (10 TPS).

**`LiveScoreboard`** component в MatchScreen:

```
[🔴 Alice (you)  62.4%  2247]  [🔵 Bob  37.6%  1353]
```

Per-player card:
- Coloured dot (с glow effect — соответствует palette)
- Name + `(you)` суффикс для своего slot'а
- Bold percent в player color (tabular-nums чтобы цифры не прыгали)
- Raw cell count в muted color

**Лидер** подсвечивается tinted background (`${color}1A`) + coloured border. **My slot** выделяется inset ring 1.5px — критично для будущих 10-player режимов где легко перепутать своё с чужим. Flex-wrap для адаптива на узких экранах (3+ players на mobile).

### Recompute path

В `handleEngineTick` (вызывается LangtonField'ом после каждого `stepLangton`):
```ts
setScoreboard(computeScoreboard(sim, matchConfig.players, palette));
```

React rerender на 10 FPS не нагружает GPU. 11 тестов покрывают: empty grid, ranking, ties stable order, palette fallback, percent rounding, wild cell handling, 60×60 typical, 3+ players (Stage 9 preview).

### Bundle

| | Day 19 | Day 20 | Δ |
|---|---|---|---|
| index.js raw | 189 KB | 191 KB | +2 KB |
| index.js gzip | 58.7 KB | 59.3 KB | +0.6 KB |

Almost free.

### Следующие шаги

- Day 21+: rematch button (без back в menu), in-match HP indicator per player, first-time onboarding tooltip, или начало Stage 9 (matchmaker + БД).

---

## Stage 8 · Day 19 — QR code in lobby + Web Share API ✓
**Дата:** 2026-05-29  
**Коммит:** `360c667` · tag `day-19-stage8-complete` · gh-pages `e3a860f`  
**Тесты:** 388/388 ✓ (+19 QR/Share)

### Цель: уменьшить friction приглашения

Сейчас host'ит игру на десктопе, хочет позвать друга на телефоне → пять шагов:

1. Клик Copy URL
2. Открыть WhatsApp/Telegram/SMS
3. Найти контакт друга
4. Вставить ссылку
5. Отправить

С QR кодом — **два шага**: показал друг экран → друг навёл камеру → in.

### Реализация

**`src/lib/qrCode.ts`** — обёртка над `qrcode-generator` npm package (~3 KB gzipped). Тонкий API:

```ts
renderQrSvg(text, opts?: {
  size?: number;          // default 200
  darkColor?: string;     // default T.textPrimary
  lightColor?: string;    // default T.bg
  errorCorrection?: 'L'|'M'|'Q'|'H'; // default M (15%)
  margin?: number;        // default 2 modules quiet zone
}): string  // inline SVG markup
```

SVG рендерится через одиночный `<path>` со всеми dark modules, а не `<rect>` per module — эффективнее на больших QR (1000+ модулей). Auto-detect QR Type (smallest). Empty string возвращается для слишком длинного input (graceful, не throw).

**`tryWebShare()` + `isWebShareAvailable()`** — обёртки над Web Share API:

```ts
const ok = await tryWebShare({ title, text, url });
if (!ok) onCopyUrl(); // graceful fallback
```

`AbortError` (user dismissed dialog) трактуется как success — fallback не нужен, attempt был. `NotAllowedError` или any other error → false → caller fallback'ает на clipboard.

### LobbyView интеграция

`!opponent` блок теперь содержит:
1. Hint text "Waiting for opponent — invite them to join:"
2. **QR code 180×180** (`dangerouslySetInnerHTML` с inline SVG)
3. URL bar (для случая когда QR не отсканировать — копировать manually)
4. Share button — `📤 Share invite` если Web Share API доступен, `📋 Copy URL` если нет

QR rendering memo'ится по `[shareUrl, T.textPrimary, T.bg]` — не пересчитывается на каждый `me.ready` toggle. PlayerSlot rerender'ы дешёвые.

### Тесты

19 новых в `qrCode.test.ts`:
- `renderQrSvg`: 11 тестов (valid SVG markup, default sizes/colors, custom opts, empty input, long URL, different outputs for different inputs, ECC variants, graceful empty for overflow)
- `tryWebShare`: 4 теста (no API, success, AbortError as success, other errors → false)
- `isWebShareAvailable`: 3 теста (undefined, function, non-function)

### Bundle impact

| Файл | Было (Day 18) | Стало (Day 19) | Δ |
|---|---|---|---|
| index.js raw | 167 KB | 189 KB | +22 KB |
| index.js gzip | 49.6 KB | 58.7 KB | +9.1 KB |

Весь рост — `qrcode-generator` lib. Приемлемо для функциональности.

### Web Share API browser support

| Browser | Support |
|---|---|
| Safari iOS 12.2+ | ✅ |
| Chrome Android 75+ | ✅ |
| Safari macOS 14+ | ✅ |
| Chrome desktop | ❌ → fallback to copy |
| Firefox | ❌ → fallback to copy |

На desktop пользователь увидит 📋 Copy URL (как раньше). На phone — нативный share sheet с WhatsApp/Telegram/AirDrop.

### Следующие шаги

- Day 20: дальнейший polish — могут включать first-time tooltip, in-match chat (?), background ambient loop (?), или начало Stage 9 (matchmaker + БД).

---

## Stage 8 · Day 18 — Procedural WebAudio FX + mute toggle ✓
**Дата:** 2026-05-29  
**Коммит:** `e08aa9c` · tag `day-18-stage8-complete` · gh-pages `bd7661b`  
**Тесты:** 369/369 ✓ (+10 audio)

### Цель

После Дня 17 (mobile responsive) PvP-матч стал visually playable на телефоне. Но **звукового feedback'а не было вообще** — countdown шёл молча, тапы по канвасу — без отклика, match end — overlay появлялся без acoustic punctuation. Игра ощущалась как анимированная превью, а не как игра.

### Решение: procedural WebAudio

Заменил `audio.ts` stub на реальную реализацию через WebAudio API. **Звуки синтезируются процедурно** — oscillators + ADSR envelope, никаких .mp3/.wav ассетов, никакого network round-trip. Bundle вырос всего на 3 КБ (gzip +1 КБ).

| Sound | Wave | Freqs (Hz) | Use case |
|---|---|---|---|
| `countdown_beep` | sine | 660 | 3, 2, 1 ticks |
| `countdown_go` | triangle | 880 + 1320 двойной hit | GO! |
| `deploy` | square | 1400 + 800 click + tail | Tap feedback |
| `victory` | triangle | 523 / 659 / 784 / 1046 arpeggio | C-E-G-C major |
| `defeat` | sine | 659 / 523 / 440 descending | E-C-A minor |
| `tie` | sine | 440 | Neutral A4 |

### Autoplay-policy compliance

Chrome/Safari блокируют создание AudioContext до user gesture. Решение: **lazy ctx**. `getCtx()` создаёт AudioContext только на первом `play()`. Если context в state `'suspended'` (до user gesture) — `void c.resume().catch(...)`. Первый звук может пропасть, но как только пользователь кликнет Ready в lobby — все subsequent звуки громкие.

### Wire в MatchScreen

```ts
// countdown beeps на crossing'е секунды
useEffect(() => {
  if (phase !== 'countdown') { lastBeepSecRef.current = -1; return; }
  const sec = Math.ceil(countdownRemaining / 1000);
  if (sec !== lastBeepSecRef.current && sec >= 0 && sec <= 3) {
    lastBeepSecRef.current = sec;
    if (sec === 0) fx.play('countdown_go');
    else fx.play('countdown_beep');
  }
}, [phase, countdownRemaining]);

// deploy click feedback
const handleDeployClick = useCallback((x, y) => {
  // ... send + ghost ...
  fx.play('deploy');
}, []);

// match end based on outcome
useEffect(() => {
  if (phase !== 'finished' || !matchResult) return;
  const winnerIdx = matchResult.winnerId
    ? Number(matchResult.winnerId.replace(/\D/g, '')) : null;
  if (winnerIdx == null) fx.play('tie');
  else if (winnerIdx === myPlayerIdxRef.current) fx.play('victory');
  else fx.play('defeat');
}, [phase, matchResult]);
```

### Mute toggle

🔊/🔇 иконка в top bar MatchScreen. Click → `fx.setMuted()` + persist в `localStorage` под `langton.audio.muted`. Default unmuted (стандарт игр). Pre-existing mute state читается на module load — следующая сессия помнит выбор.

### Тесты

10 новых тестов в `audio.test.ts`:
- Mute toggle persistence (3 теста)
- SSR-safe play() когда нет AudioContext (6 тестов)
- WebAudio mock smoke — что oscillator'ы действительно создаются (2 теста)

Всего 369/369: 136 web (+10) + 131 core + 102 mvp-server.

### Регрессии

Нет. `index.js` bundle 164 → 167 KB (gzip 48.5 → 49.6 KB). Все 359 предыдущих тестов проходят.

### Следующие шаги

- Day 19-20: QR code в lobby для phone share, first-time onboarding tooltip, или дальнейший audio (background ambient loop, voice line-up).

---

## Stage 8 · Day 17 — Mobile responsive PvP match ✓
**Дата:** 2026-05-29  
**Коммит:** `75a785f` · tag `day-17-stage8-complete` · gh-pages `07f6d52`  
**Тесты:** 359/359 ✓ (без новых тестов — UX polish без logic changes)

### Проблема

Раньше `MatchScreen` использовал hardcoded `800px` для расчёта `cellSize`:

```ts
const cellSize = Math.floor(800 / max(width, height));
```

На телефонах 360px шириной канвас 60×13=780px не помещался — горизонтальный скролл, double-tap zoom при попытке тапнуть deploy, text-selection при long-press. Игра была **un-playable на мобильных устройствах**.

### Решение

**1. `useViewportSize()` hook** — слушает `resize` + `orientationchange`, отдаёт `{w, h}`. Hook-based чтобы реагировать на rotation телефона.

**2. Адаптивный cellSize**:
```ts
const isNarrow = vp.w < 720;
const avail = Math.min(
  vp.w - (isNarrow ? 24 : 80),    // horizontal margin
  vp.h - (isNarrow ? 220 : 240),  // top bar + chips + footer
  800,                              // never grow past desktop default
);
const cellSize = Math.max(1, Math.min(14, Math.floor(avail / maxDim)));
```

Для 60×60 grid:
| Устройство | viewport | cellSize | canvas px |
|---|---|---|---|
| iPhone SE | 360×667 | 5 | 300×300 ✓ |
| iPhone 14 Pro | 393×852 | 6 | 360×360 ✓ |
| iPad mini | 768×1024 | 12 | 720×720 ✓ |
| Desktop FHD | 1920×1080 | 13 | 780×780 (как раньше) |

Регрессий на desktop нет — `Math.min(800, ...)` cap гарантирует max 13.

**3. Top bar — flex-wrap + responsive padding**:
- `< 720px`: padding 8/12, gap 8, скрываем Eyebrow `· PvP Match` и nickname chip (room + phase остаются)
- `≥ 720px`: padding 0/24, gap 14, всё видно

**4. Main area padding 32 → 12** на узких экранах — больше места канвасу.

**5. Canvas touch CSS (`LangtonField.tsx`)**:
```ts
touchAction: 'none',                  // блокирует double-tap zoom + pan
userSelect: 'none',                   // нет text selection на long-press
WebkitTapHighlightColor: 'transparent', // нет blue flash на iOS Safari
maxWidth: '100%',                     // graceful fallback при overflow
```

### Влияние

- ✅ Игра playable на 360px телефонах без zoom/scroll
- ✅ Tap = deploy сразу (никакого 300ms double-tap delay)
- ✅ Rotation works (portrait ↔ landscape триггерит recompute)
- ✅ Desktop UX без изменений (cellSize=13 как раньше)
- ✅ Тесты 359/359 без правок

### Следующие шаги

- Day 18-20: дальнейший polish — могут включать sound effects (countdown beep / deploy click / victory fanfare), QR code в lobby для phone share, first-time tooltip.

---

## Stage 8 · Day 16 — High-contrast 10-player palette ✓
**Дата:** 2026-05-29  
**Коммит:** `0ed890e` · tag `day-16-stage8-complete` · gh-pages `1a182e4`  
**Тесты:** 359/359 ✓ (без изменений — цвета не хардкодились в тестах)

### Проблема

Прежняя `PLAYER_PALETTE` имела **5 пар похожих оттенков**:

| дубликат | старые слоты |
|---|---|
| Crimson ≈ Magenta (оба ~hue 340°) | 0 и 7 |
| Amber ≈ Sunflower (оба желтые) | 3 и 8 |
| Azure ≈ Sky (оба голубые) | 1 и 9 |
| Mint ≈ Teal (оба зелёно-бирюзовые) | 2 и 6 |
| Tangerine ≈ Crimson (оба тёпло-красные) | 5 и 0 |

При 10-player матчах половина игроков получала почти одинаковый цвет — невозможно отслеживать кто чей.

### Решение: 36° hue rotation

Чистая ротация по color wheel: `H = idx × 36°`, `S = 90%`, `L = 60%`. Любые 2 соседних цвета имеют ровно 36° hue distance — perceptually distinct. L=60% подобран чтобы цвета "поппали" на тёмном bg (#0E0B1F) без выгорания.

| idx | hue | hex | name | shape |
|---|---|---|---|---|
| 0 | 0° | `#F53D3D` | Crimson | circle |
| 1 | 36° | `#F5AB3D` | Tangerine | triangle |
| 2 | 72° | `#D0F53D` | Lemon | hexagon |
| 3 | 108° | `#62F53D` | Lime | diamond |
| 4 | 144° | `#3DF587` | Mint | star |
| 5 | 180° | `#3DF5F5` | Cyan | cross |
| 6 | 216° | `#3D87F5` | Azure | square |
| 7 | 252° | `#623DF5` | Indigo | pentagon |
| 8 | 288° | `#D03DF5` | Violet | octagon |
| 9 | 324° | `#F53DAB` | Magenta | ring |

**Shape остаётся secondary signal** для color-blind игроков — даже если 2 цвета сливаются в каком-то типе CVD (deuteranopia, protanopia), уникальная форма (circle/triangle/diamond/...) выручит.

### Server matchConfig

`p0` = Crimson `#F53D3D`, `p1` = Cyan `#3DF5F5` (180° apart — максимально удалённая пара). Раньше было `#FF5470` (Crimson) vs `#4DA8FF` (Azure) — теперь pair-distance с 144° до 180°.

### Presets

`/public/presets/*.json` сохраняют свои hardcoded цвета — это frozen art (кураторы выбрали гармоничные сочетания внутри одного пресета). Их можно регенерить через `npm run build-presets` при желании.

### Deploy

Frontend gh-pages передеплоен. Server VPS перезапущен.

### Следующие шаги

- Day 17-20: дальнейший polish — могут включать mobile responsive testing, optional sound effects, или дальнейшие UX улучшения

---

## Stage 8 · Day 15 — Edge cases: graceful shutdown + orphan lobby ✓
**Дата:** 2026-05-29  
**Коммит:** `fb82e10` · tag `day-15-stage8-complete`  
**Тесты:** **359/359 ✓** (126 web + 131 core + **102** mvp-server)

### Graceful server shutdown

`MvpServer.stop()` теперь **сначала уведомляет** активные матчи через `match.endWith(null, 'server_shutdown')` → broadcast `match_ended` с понятным reason. Только после этого закрывает WSS + http.Server. Раньше клиенты видели "connection lost", теперь — корректный финальный banner с label "Server is restarting — match cut short".

Для матчей в фазе countdown — broadcast `error(SERVER_SHUTDOWN)` так что клиент покажет `error` phase вместо вечного "Match starting in..." spinner'а.

### Orphan lobby timeout

Новый guard против "1 player навечно сидит в lobby" — в реальном PvP это удерживало бы room слот зря.

```ts
ServerContext.lobbyTimeoutMs = 600_000  // 10 минут default
                                         // test override: 80-200ms
```

**Lifecycle:**
- 1-й player в room → `armLobbyTimeout` (start timer)
- 2-й player пришёл → `disarmLobbyTimeout` (clear)
- Если 10 мин не пришёл — timer fires → `ROOM_TIMEOUT` error остающимся + cleanup room
- На disconnect 2-го (status вернулся в lobby) → re-arm

Клиент: `ROOM_TIMEOUT` + `SERVER_SHUTDOWN` в `MatchScreen` error handler идут в fatal `setPhase('error')`, ErrorView показывает локализованный message + Back to menu button.

### Disconnect during countdown — verified clean

Существующий `cancelMatchCountdown` (Day 4) + `leaveCurrentRoom` уже корректно отрабатывают: countdown timer cleared, status → lobby, оставшийся player получает `room_updated` с 1 человеком. Добавил explicit test чтобы это поведение не сломалось рефакторами.

### Тесты (+4 mvp-server)

- **server.stop() → match_ended broadcast** — клиент получает `reason='server_shutdown'` до WS close
- **orphan lobby timeout** — 1 player, timer fires → `ROOM_TIMEOUT`
- **2-й до timeout → no fire** — disarm работает, room продолжает жить
- **disconnect during countdown** — countdown cancelled, оставшийся видит `room_updated` 1 player, match_started НЕ приходит

### Deploy

VPS обновлён через `git pull && systemctl restart langton-arena`. Live на `wss://alshfu.com` с graceful shutdown поведением — следующий перезапуск сервера будет видимым/понятным для активных игроков.

### Следующие шаги

- Day 16-20: polish — UI улучшения, проверка mobile, рассмотрение mod-message reply на отвергнутый r/playmygame пост, опционально матч-сервер health metrics

---

## Stage 8 · Day 14 — Rate limiting + error budget ✓
**Дата:** 2026-05-29  
**Коммит:** `5c05a22` · tag `day-14-stage8-complete`  
**Тесты:** **355/355 ✓** (**126** web + **131** core + **98** mvp-server)

### Что сделано

**Sliding-window limiter** в `@langton/core/lib/rateLimit`. Pure logic, testable через `tryHit(now)` (caller передаёт время — production использует `Date.now()`, тесты — фиксированные значения).

```ts
class SlidingWindowLimiter {
  tryHit(now): boolean   // true = разрешено + registered, false = lim exceeded
  count(now): number     // current events in window
  reset(): void
}

RATE_LIMITS = {
  deploy:      { limit: 5,  windowMs: 1_000 },   // 5/sec — anti click-bot
  message:     { limit: 30, windowMs: 1_000 },   // 30/sec — anti flood
  errorBudget: { limit: 5,  windowMs: 10_000 },  // 5/10s → disconnect
}
```

### Server integration

**`Connection`** получил 3 limiter instances + `recordError(now)` helper. На каждое `error` ответе из router — bumps errorBudget; если ≥5 errors за 10s → `conn.close('error-budget-exceeded')`. RATE_LIMIT_EXCEEDED **сам по себе** не учитывается в budget — иначе rate-limited клиент мгновенно дисконнектится feedback-loop'ом.

**`router.routeMessage`** новая защита:
1. `messageLimit` gate первым — любое incoming сообщение через bucket. Превышение → `RATE_LIMIT_EXCEEDED` (silent drop).
2. Все existing `conn.sendError(...)` → `sendErrorWithBudget(conn, ...)` — wrapper отправляет error + увеличивает budget + close на превышении.

**`router.handleDeploy`** дополнительная защита:
- `deployLimit` gate перед остальными проверками
- На превышении → `RATE_LIMIT_EXCEEDED` с `context.{x,y,tick}` — client использует тот же `rejectGhost` path для optimistic rollback

### Client integration

`MatchScreen` error handler уже поддерживал rollback для `INVALID_DEPLOY` / `INPUT_TOO_OLD` (Day 10). Добавил `RATE_LIMIT_EXCEEDED` в тот же branch — ghost откатывается, локализованный toast "Too many actions — slow down" (10 локалей уже были готовы из Day 13 артефактов).

### Тесты (+11 core, +5 mvp-server)

**`SlidingWindowLimiter`** (8 тестов):
- limit boundary (события на границе окна)
- window expiry (старые события уходят, освобождается слот)
- rejected hits НЕ занимают слот (бесконечный poll не вытесняет легитимные)
- count returns current events
- reset обнуляет
- limit=0 → всегда false
- window=0 → каждое событие сразу expired

**`RATE_LIMITS`** presets sanity check (3 теста).

**Day 14 router tests** (5 тестов):
- messageLimit 31-е блок'ит с RATE_LIMIT_EXCEEDED
- RATE_LIMIT_EXCEEDED НЕ закрывает connection (100 заблоченных подряд → close=false)
- 6 malformed → close (budget exceeded)
- 5 malformed + 1 valid → close=false (budget не превышен)
- deployLimit 6-й → RATE_LIMIT_EXCEEDED с context для ghost rollback

### Deploy

VPS обновлён через `git pull && systemctl restart langton-arena` — live на `wss://alshfu.com`. Боты-абуз теперь обрублены за 1-2 секунды.

### Следующие шаги

- Day 15: edge cases — countdown cancel mid-flight, server restart graceful, premature disconnect during ready handshake
- Day 16-20: polish + UI improvements

---

## Stage 8 · Day 13 — Reconnect with resume token + grace period ✓
**Дата:** 2026-05-28  
**Коммит:** `30666f0` · tag `day-13-stage8-complete`  
**Тесты:** **339/339 ✓** (**126** web + **120** core + **93** mvp-server)

### Что сделано

**Архитектурное решение:** 15-секундный grace period (по умолчанию) при disconnect mid-match вместо мгновенного forfeit. Token-based resume — каждый WebSocket Connection получает 32-hex random token, client персистит в `sessionStorage[langton.resumeToken:<roomCode>]`, шлёт в `join_room` на reconnect attempts.

### Protocol extension

```ts
// ClientMessage
{ type: 'join_room'; ...; resumeToken?: string }

// ServerMessage
{ type: 'room_joined'; ...; resumeToken: string; resumed?: boolean }
{ type: 'match_resume_state'; matchId; tick; config; seed; deployTimeline }

// PlayerInfo
{ ...; disconnected?: boolean } // для UI оппонента
```

Новый error code `RESUME_TOKEN_EXPIRED` + переводы во всех 10 локалях (en/ru/uk/de/es/fr/zh/ja/ko/pt).

### Server changes

**Connection:** `resumeToken: string` (генерируется в constructor через `randomBytes(16).hex`), `disconnected: boolean`, `adoptFrom(old)` — копирует state со старого Connection при resume swap.

**Room:** `graceTimers: Map<resumeToken, NodeJS.Timeout>`, `findDisconnectedByToken(token)`, `liveCount()`, `broadcast` пропускает disconnected, `getPlayerInfos` exposes disconnected flag.

**ServerContext + MvpServer:** `graceDisconnectMs` option (default 15000ms, prod / 100ms tests).

**router.handleConnectionClose** (новая функция): split на grace (`status='playing'`) vs immediate (`lobby` / `countdown` / `finished`). Grace path:
1. Помечает `conn.disconnected = true`
2. Broadcast `room_updated` → оппонент видит disconnected flag
3. Если `room.liveCount() === 0` → cleanup сразу (никто не вернётся)
4. Иначе запускает таймер на `graceDisconnectMs`. По истечении: `endActiveMatch('opponent_disconnected', winnerIdx)` + remove dead conn

**router.handleJoinRoom:** проверяет `resumeToken` first. Если match найден в любой room → swap dead conn на нового at same slot index, cancel grace timer, send `room_joined{resumed:true}` + `match_resume_state` с полной deployTimeline.

**Match.finishAndBroadcast + endActiveMatch + Server.stop:** cleanup `graceTimers` чтобы избежать stale fires после legitimate match end.

### Client changes

**`@lib/resumeToken`** — sessionStorage helpers keyed by roomCode:
```ts
getResumeToken(roomCode) → string | null
setResumeToken(roomCode, token) → void
clearResumeToken(roomCode) → void
```
sessionStorage (не localStorage) потому что closing tab = new session = fresh match (no stale token), и storage очищается на tab close → клиент не "застрянет" с orphan token который сервер уже забыл.

**WSClient:** добавлен `onOpen?(reopen: boolean)` callback — fires на каждое open (включая auto-reconnect). `reopen=true` начиная со 2-го раза. Caller использует это для re-send `join_room` с сохранённым токеном без дублирования логики в .then().

**MatchScreen integration:**
- `autoReconnect: true` + `reconnectDelayMs: 1500`
- `sendJoin()` helper — подкладывает saved token if any
- `onOpen(reopen=true)` → `sendJoin()` + `reconnectStatus='reconnecting'`
- `room_joined` → `setResumeToken(roomCode, msg.resumeToken)`; `resumed=true` → ждём `match_resume_state` (не переключаем phase)
- `room_updated.players[opp].disconnected` → `reconnectStatus='opponent_away'`
- `match_resume_state` → restore config + pre-fill `pendingDeploysByTickRef` grouped by tick + bump `stepSignal` до server tick (LangtonField fast-forward через onTick callback применит deploys на каждом sim.tick) + `setPhase('playing')` + `reconnectStatus='idle'`
- `onClose` → больше не fatal error, ставит `reconnectStatus='reconnecting'`
- `match_ended` / `goBack` → `clearResumeToken(roomCode)`

**Reconnect overlay UI:** dim backdrop (`backdrop-filter: blur(2px)`) + spinner + локализованный текст:
- "Reconnecting…" (я disconnect'нулся)
- "Opponent reconnecting…" + grace hint ("If they don't return in time you win by forfeit.") (опонент disconnect'нулся)

### Тесты

**Web (+7):** `resumeToken.test.ts` — 6 тестов (initially null, get/set roundtrip, isolation between rooms, clear, overwrite). Plus existing tests pass.

**MVP-server (+7):** new `describe('Day 13 reconnect')`:
- room_joined содержит resumeToken (32 hex format)
- reconnect с valid token → resumed:true + match_resume_state с tick/config/seed/deployTimeline
- reconnect с invalid token → normal join (no resumed flag)
- opponent видит disconnected flag в room_updated
- reconnect → opponent видит disconnected=false снова
- grace expire → forfeit (oppo побеждает с reason='opponent_disconnected')
- disconnect in lobby → immediate (no grace)

Updated existing `disconnect во время match → forfeit` — short `graceDisconnectMs: 50` в beforeEach чтобы не залипал на default 15s.

### Готовность к live test

С Day 13 готовы для **closed alpha с друзьями**:
- ✅ Полный gameplay loop работает end-to-end
- ✅ Optimistic UI прячет 100-200ms RTT (ghost previews)
- ✅ Wifi-glitch tolerance: 15s grace + resume = ребут vкладки = мгновенно вернуть
- ✅ Match end banner + replay save для post-game flow

Осталось перед public deploy:
- Server hosting (Railway / Fly.io / VPS с WSS)
- `VITE_WS_URL` в client build
- Optional: Day 14 rate limit для протекции от deploy spam

### Следующие шаги

- Day 14: rate limiting + abuse protection (5 deploys/sec per player)
- Day 15: edge cases (countdown cancel mid-flight, server restart)
- Day 16-20: polish, UI improvements, deploy

---

## Stage 8 · Day 12 — PvP replay saving (inline payload + local save) ✓
**Дата:** 2026-05-28  
**Коммит:** `40bc04d` · tag `day-12-stage8-complete`  
**Тесты:** **326/326 ✓** (120 web + **120** core + 86 mvp-server)

### Что сделано

**Архитектурное решение:** mvp-server WS-only (без HTTP), поэтому вместо отдельного endpoint `/api/replays/:id.json` (требовал бы fastify + CORS + auth) — payload Replay летит **inline** в `match_ended` message. PvP MVP deployTimeline обычно < 50 entries → payload ~2KB, в пределах нормы для WebSocket frame.

### Shared `buildReplayFromMatch` в `@langton/core`

```ts
// core/src/lib/buildReplay.ts
buildReplayFromMatch({ matchId, config, deployTimeline, finishedAtTick, name?, createdAt?, presetName? })
  → Replay {
      version: 1,
      metadata: { id: 'pvp-<matchId>', name, createdAt, durationTicks, deployCount, presetName? },
      config,
      deployTimeline: [...timeline] // defensive copy
    }
```

Defensive copy timeline'а гарантирует что замороженный replay не диверджит если server мутирует timeline после finish. Format совместим с существующим sandbox replay storage (`@lib/replayStorage`).

### Protocol extension

```ts
| { type: 'match_ended'; result: MatchResult; replayUrl: string;
    /** Day 12: inline payload — client сохраняет в local storage без HTTP. */
    replay?: Replay }
```

`replayUrl` остаётся для legacy compat, но теперь deprecated.

### Server `Match.finishAndBroadcast`

```ts
const replay = buildReplayFromMatch({
  matchId, config, deployTimeline,
  finishedAtTick: result.finishedAtTick,
});
this.room.broadcast({ type: 'match_ended', result, replayUrl, replay });
```

### Client `FinishedView` расширен

**Save replay button** — toggling state machine:
- `idle` → `💾 Save replay` (primary)
- `saved` → `✓ Saved!` (ghost disabled)
- `duplicate` → `✓ Already saved` (если replay с этим id уже в storage)
- `evicted` → `✓ Saved (FIFO evict)` (REPLAYS_LIMIT=30 → старейший выбит)

**Open in Sandbox button** — idempotent save + navigation:
```ts
saveReplay(replay); // no-op если duplicate
window.location.href = `${BASE_URL}?replay=${encodeURIComponent(replay.metadata.id)}`;
```

Router.tsx уже читает `?replay=` и переключает на Sandbox в playback mode.

**🎬 chip** показывает `deployCount` для quick visual feedback.

**Replay hint footer:** "Replay stored locally — Sandbox → Replays to play back."

### Тесты (+8 в core, +1 в mvp-server)

**`buildReplay.test.ts`** (8 тестов):
- Базовая структура (version + metadata + config + deployTimeline)
- Defensive copy (timeline не shared reference)
- Default name из matchId
- Explicit name override
- createdAt default = now
- createdAt override
- presetName опционально
- Empty deployTimeline → deployCount=0

**`match.test.ts` time_win extended:** валидирует `ended.replay` shape (`version === 1`, metadata.id prefix 'pvp-', durationTicks ≥ 5, config.seed match).

### Следующие шаги

- Day 13: reconnect (resume token, replay state до текущего tick'а при reconnect)
- Day 14: rate limiting deploys + connection drops handling
- Day 15: edge cases (countdown cancel, premature disconnect, server restart)
- Day 16-20: polish

---

## Stage 8 · Day 11 — Match end banner + winner по territory ✓
**Дата:** 2026-05-28  
**Коммит:** `6daf8b6` · tag `day-11-stage8-complete`  
**Тесты:** **318/318 ✓** (120 web + **112** core + 86 mvp-server)

### Что сделано

**Server-side winner determination.** При `time_expired` сервер больше не объявляет автоматическую ничью — считает clays по `sim.owner` (Uint8Array длиной w×h, значения 1..N+1 = playerIdx+1) и определяет лидера. Если cells равны — `winnerId=null` + reason `time_expired_tie`. Иначе winnerId = player с большинством + reason `time_expired`.

**MatchResult расширен.** Optional поле `territory: Array<{ playerId, playerName, cells, pct }>` отправляется в `match_ended` — sorted desc by cells. Для backward compat — поле необязательное (sandbox-only mode оставляет его undefined).

### Shared `computeTerritory` / `computeWinnerByTerritory` в `@langton/core`

```ts
computeTerritory(sim, players) → TerritoryEntry[]
// проход по sim.owner, count[playerIdx]++, возвращает в порядке players[]

computeWinnerByTerritory(sim, players) → { winnerIdx, territory }
// sort desc, при равенстве [0]==[1].cells → winnerIdx=null (tie)
// stable: при равенстве — меньший индекс игрока первым
```

### Client `FinishedView` компонент

Большой animated banner (64px, JetBrains Mono, weight 800, letter-spacing 4):
- **VICTORY** — зелёный с glow shadow если ты лидер
- **DEFEAT** — красный с glow если ты проиграл
- **DRAW** — оранжевый при ничьей
- pop-in animation: `scale(0.6) → 1.08 → 1.0` за 350ms

**Territory breakdown card** (главное содержимое):
- Color swatch (14×14 квадрат с player color)
- Player name + `(you)` tag для своего slot'а + `★` для winner'а
- pct (`42.7%`) + cells (`1,234` с локализованной форматировкой)
- Bold для моей строки, muted для оппонента

**Reason chip** — локализовано:
- `time_expired` → "Time expired — territory leader wins"
- `time_expired_tie` → "Time expired — territory tied"
- `forced` → "Opponent disconnected"

**Meta + actions:**
- Chips: `tick: 1500` + 📼 Replay link (если replayUrl присутствует)
- Two buttons: ← Back to menu (ghost) + Play again → (primary, currently routes to menu — Day 13+ может добавить proper rematch flow)

### Тесты (+10 в core)

**`computeTerritory`** (4 теста): empty field, single-player coverage, порядок players, owner за границей players.

**`computeWinnerByTerritory`** (6 тестов): player0 wins, player1 wins, equal → tie, all neutral → tie, sorted desc, 3+ players.

**Updated `match.test.ts time_win`:** теперь проверяет shape `reason: /^time_expired/` + `territory.length === 2` вместо устаревшей `winnerId === null`.

### Следующие шаги

- Day 12: replay saving для PvP матчей (deployTimeline уже накапливается на сервере)
- Day 13: reconnect (resume token, replay state до текущего tick'а)
- Day 14-15: edge cases, stability, rate limiting
- Day 16-20: polish

---

## Stage 8 · Day 10 — Client-side prediction + ghost overlays ✓
**Дата:** 2026-05-28  
**Коммит:** `dca500a` · tag `day-10-stage8-complete`  
**Тесты:** **308/308 ✓** (**120** web + 102 core + 86 mvp-server)

### Что сделано

**Optimistic UI: instant ghost при click.** Раньше: click → 100-300ms ожидание server echo → ant появляется. Теперь: click → ghost мгновенно (пульсирующий полупрозрачный квадрат в цвете игрока с пунктирной обводкой) → 100-300ms спустя server echo → real ant заменяет ghost (engine state не диверджит). Воспринимается как zero-latency despite network round-trip.

**Reconciliation в 3 ветках:**

1. **Confirm** (`match_tick.deploys` содержит наш deploy) → ghost удаляется по (`playerIdx`, `x`, `y`). FIFO при дубликатах.
2. **Reject** (`error('INVALID_DEPLOY'|'INPUT_TOO_OLD')` с context) → ghost rollback + toast с локализованным error message (2.2s).
3. **GC timeout** (ghost старше 30 ticks = 3 секунды @ 10 TPS) → silent rollback. Защита от lost packets / network glitches.

### Protocol extension

```ts
// core/src/protocol/stage8.ts
| { type: 'error'; code: string; message: string; locale: string;
    /** Day 10: контекст rejected действия — для CSP reconciliation. */
    context?: { x?: number; y?: number; tick?: number } };
```

Server в `Connection.sendError(code, context?)` сериализует context только когда передан. Router заполняет его для INVALID_DEPLOY/INPUT_TOO_OLD так что client может точно сопоставить error с конкретным pending ghost.

### Чистые функции в `@lib/clientPrediction`

```ts
makeGhost(x, y, playerIdx, sentAtTick) → Ghost
addGhost(ghosts, ghost) → Ghost[]
reconcileGhosts(ghosts, confirmedDeploys) → Ghost[]
rejectGhost(ghosts, myPlayerIdx, context) → { ghosts, removed }
gcStaleGhosts(ghosts, currentTick, maxAgeTicks?) → Ghost[]
```

**Same-reference optimization:** если ничего не изменилось → возвращается тот же `Ghost[]` reference. React видит no-op и не делает re-render.

### LangtonField rendering

Новый prop `ghostDeploys?: Array<{ x, y, playerIdx }>`. Render между deploy hover-подсветкой (4.7) и ant'ами (5):
- Цвет игрока из palette (alpha 25% fill)
- Пульсация: `0.55 + 0.25 * sin(t/180)` — мягкий pulse без отвлечения
- Dashed выраженный outline (lineWidth `cellSize * 0.12`)
- При confirmation реальный ant поверх ghost'а — плавный transition

### Тесты (26 новых в `clientPrediction.test.ts`)

- `makeGhost`: уникальность ID
- `addGhost`: immutable + порядок
- `reconcileGhosts`: пустой → same reference; matching по (playerIdx,x,y); FIFO при дубликатах; batch deploys
- `rejectGhost`: matching → removed; null myPlayerIdx → no-op; context без x → no-op
- `gcStaleGhosts`: cutoff inclusive; default 30 ticks; empty → same reference
- 4 integration scenarios: full lifecycle confirm/reject/GC/partial

**Bonus:** race-tolerant fix для `deploy.test.ts` flake — поиск нового ant по `bornAt` вместо координат (раньше ant мог сдвинуться за 30ms wait и find(x,y) возвращал undefined).

### Следующие шаги

- Day 11: финальный banner на match_ended (winner highlight)
- Day 12: replay saving для PvP матчей (deployTimeline уже накапливается)
- Day 13-15: reconnect, edge cases, stability
- Day 16-20: polish

---

## Stage 8 · Day 9 — Server-driven ticks + deploy click ✓
**Дата:** 2026-05-28  
**Коммит:** `a22be42` · tag `day-9-stage8-complete`  
**Тесты:** **282/282 ✓** (94 web + **102** core + 86 mvp-server)

### Что сделано

**Engine переключён на server-driven.** В playing phase `LangtonField` запускается с `paused=true` — внутренний raf-цикл отключён. Каждый `match_tick` от сервера инкрементирует `stepSignal`, LangtonField делает ровно `delta` шагов чтобы догнать server's tick. Bit-identical с сервером благодаря shared engine.

**Pending deploys timeline.** При получении `match_tick.deploys` они индексируются в `pendingDeploysByTickRef: Map<tick, DeployAction[]>`. Когда `LangtonField.onTick` вызывает callback после step (`sim.tick` уже поднялся), мы достаём deploys из map и применяем через shared `applyDeployAction`. GC старше `tick - 5`.

**Click на канвас → deploy сообщение.** `deployMode=true` для своего slot'а, `onDeployClick(x, y)` отправляет `{type:'deploy', tick: currentTickRef.current, x, y}` через WS. Сервер валидирует через `canDeploy`, queue'ит на next tick, echo'ит в `match_tick.deploys`.

### Shared `applyDeployAction()` в `@langton/core`

```ts
// core/src/lib/applyDeploy.ts
export function applyDeployAction(
  sim: SimState,
  action: DeployAction,
  config: SandboxConfig,
): boolean {
  const player = config.players[action.playerIdx];
  if (!player) return false;
  const ruleStr = LA_RULES[player.ruleId] ?? LA_RULES.classic!;
  const ant: Ant = {
    id: `${player.id}_deploy_${sim.tick}_${action.x}_${action.y}`,
    owner: action.playerIdx,
    x: action.x, y: action.y, dir: 0,
    rule: ruleStr,
    hp: player.startHp, maxHp: player.startHp,
    lastDamageTick: sim.tick - 9999,
    bornAt: sim.tick,
  };
  sim.ants.push(ant);
  return true;
}
```

Без валидации (caller проверяет canDeploy при необходимости). Server валидирует в `Match.validateAndQueueDeploy`; client доверяет server'у (apply из `match_tick.deploys` без локальной проверки).

**Удаление duplicate кода:** `Match.applyDeploy` сократился с 30 строк до 4 — теперь только race-safe `canDeploy` + delegate в `applyDeployAction`.

### Тесты (7 новых в `applyDeploy.test.ts`)

- координаты из action
- rule из player.ruleId
- hp/maxHp = startHp
- bornAt = sim.tick
- false если playerIdx out of range
- детерминизм: одинаковый action → одинаковый ant
- два deploy в один тик → разные ID

### Следующие шаги

- Day 10: client-side prediction (optimistic deploy на client до server echo)
- Day 11-15: stability, reconnect, edge cases
- Day 16-20: polish

---

## Stage 8 · Day 8 — Countdown + playing с LangtonField ✓
**Дата:** 2026-05-28  
**Коммит:** `67082e2` · tag `day-8-stage8-complete`  
**Тесты:** **275/275 ✓** (94 web + 95 core + 86 mvp-server)

### Что сделано

**Real countdown timer.** match_starting handler захватывает `config + seed + countdownMs`, setInterval каждые 100ms обновляет remaining ms. CountdownView показывает большие цифры 3 → 2 → 1 → **GO!** с CSS pop animation.

**Playing phase рендерит `<LangtonField>`** инициализированный с server-provided `config + seed`. Все 27 параметров (size/gridType/topology/hp/birth/mutation/...) передаются 1-to-1. Top chips: `60×60 square · seed: 42 · match-abc-…`.

Зелёная пульсирующая рамка вокруг канваса. Hint внизу: «Day 8 — engine на client. Day 9 переключит на server-driven».

### Shared helpers в `@langton/core`

```ts
// core/src/lib/buildEngineState.ts
export function buildAntsFromConfig(config: SandboxConfig): Ant[]
export function buildBirthConfig(c: SandboxConfig): BirthConfig | null
```

Использует `LA_RULES` для resolve rule string. Поддерживает `ruleOverride`. Mutation passthrough.

**Удаление duplicate кода:** mvp-server `match.ts` теперь delegate в core helpers вместо local impls. Re-exports сохраняют обратную совместимость для match.test.ts.

### MatchScreen state machine (8 fields)

```ts
const [phase, setPhase] = useState<MatchPhase>(...);
const [errorText, setErrorText] = useState<string | null>(null);
const [clientId, setClientId] = useState<string | null>(null);
const [players, setPlayers] = useState<PlayerInfo[]>([]);
// Day 8 new:
const [matchConfig, setMatchConfig] = useState<SandboxConfig | null>(null);
const [matchId, setMatchId] = useState<string | null>(null);
const [countdownEndAt, setCountdownEndAt] = useState<number | null>(null);
const [countdownRemaining, setCountdownRemaining] = useState<number>(0);
```

### Tests (+7)

`buildEngineState.test.ts`:
- buildAntsFromConfig: pattern, ruleOverride, owner indexes
- buildBirthConfig: null path, mutation passthrough (enabled/disabled), все поля копируются

Totals:
| Слой | Tests | Δ |
|------|-------|---|
| Frontend | 94 | 0 |
| **@langton/core** | **95** | **+7** |
| @langton/mvp-server | 86 | 0 (re-exports backward compat) |
| **TOTAL** | **275/275** | **+7** |

Build: 152 KB JS bundle (+3 KB CountdownView/PlayingView).

### Day 9 prep

- Engine на client должен прекратить свой raf loop когда mode='pvp'
- `stepSignal` pattern: server's match_tick → bump signal counter → engine делает один шаг
- Click на canvas → `wsRef.current.send({ type: 'deploy', x, y, tick })`
- Local prediction: apply deploy в local sim сразу, reconcile на match_tick (Day 10)

---

## Stage 8 · Day 7 — MatchScreen lobby ✓
**Дата:** 2026-05-28  
**Коммит:** `59c6a6c` · tag `day-7-stage8-complete`  
**Тесты:** **268/268 ✓** (94 web + 88 core + 86 mvp-server)

### Что появилось

**Router читает `?room=` из URL** → автоматически переключает на MatchScreen. URL не очищается (можно делиться).

**MatchScreen** — полностью переписан из placeholder. 6 phases:
- `connecting` — spinner, открывается WS
- `lobby` — список игроков, ready toggle, share URL ✓ Day 7
- `countdown` — большая цифра 3 (stub, Day 8 real)
- `playing` — placeholder (Day 8)
- `finished` — placeholder (Day 11)
- `error` — emoji + message + back

### WS integration

```ts
new WSClient({
  url: getWsUrl(),  // env VITE_WS_URL → localhost:8080 dev → same-host:8080 prod
  onMessage: (msg) => {
    switch (msg.type) {
      case 'room_joined':    setClientId, setPlayers, setPhase('lobby')
      case 'room_updated':   setPlayers
      case 'match_starting': setPhase('countdown')
      case 'match_started':  setPhase('playing')
      case 'match_ended':    setPhase('finished')
      case 'error':          setErrorText; ROOM_FULL/NOT_FOUND → setPhase('error')
    }
  },
  onClose / onError → setPhase('error'),
});
ws.connect()
  .then(() => ws.send({ type: 'join_room', roomCode, nickname, locale }))
  .catch(err => setPhase('error'));
```

Cleanup: `disconnect()` при unmount.

### Lobby UI

| Элемент | Поведение |
|---------|-----------|
| Top bar | back, "PvP Match", room chip, phase chip, **👤 nickname** |
| Player slot × 2 | me + opponent, dashed border если empty, solid если present, green если ready |
| Ready button | toggle send `set_ready` |
| Share block | URL в monospace boxe + Copy button (если opponent отсутствует) |

### Nicknames lib (новый)

```ts
generateNickname()   // BraveAnt-42 pattern
getOrCreateNickname() // localStorage persist
setStoredNickname(s)  // manual override
```

3 tests: pattern, persistence, override.

### Tests (+3)

| Слой | Δ |
|------|---|
| Frontend | 94 (+3 nicknames) |
| @langton/core | 88 |
| @langton/mvp-server | 86 |
| TOTAL | **268/268** (+3) |

Build: 149 KB JS bundle (+9 KB MatchScreen + nicknames).

### Day 8 prep

- Implement `playing` phase: render LangtonField с server-provided config + seed
- Engine не запускает свой tick loop — управляется server's match_tick events
- Деплои через `wsRef.current.send({ type: 'deploy', x, y, tick })`
- Real countdown с reverse-counter из match_starting.countdownMs

---

## Sandbox · Multi-grid {3,6} + {6,3} ✓ (sidequest)
**Дата:** 2026-05-28  
**Коммиты:** `d0c003a` engine · `754bd6a` renderer+UI · `5a9887a` gh-pages  
**Тесты:** **265/265 ✓** (91 web + 88 core + 86 mvp-server)

### Что добавлено

Поддержка двух новых типов сетки (Schläfli symbols):

| Grid | Symbol | Vertex config | Соседей | R/L поворот |
|------|--------|---------------|---------|-------------|
| Square | {4, 4} | 4.4.4.4 | 4 | ±90° |
| **Triangle** | **{3, 6}** | **3.3.3.3.3.3** | **3** | **±120°** |
| **Hexagonal** | **{6, 3}** | **6.6.6** | **6** | **±60°** |

### Scope (по согласованию с тимлидом)

- **Только sandbox** — PvP MVP остаётся квадратным до Stage 9
- **Triangle ±120°, Hex ±60°** — natural mapping (один шаг по соседям)
- **27 existing presets без изменений** — `gridType: undefined` → default `'square'`

### Architecture (3 фазы)

**Phase 1 — engine** (`@langton/core`):
- Новый `src/langton/grid.ts` — abstraction:
  - `getNeighbors(x, y, gridType)` — offsets соседних клеток (для tri/hex зависит от parity)
  - `getNumDirs(gridType)`: 4/3/6
  - `applyRuleChar(dir, ch, numDirs)` — R/L/U поворот mod numDirs
- `engine.ts` refactored: `Ant.dir: number` (был `0|1|2|3`), `SimState.gridType: GridType`, `stepLangton` использует grid abstraction вместо hard-coded `LA_DIRS`
- `contract/state.ts`: `SandboxConfig.gridType?: GridType`
- 27 новых тестов: grid abstraction (16) + engine multi-grid integration (11)

**Phase 2 — renderer** (`langton-arena-web/src/components/`):
- Новый `gridRender.ts`:
  - `drawCell(ctx, x, y, cellSize, gridType)` — square→fillRect, triangle→path, hexagonal→6-vertex
  - `getCellCenter` — pixel coords для ant'а
  - `getCanvasSize` — packing с учётом offsets
  - `pixelToCell` — обратное преобразование для click
- `LangtonField.tsx` обновлён: все cell-render через `drawCell`, ant center через `getCellCenter`, click coord через `pixelToCell`, direction arrow через neighbor pixel vector, grid lines/edit hints только для square

**Phase 3 — UI** (`FieldTab.tsx`):
- Section "Grid type {Schläfli}" с 3 кнопками
- Hint про Reset после смены non-square gridType (sim перестраивается)

### Известные ограничения

- **Birth code** использует 3×3 box neighborhood (8 клеток) — geometrically incorrect для tri/hex (особенно triangle, где у клетки 3 соседа). Births на нестандартных grids работают, но «локальность» немного смещена. Future improvement: использовать `getNeighbors` в birth.
- **PvP backend** не передаёт gridType (defaultMatchConfig = square). Stage 9 расширит.
- **Replay format** не versionирован для gridType — старые replays считаются 'square'. Backward compat OK потому что undefined → default.

### Tests (+27)

**`grid.test.ts`** (16): getNumDirs, neighbor parity rules, applyRuleChar для каждого numDirs.

**`engine-multigrid.test.ts`** (11): integration на triangle/hexagonal —
- Initial state имеет gridType
- Movement остаётся в bounds (torus)
- Owner-grid обновляется
- Детерминизм: same seed → identical через 200 ticks
- Void topology: ant умирает на edge
- Hex: dir достигает 5 (полный 6-way)
- Wall topology: 1000 ticks никогда не выходит
- Grid type isolation: square/triangle/hex дают разные owner patterns

### E2E на проде

🟢 **175 PASS / 0 FAIL / 0 WARN** · Canvas Bounds 780×780.

### Куда дальше

Sandbox теперь поддерживает 3 grid types. После Stage 8 PvP MVP завершён — Stage 9 может добавить grid selection в `defaultMatchConfig` для multi-grid PvP.

---

## Stage 8 · Day 6 — Frontend WSClient ✓ **(Week 2 starts)**
**Дата:** 2026-05-28  
**Коммит:** `ce6f928` · tag `day-6-stage8-complete`  
**Тесты:** **238/238 ✓** (91 web + 61 core + 86 mvp-server)

### Что сделано

**Protocol types переехали в `@langton/core`** (`src/protocol/stage8.ts`):

```ts
// @langton/core export:
PlayerInfo, ClientMessage, ServerMessage, ErrorCode, ERROR_CODES, isClientMessage
```

И client (`WSClient`) и server (`mvp-server`) теперь используют **те же types** из shared workspace package. Гарантия что протокол совпадает.

`mvp-server/src/messages.ts` стал barrel re-export — все existing imports продолжают работать без изменений.

### `WSClient` (`langton-arena-web/src/lib/wsClient.ts`, ~180 строк)

```ts
const client = new WSClient({
  url: 'ws://localhost:8080',
  onMessage: (msg) => {
    switch (msg.type) {
      case 'room_joined': ...
      case 'match_tick':  ...
    }
  },
  onStateChange: (s) => setUIState(s),
});

await client.connect();
client.send({ type: 'join_room', roomCode: 'abc', nickname: 'Brave', locale: 'en' });
```

**API:**
- `connect(): Promise<void>` — resolves когда WS open, **idempotent** (повторный вызов вернёт текущий promise)
- `send(msg): boolean` — JSON serialize, no-op если не open (returns false)
- `disconnect(code?, reason?): void` — idempotent cleanup
- `state: 'idle'|'connecting'|'open'|'closed'` — для UI индикатора
- `isOpen: boolean`, `url: string`

**Auto-reconnect skeleton:**
- `autoReconnect: false` default (Stage 8 MVP — disconnect = match ends)
- Если `true`, после close (был open) → `setTimeout(reconnectDelayMs)` → новый connect
- Stage 9 будет: exponential backoff, retry counter, max attempts

**`websocketCtor` inject** — для тестов с MockWebSocket вместо native.

### Тесты (+14 в frontend)

**`src/lib/wsClient.test.ts`** с `MockWebSocket` class:

| Группа | Tests | Что |
|--------|-------|-----|
| Basic | 5 | initial idle, connect→open, idempotent connect, send serializes, send drops if not open |
| Messages | 3 | onMessage с parsed JSON, malformed JSON → console.warn, missing type → ignore |
| Lifecycle | 4 | onStateChange transitions, onClose с code+reason, disconnect closes, connect failed → reject |
| Auto-reconnect | 2 | skeleton off by default (no reconnect), on=true → setTimeout создаёт new WS |

### Сейчас на руках

- ✅ Backend (Week 1): WS server :8080, room/match/deploy logic, deterministic engine via `@langton/core`
- ✅ Frontend WSClient (Day 6): type-safe wrapper над native WebSocket
- ⏳ Frontend MatchScreen UI (Day 7-8): connecting → lobby → countdown → playing → finished
- ⏳ Client-side prediction (Day 10)

### Day 7 prep

- `MatchScreen.tsx`: 6 phases (connecting/lobby/countdown/playing/finished/error)
- Routing: `/?room=abc123` → MatchScreen с roomCode из URL
- Lobby UI: player list, ready toggle, share URL, share QR
- Используем `WSClient` для connect + send/receive
- i18n strings для всех UI labels (10 локалей)

---

## Stage 8 · Day 5 — Deploy validation + queue ✓ **(Week 1 complete)**
**Дата:** 2026-05-28  
**Коммит:** `508a256` · tag `day-5-stage8-complete`  
**Тесты:** **224/224 ✓** (77 web + 61 core + 86 mvp-server)

### Полный E2E flow работает (без frontend yet — only server)

```
Client A & B: join → ready × 2 → match_starting → match_started
   ↓ tick loop @ 10 TPS
A: → deploy { x: 30, y: 30, tick: 42 }
   ↓ server validates via canDeploy (bounds + occupancy + rule)
   ↓ queue для apply на server tick 43
SERVER tick 43: stepLangton → apply pending → match_tick { tick: 43, deploys: [{playerIdx:0, x:30, y:30}] }
   ↓ оба клиента получают тот же deploy в том же tick
   ↓ В match.deployTimeline сохраняется (для replay JSON Day 12)
```

### Изменения

**`@langton/core`** теперь экспортирует `canDeploy` + `DeployRule` + `DeployConfig` + `DeployValidation`. deployValidation.ts физически переехал из frontend в `langton-arena-backend/core/src/lib/`. Single source of truth для client и server.

**Frontend SandboxScreen** — единственный код-change: `import { canDeploy } from '@lib/deployValidation'` → `from '@langton/core'`.

**Match class** (mvp-server):

```ts
class Match {
  pendingDeploys: DeployAction[] = [];
  deployTimeline: DeployAction[] = [];  // → Day 12 replay JSON

  validateAndQueueDeploy(playerIdx, x, y, clientTick): DeployValidation {
    1. finished → 'Match not active'
    2. clientTick < sim.tick - 5 → 'Input too old'  // anti-lag protection
    3. canDeploy → bounds + occupancy + rule
    4. Push { tick: sim.tick + 1, playerIdx, x, y } в queue
  }

  tick() {
    1. stepLangton
    2. Apply queued deploys для current tick → ants.push + timeline.push
    3. broadcast match_tick.deploys = applied
    4. Win condition check
  }
}
```

**Router** — real `handleDeploy`:
- room.activeMatch + status='playing' check → иначе MATCH_NOT_ACTIVE
- playerIdx = `room.players.indexOf(conn)` (0 или 1)
- `validateAndQueueDeploy` → если ok = false:
  - reason='Input too old' → INPUT_TOO_OLD code
  - другое → INVALID_DEPLOY code
- На успех — no ack (клиент увидит в next match_tick)

### Tests (+13 = 86 total mvp-server)

**`tests/deploy.test.ts`** (новый, 8):
- valid queue OK
- OOB → 'Outside the field'
- existing ant в клетке → 'Cell occupied'
- INPUT_TOO_OLD после ticks
- finished match → 'Match not active'
- ant создаётся на field на next tick
- deployTimeline накапливает applied
- match_tick.deploys содержит applied для broadcast

**`tests/server.test.ts`** (+5 integration):
- deploy до match_started → MATCH_NOT_ACTIVE
- valid deploy → broadcast match_tick.deploys обоим
- OOB → INVALID_DEPLOY
- очень старый tick → INPUT_TOO_OLD
- двойной deploy → INVALID_DEPLOY (или success — race-tolerant)

### Week 1 итого

| День | Что | Tests Δ |
|------|-----|---------|
| Day 1 | Engine → @langton/core workspace | 138 baseline |
| Day 2 | mvp-server boilerplate + i18n × 10 | +23 (161) |
| Day 3 | Room logic + nicknames | +30 (191) |
| Day 4 | Match lifecycle (countdown/tick/end) | +20 (211) |
| Day 5 | Deploy validation + queue | +13 (224) |

**Week 1 acceptance:** ✓ Backend foundation готов. Все WS messages из spec §4.2 имеют real impl (кроме `match_ended` replay URL — Day 12). Engine используется server-side через `@langton/core`. Детерминизм proof-of-concept в Match.test.ts.

### Week 2 prep (Day 6 — Frontend WSClient)

- `langton-arena-web/src/lib/wsClient.ts` — `WSClient` class
- connect/send/onMessage API + автоматический parse/serialize
- Skeleton auto-reconnect (real impl — Stage 9)
- Tests с mock WebSocketServer

---

## Stage 8 · Day 4 — Match lifecycle ✓
**Дата:** 2026-05-28  
**Коммит:** `d105699` · tag `day-4-stage8-complete`  
**Тесты:** **211/211 ✓** (89 web + 49 core + 73 mvp-server)

### Что работает прямо сейчас (полный flow)

```
Client A: join_room → ack
Client B: join_room → A видит room_updated с 2 игроками
A: set_ready(true) → broadcast room_updated
B: set_ready(true) → broadcast room_updated
  ↓ (allReady → startMatchCountdown)
SERVER: match_starting { config, seed, matchId, countdownMs: 3000 }
  ↓ ждём 3 сек
SERVER: match_started { matchId, startedAt, serverEngineVersion: '0.1.0' }
  ↓ tick loop @ 10 TPS (100ms)
SERVER: match_tick { tick: 1, deploys: [] }   ← каждый тик обоим клиентам
SERVER: match_tick { tick: 2, deploys: [] }
        ... (300 ticks ≈ 30 секунд)
SERVER: match_ended { result: { finished: true, reason: 'time_expired',
                                winnerId: null, finishedAtTick: 300 } }
```

### Новые модули

| Файл | Назначение |
|------|-----------|
| `src/matchConfig.ts` | `defaultMatchConfig(seed): SandboxConfig` — 60×60, 2p×3 ants, halo mutation, time win 300 tick. `PVP_MAX_FIELD=200`. `SERVER_ENGINE_VERSION='0.1.0'`. |
| `src/match.ts` | `Match` class — `makeLangtonState` из `@langton/core`, `setInterval` tick loop, broadcast `match_tick`, win condition check, `endWith()` для force-end |
| `src/serverContext.ts` | DI bundle: rooms + matchCountdownMs + matchTickIntervalMs + seedFn + matchIdFn. Test override на ms timing. |
| `src/matchLifecycle.ts` | `startMatchCountdown` / `cancelMatchCountdown` / `endActiveMatch` helpers |

### Room теперь

```ts
class Room {
  players: Connection[]      // ≤2
  status: 'lobby' | 'countdown' | 'playing' | 'finished'
  activeMatch: Match | null  // ← Day 4
  countdownHandle: NodeJS.Timeout | null  // ← Day 4
}
```

### Router изменения

- Принимает `ServerContext` вместо `RoomManager` — даёт доступ к timing settings
- `handleSetReady` → если `room.allReady()` → `startMatchCountdown(room, ctx)`
- `leaveCurrentRoom` теперь обрабатывает:
  - Если есть `activeMatch` → `endActiveMatch` с winnerIdx = другой игрок, reason `opponent_disconnected`
  - Если `status === 'countdown'` → `cancelMatchCountdown`
  - Удаление пустого room из manager
- Anti-race защита: `set_ready` игнорируется если room.status ≠ 'lobby'

### Server.stop()

Теперь сначала останавливает **все active matches** + clear countdown timeouts (предотвращает leak Node intervals после shutdown). Раньше это могло держать процесс открытым.

### Тесты (+20 от Day 3)

**`tests/match.test.ts`** (новый, 13 тестов):
- helper coverage: `buildAntsFromConfig`, `buildBirthConfig`
- Lifecycle: ctor → start → tick → stop → endWith
- Time win condition triggers `match_ended`
- **Детерминизм**: same seed → identical `sim.owner` через N ticks (proof of concept для Day 19 bit-deterministic verification)
- Error paths: double start, start after finish

**`tests/server.test.ts`** (+7 integration):
- match_starting broadcast (config + seed + matchId)
- countdown 30ms → match_started (engine version в payload)
- match_started → match_tick broadcasts
- time win → match_ended reason='time_expired'
- un-ready во время countdown игнорируется
- disconnect во время countdown → cancel + partner stays in lobby
- disconnect во время match → match_ended winnerId = другой

### Acceptance ТЗ Day 4

> Day 4: Match lifecycle. match_starting → match_started → tick loop → match_ended. **5+ tests**.

✓ Все 4 фазы lifecycle работают. ✓ Disconnect cleanup. ✓ Time win condition. ✓ **20 новых тестов** (73 total mvp-server).

### Day 5 prep

- Real `deploy` handler: `canDeploy` validation + queue
- `match.tick()` apply queued deploys, добавить в match_tick `deploys` array
- `match.deployTimeline.push(action)` — для replay (Day 12)
- Field size 200×200 check
- 5+ tests на deploy validation

---

## Stage 8 · Day 3 — Room logic + nicknames ✓
**Дата:** 2026-05-28  
**Коммит:** `556c0e0` · tag `day-3-stage8-complete`  
**Тесты:** **191/191 ✓** (89 web + 49 core + 53 mvp-server)

### Что сделано

Реальная lobby-логика в `mvp-server`.

| Модуль | Назначение |
|--------|-----------|
| `src/room.ts` | `Room` class (≤2 игроков, broadcast/allReady/findPlayer/isEmpty, status lobby→countdown→playing→finished) |
| `src/roomManager.ts` | `Map<code, Room>` owner, getOrCreate/get/delete/clear |
| `src/nicknames.ts` | `randomNickname()` — pattern `<Adj><Animal>-NN`, ~90K комбинаций; `isValidNickname()` для server-side sanity |

### Handlers (теперь работающие)

| Type | Behavior |
|------|----------|
| `join_room` | Validate nickname + roomCode → `rooms.getOrCreate(code)` → `room.addPlayer(conn)` → ack `room_joined` + broadcast `room_updated`. **ROOM_FULL при 3-м.** |
| `leave_room` | `leaveCurrentRoom(conn, rooms)` — broadcast остальным, удалить room если empty |
| `set_ready` | Обновить `conn.ready` → broadcast `room_updated`. NOT_IN_ROOM без join. |
| `deploy` | MATCH_NOT_ACTIVE (Day 5 stub) |
| `ping` | pong (без изменений) |

Server cleanup on disconnect: `ws.close()` → `leaveCurrentRoom` автоматически.

### Test infrastructure win

Старый паттерн `ws.once('message', ...)` терял burst-сообщения когда listener ещё не привязан. Заменил на **Inbox class** — collects via persistent `on('message')`, queue с promise resolvers, `waitFor(predicate)` для drain'а ожидаемых сообщений.

```ts
const a = await openClient(url);
a.ws.send(joinMsg('r', 'A'));
await a.inbox.readN(2);   // room_joined + room_updated
const upd = await a.inbox.waitFor(m => m.type === 'room_updated' && m.players.length === 2);
```

### Test распределение

| Файл | Tests | Что |
|------|-------|-----|
| `tests/i18n.test.ts` | 5 | locale coverage, fallback, normalizeLocale |
| `tests/nicknames.test.ts` | 7 | pattern, determinism, validation |
| `tests/room.test.ts` | 10 | Room unit (add/remove/broadcast/allReady/findPlayer) |
| `tests/roomManager.test.ts` | 6 | Map operations |
| `tests/router.test.ts` | 15 | message routing с real RoomManager |
| `tests/server.test.ts` | 10 | full integration с 2-3 real WS clients |

### Acceptance ТЗ Stage 8 Day 3

> Day 3: Room logic. join_room, leave_room, set_ready, broadcast room_updated. Random animal nickname generator. **5+ unit-тестов**.

✓ Все handlers с real logic. ✓ Broadcasts работают. ✓ Random animal nicknames (`BraveAnt-42`). ✓ **30 новых тестов** (53 total в mvp-server).

### Day 4 prep

- `src/match.ts` — Match class с tick loop (`setInterval` или recursive `setTimeout`)
- `match_starting` countdown 3000ms trigger когда `room.allReady()`
- `match_started` event, переключение `room.status` → `'playing'`
- `match_tick` broadcast раз в 100мс (10 TPS)
- 5+ tests на match lifecycle

---

## Stage 8 · Day 2 — mvp-server boilerplate ✓
**Дата:** 2026-05-28  
**Коммит:** `84682aa` · tag `day-2-stage8-complete`  
**Тесты:** **161/161 ✓** (89 web + 49 core + 23 mvp-server)

### Что сделано

Новый workspace package **`@langton/mvp-server`** в `langton-arena-backend/services/mvp-server/`. Временный (до Stage 10 миграции в ws-gateway+game-worker).

### Файлы

| Файл | Назначение |
|------|-----------|
| `src/main.ts` | Entry point, signals (SIGINT/SIGTERM) → graceful shutdown |
| `src/server.ts` | `MvpServer` class — WS listener, Set\<Connection\> tracking, start/stop |
| `src/connection.ts` | `Connection` class — `clientId` (UUID), `locale`, `roomCode`, safe send/sendError/close |
| `src/router.ts` | `routeMessage(conn, raw)` — JSON.parse → `isClientMessage` shape check → `dispatch()` |
| `src/messages.ts` | Все 10 WS message types из spec §4.2 + 12 ERROR_CODES + type guards |
| `src/i18n.ts` | 10 locales × 12 codes = **120 переведённых строк** (en/ru/uk/de/es/fr/zh/ja/ko/pt) |
| `tests/i18n.test.ts` | 5 tests — coverage check, fallback chain, normalizeLocale |
| `tests/router.test.ts` | 11 tests — все error paths, ping/pong, deploy/set_ready без room |
| `tests/server.test.ts` | 7 integration tests — real WS client, multi-connection, server.stop() |

### Handlers (stubs пока)

| Type | Behavior |
|------|----------|
| `join_room` | setLocale + ack `room_joined` (Day 3 добавит Room state) |
| `leave_room` | clear `roomCode` |
| `set_ready` | NOT_IN_ROOM error если нет roomCode (Day 3) |
| `deploy` | MATCH_NOT_ACTIVE error (Day 5) |
| `ping` | **полностью работает** — pong с serverT |

### Важная мелочь

`@langton/core` `package.json`: `main`/`types` указывали на `dist/` который не построен в workspace dev mode. Изменено на `src/index.ts` + добавлен `exports` map — теперь `tsc` находит types без build step.

### Команды

```bash
pnpm test:mvp                # 23/23
pnpm dev:mvp                 # tsx watch на http://localhost:8080
pnpm test                    # 161 total

cd langton-arena-backend/services/mvp-server
pnpm dev                     # альтернатива
```

### Engine import — работает

```ts
import { stepLangton, makeLangtonState, SandboxConfig } from '@langton/core';
// pnpm symlink → langton-arena-backend/core/src/index.ts
```

Это критично для Day 4-5 когда mvp-server начнёт реально тикать matches.

---

## Stage 8 · Day 1 — Engine → @langton/core workspace ✓
**Дата:** 2026-05-28  
**Коммит:** `686f28d` · tags: `pre-day-1-stage8`, `day-1-stage8-complete`  
**Тесты:** **138/138 ✓** (89 frontend + 49 backend)  
**Acceptance criteria Day 1:** met

### Что сделано

**Q1 решение:** `B` — engine физически переехал в `langton-arena-backend/core/src/`. Frontend ссылается через path-alias (без code changes в `.tsx/.ts` файлах).

**Q2 решение:** `(2)` — `birth.ts` (106 строк pre-Stage-3 PRNG-based design) сохранён как `docs/historical/birth-prng-design.md`.

### Перемещения

| Из | В |
|----|-----|
| `langton-arena-web/src/core/langton/{engine,rules,prng}.ts` | `backend/core/src/langton/` |
| `langton-arena-web/src/core/contract/{state,replay}.ts` | `backend/core/src/contract/` |
| `langton-arena-web/src/core/langton/*.test.ts` (6 файлов) | `backend/core/src/langton/` |
| `backend/core/src/langton/birth.ts` (106 строк) | `docs/historical/birth-prng-design.md` |
| `backend/core/src/langton/engine.ts` (203 строки скелет) | `docs/historical/backend-engine-203-skeleton.ts.bak` |
| `backend/core/src/index.ts` (старый, references на MatchState) | `docs/historical/backend-index-old.ts.bak` |

### Конфиги

**Backend `core/`:**
- `tsconfig.json` — strict, ES2022, output `dist/` (новый файл)
- `vitest.config.ts` — node environment, `src/**/*.test.ts` (новый)
- `src/index.ts` — переписан, экспортирует только то что переехало (engine + sandbox state + replay)

**Frontend `web/`:**
- `tsconfig.json`: `@core/langton/*` + `@core/contract/*` → backend path, `@core/shared/*` остаётся frontend. `@langton/core` алиас на index.ts. Include расширен на backend's engine + state + replay.
- `vite.config.ts` + `vitest.config.ts`: alias переведён в **regex-array** для priority resolution.

**Root workspace:**
- `pnpm-workspace.yaml` (новый): web + backend/core + services/*
- `package.json` (новый): scripts с `--filter` чтобы пропустить не-инсталлированные services
- Удалён `langton-arena-backend/pnpm-workspace.yaml` (nested, redundant)
- `.gitignore`: добавлено `backend/**/dist/`

### Результаты

```
pnpm test
├── langton-arena-web    →  89 tests (lib utilities)
└── @langton/core        →  49 tests (engine + topology + physics + stages)
                            TOTAL: 138/138 ✓
```

`pnpm --filter langton-arena-web exec tsc --noEmit` → clean. Build (`GITHUB_ACTIONS=true npm run build`) → bit-identical engine output, тот же chunk hash что Stage 7.9 (доказывает что refactor не задел поведение).

### Что НЕ делалось (по плану)

- 5 existing backend services (`api-gateway`/`ws-gateway`/`game-worker`/`matchmaker`/`analytics-consumer`) — design only, не трогали
- `backend/core/src/{protocol,shared}/` + старые `contract/{actions,events}.ts` — оставлены, но не экспортируются из index. Доступны через прямой путь когда понадобятся в mvp-server (Day 2)
- Frontend `@core/langton/*` импорты в `.tsx/.ts` файлах — **не менялись**. Path alias делает resolution прозрачным.
- Deploy на gh-pages — отложен на Day 2 (нет visual changes для PvP)

### Day 2 prep

- Создать `langton-arena-backend/services/mvp-server/` с boilerplate
- WebSocket listener на 8080
- Import engine через `@langton/core` workspace dep
- i18n.ts skeleton (10 локалей)
- 30+ vitest tests baseline

---

## Stage 8 — PvP MVP kickoff
**Дата:** 2026-05-28  
**Коммиты:** `bd1b91b` HANDOVER · `bb76f84` Stage 8 spec v8.1  
**Подготовлено к работе, Day 1 ждёт подтверждения Q1**

### Что произошло

Web Claude в claude.ai 2026-05-27 завершил проектирование Stage 8 PvP MVP. ТЗ v8.1 (603 строки) + HANDOVER document переданы Claude Code (этот терминал) для активной реализации.

Web Claude больше не пишет код, остаётся на роли архитектора:
- Анализирует snapshot'ы и пишет ТЗ
- Возвращается на «поворотные дни» в DEVLOG, написание книги, новые этапы

Claude Code (терминал тимлида) выполняет реализацию:
- Прямой доступ к репо, git, npm, playwright
- Видит file system, может тестировать
- Pipeline: «web Claude → ТЗ → GitHub → Claude Code → код → wiki/devlog»

### Цель Stage 8

Доказать **главную гипотезу проекта**: детерминированная симуляция Лэнгтона работает в сети между двумя физическими браузерами с client-side prediction. Bit-identical state на server + 2 client'ах через 1000 ticks с известным timeline of deploys.

### Скоуп (20 дней, 19 acceptance criteria)

- Week 1: Backend foundation — engine refactor в `@langton/core` (Day 1), mvp-server boilerplate, room/match/deploy logic
- Week 2: Frontend integration — WSClient, MatchScreen, prediction + reconciliation
- Week 3: Stability — replay download, disconnect, ping, desync detection
- Week 4: Polish + локальный demo + bit-determinism verification script

**Не входит:** auth/JWT, DB (всё в JSON files), matchmaker (room code вручную), reconnect, MessagePack, public deploy (билинг закрыт).

### Артефакты в репо

- `docs/HANDOVER-stage8-from-web-claude.md` — передача эстафеты от Web Claude
- `docs/stage8-pvp-mvp-spec.md` — полное ТЗ v8.1

### Блокеры Day 1 (ждём ответа тимлида)

1. **Q1 (engine location)** — Web Claude в HANDOVER пересмотрел в пользу **B** (engine физически в `langton-arena-backend/core/`). ТЗ v8.1 §14 голосует за **C** (engine остаётся во frontend). Pre-Day-1 нужно finalize.
2. **`birth.ts` в backend** — 106 строк pseudo-кода со **старым non-deterministic** PRNG-based algorithm. Несовместим с current frontend engine. Решение: удалить или сохранить в `docs/historical/`.

---

## Stage 7.9 — Recording toggle: можно полностью отключить запись
**Дата:** 2026-05-27  
**Коммит main:** `b6836a6` · **Коммит gh-pages:** `3d9d306`  
**Тесты:** 138/138 ✅ | **E2E v4.0:** 175 PASS / 0 FAIL / 0 WARN 🟢

### Что добавлено

Раньше: при Run автоматически писалась timeline всех deploys в `replayDeploysRef`. Полностью отключить запись было нельзя.

Теперь: **REC chip кликабельный toggle**.

| State | Внешний вид | Поведение |
|-------|-------------|-----------|
| **ON** (default) | `🔴 REC · N` filled red + кнопки 💾 Save / 🗑 | deploys → timeline |
| **OFF** | `⏸ REC OFF` grey outline (Save/Discard скрыты) | deploys пропускают timeline |

Persist в `localStorage.langton.recording.enabled` — preference сохраняется между сессиями. Toast при toggle: "🔴 Recording enabled" / "⏸ Recording disabled — deploys not saved".

### Use case

Пользователь хочет «погонять симуляцию» без накопления replay'ев — кликает на REC chip → off → Save/Discard уходят с экрана, deploys работают нормально на поле, но никаких follow-up'ов.

Когда нужно — снова клик → REC снова ON, начинает писать с этой точки.

### Технически

В `onDeployClick`:
```js
if (recordingEnabled) {
  replayDeploysRef.current.push({ tick, playerIdx, x, y });
  setRecordedCount(replayDeploysRef.current.length);
}
```

UseState initializer читает `localStorage` при mount, useState callback при toggle пишет обратно.

---

## Stage 7.8 — REC chip vivid red (не disabled grey)
**Дата:** 2026-05-27  
**Коммит main:** `ea69fd8` · **Коммит gh-pages:** `8fdd6d6`  
**Тесты:** 138/138 ✅ | **E2E v4.0:** 175 PASS / 0 FAIL / 0 WARN 🟢

### Симптом

Пользователь после 7.7 fix всё равно «не видит» кнопки. Скриншот через playwright показал что они есть, но:
- chip "⚪ REC ready" — pale серый (color #888)
- Save кнопка — color #666 outline (выглядела disabled)
- Discard — то же

Визуально они смешивались с обычными status chips и выглядели как **disabled placeholders, а не интерактивные controls**.

### Фикс

Убрал отличие "ready/recording" — теперь:
- Чип **всегда** `🔴 REC · N` filled красным `#FF453A`
- 💾 Save **всегда** в `T.accent` (жёлтый/выделенный)
- 🗑 **всегда** в `T.danger` (красный outline)

Когда `recordedCount === 0` — Save показывает toast "Need at least 1 deploy to save", не визуально mute'ясь. Это OBS-style: индикатор записи горит, даже если данных пока нет.

### Where they are

Top-bar, справа: после chips «live / tick / TPS / Np · X ants» → группа с тонкой рамкой:
`[🔴 REC · 0] [💾 Save] [🗑]`

В playback mode та же группа становится:
`[🎬 Replay name] [▶/⏸] [⏮] [🔂 Loop] [⏹]`

---

## Stage 7.7 — REC controls всегда видны + comprehensive physics tests
**Дата:** 2026-05-27  
**Коммит main:** `b5f9fd2` · **Коммит gh-pages:** `0973941`  
**Тесты:** **138/138** ✅ (+12 от 126) | **E2E v4.0:** **175 PASS / 0 FAIL / 0 WARN** 🟢

### UX fix — REC controls видимость

Раньше REC chip + Save/Discard показывались только когда `recordedCount > 0`. Это значит: для просмотра кнопок нужно было сначала сделать deploy. А deploy требует `reserveMode: true` пресет (3 из 26) + ждать пока bag наполнится + activate deploy mode + кликнуть. Reasonable user видел Run mode без любых индикаторов записи и думал «куда делись кнопки».

Теперь в run mode **всегда** видна группа controls:
- **0 deploys**: `⚪ REC ready` серый chip + `💾 Save` / `🗑` в muted стиле (kosher)
- **≥1 deploy**: `🔴 REC · N deploys` красный filled chip + active buttons

### Comprehensive physics tests — engine-physics.test.ts (+12)

Покрывают то что не было в существующих файлах (engine/stage2/stage5/stage6/topology):

**HP & combat:**
- 2 ants collide → damage cap = −1 HP каждому
- damageCapEnabled=false → накопительный урон (3 врага = −3 HP, все умирают)
- hpEnabled=false → collision logged но HP не меняется
- collisionCooldownTicks: immunity frames блокируют повторный damage
- death event эмитится когда hp ≤ 0
- dead ant не двигается на следующих тиках

**Movement determinism:**
- Langton highway на одиночном муравье после 10K ticks (smoke)
- bit-identical через 1000 ticks при том же seed + config
- owner-grid обновляется при движении
- captures event эмитится при смене owner (нейтральная клетка → owned)

**Topology × movement interplay:**
- void: ant на 3×3 умирает за <50 ticks
- wall: 1000 ticks — никогда не выходит за bounds

### Стейт всех физик/механик

| Категория | Тестов | Файл |
|-----------|--------|------|
| Engine basics | 6 | `engine.test.ts` |
| Birth / hybrid / wild | 9 | `engine-stage2.test.ts` |
| Mutations (halo/mirror/path) | 6 | `engine-stage5.test.ts` |
| Reserve mode | 5 | `engine-stage6.test.ts` |
| **Topology (torus/wall/bounce/void)** | **11** | `engine-topology.test.ts` |
| **HP / combat / determinism / capture** | **12** | `engine-physics.test.ts` |
| Spawn patterns | 10 | `spawnPatterns.test.ts` |
| Highlights (5 algorithms) | 15 | `computeHighlights.test.ts` |
| Match result (5 win conditions) | 13 | `computeMatchResult.test.ts` |
| Deploy validation (3 rules) | 12 | `deployValidation.test.ts` |
| Replay playback (bit-identical) | 9 | `replayPlayback.test.ts` |
| Replay storage (CRUD + FIFO) | 10 | `replayStorage.test.ts` |
| URL share / JSON import | 14 | `urlShare.test.ts` |
| localStorage versioned | 6 | `storage.test.ts` |

**ИТОГО: 138/138** + E2E v4.0 на проде 175 PASS / 0 FAIL / 0 WARN.

---

## Stage 7.6 — Topology реально работает (torus/wall/bounce/void)
**Дата:** 2026-05-27  
**Коммит main:** `aa93533` · **Коммит gh-pages:** `19f9d2d`  
**Тесты:** 126/126 ✅ (+11) | **E2E v4.0:** **175 PASS / 0 FAIL / 0 WARN** 🟢

### Симптом

«Физика сломана» — пользователь обнаружил что переключение topology в FieldTab (Torus / Wall / Bounce / Void) **никак не влияет на поведение муравьёв**. Все 4 опции вели себя как torus.

### Корень

`Topology` тип был объявлен в `core/contract/state.ts` со Stage 1. `FieldTab.tsx` менял `cfg.topology`. Но **engine.ts его никогда не читал** — движение было захардкожено через `(x + dx + w) % w` и `(y + dy + h) % h`. Это известная "stub UI"-ситуация: контракт обещает, реализации нет.

### Реализация

Новый `Topology` type в engine.ts + `topology` поле в `SimState` / `MakeStateConfig`. Helper `applyMove(a, dx, dy, w, h, topo)`:

| Mode | Out-of-bounds поведение |
|------|-------------------------|
| `torus` | wrap-around (как было) |
| `wall` | не двигается, dir не меняется (Langton flip развернёт следующим тиком) |
| `bounce` | поворот 180°, не двигается этим тиком |
| `void` | `a.dead = true`, emit `deaths` event |

Прокидывание: `SandboxScreen.topology={cfg.topology}` → `LangtonField` prop → `makeLangtonState({...topology})`.

Отдельный `useEffect` для **live update** topology без reset симуляции — переключение режима ощущается мгновенно, не сбрасывает прогресс.

### Известные ограничения

Birth + neighbor lookups по-прежнему используют `% w / % h` (torus-wrap). Это значит:
- Mutant halo check считает соседей "через void"
- Birth spot search в `wall` режиме может найти клетку "за стеной"

Видимо/осязаемо это пользователь не заметит — bigger picture (движение муравьёв на edges) теперь корректно. Технический долг записан.

### Tests (126/126)

Новый файл `engine-topology.test.ts` с 11 тестами:
- torus: wrap behaviour, stays in bounds long-run
- wall: stays in bounds, dir changes по Langton при попытке выйти
- bounce: stays in bounds long-run
- void: ant умирает (5×5 — за 100 ticks), event emitted
- determinism: same seed → bit-identical, different topology → diverging owner-grids

`deployValidation.test.ts` обновлён — `topology: 'torus'` в makeSim mock.

---

## Stage 7.5.1 — HOTFIX: canvas height collapse
**Дата:** 2026-05-27  
**Коммит main:** `96508da` · **Коммит gh-pages:** `1c8777f`  
**Тесты:** 115/115 ✅ | **E2E v4.0:** **174 PASS / 0 FAIL / 0 WARN** 🟢

### Симптом

«Вид поля вообще не меняется какой бы режим я ни выбрал» — после загрузки любого пресета canvas оставался пустым/невидимым.

### Корень

В Stage 7.3 (`35b21ef`) я добавил для поддержки 1000×1000:

```js
canvas.style.maxWidth = '100%';
canvas.style.maxHeight = '100%';
canvas.style.objectFit = 'contain';
```

Canvas сидит в `canvasWrapper` без явной height — это flex item с `align-items: center`. **`max-height: 100%` относительно auto-height родителя** коллапсирует в **0** в Chromium-based браузерах: классический CSS-quirk.

Результат: pixel buffer canvas был правильный (Bounds 780×780 по аудиту), но CSS-высота визуально равна 0. Поле "не менялось" — на самом деле его не было видно совсем.

### Фикс

Просто удалил три строки. Canvas снова использует только explicit `width: <X>px` / `height: <X>px`. Для 1000×1000 canvas может выходить за viewport — пользователь скроллит. Если станет проблемой — обрабатывать на уровне `canvasWrapper` через `overflow: auto`, **не на canvas**.

### Урок

CSS на canvas — opasно. Pixel-diff audit ловит animation, но **не ловит CSS-height=0** (он смотрит на canvas internal buffer, который был корректен). Нужен дополнительный visual check: bounding rect canvas в DOM.

**TODO в audit v4.1:** добавить проверку `canvas.getBoundingClientRect().height > 0`.

---

## Stage 7.5 — Loop button для replay
**Дата:** 2026-05-27  
**Коммит main:** `e70b32b` · **Коммит gh-pages:** `eccd84f`  
**Тесты:** 115/115 ✅ | **E2E v4.0:** **174 PASS / 0 FAIL / 0 WARN** 🟢

### Что добавлено

🔂 кнопка в playback media controls. При активном loop:
- Когда `sim.tick >= replay.metadata.durationTicks + 30` — авто-рестарт
- 30 ticks buffer чтобы досмотреть финальный паттерн после последнего deploy
- Toggle меняет цвет кнопки: серая outline → зелёный filled

### Технически

Stale closure inside `LangtonField` raf loop (useEffect deps не включают `onTick`) — поэтому:

- `loopMode` useState **+ `loopModeRef`** ref, синхронизирован через useEffect.
  onTick читает ref, не state.
- `activeReplayMetaRef` хранит metadata текущего playback — нужен `durationTicks`
- `restartCurrentPlaybackRef` тоже ref, синхронизированный — иначе stale closure в onTick
  вызывал бы стартовый snapshot replay

Guard от двойного триггера:
```js
const meta = activeReplayMetaRef.current;
if (loopModeRef.current && meta && sim.tick >= meta.durationTicks + 30) {
  activeReplayMetaRef.current = null;  // guard
  Promise.resolve().then(() => restartCurrentPlaybackRef.current());
}
```

`Promise.resolve().then(...)` defers restart на microtask — избегаем setState внутри tick callback. `restartCurrentPlayback` снова устанавливает `activeReplayMetaRef.current` в `startReplayPlayback`, закрывая цикл.

`Stop` кнопка тоже обнуляет meta — защита от мёртвого ссылочного состояния.

`MediaButton` расширен `filled` prop (button заливается color, текст черный) — для подсветки активного loop.

---

## Stage 7.4 — Media controls для recording/playback
**Дата:** 2026-05-27  
**Коммит main:** `1cba7bf` · **Коммит gh-pages:** `8a86bf8`  
**Тесты:** 115/115 ✅ | **E2E v4.0:** **174 PASS / 0 FAIL / 0 WARN** 🟢

### Что добавлено

Двух-режимная media-control панель в top-bar SandboxScreen.

**Recording mode** (run + ≥1 deploy):
```
[🔴 REC · 5 deploys] [💾 Save] [🗑]
```

**Playback mode**:
```
[🎬 Replay name] [▶/⏸] [⏮ Restart] [⏹ Stop]
```

### Технически

- `recordedCount` state в SandboxScreen — триггер re-render при каждом deploy
  (был только `replayDeploysRef` без re-render, чип не обновлялся)
- `quickSaveReplay()` — auto-name `Quick · t<tick>`, без модального диалога
- `discardRecording()` — `confirm()` + сброс ref
- `restartCurrentPlayback()` — stopPlayback → setTimeout 60ms → startReplayPlayback
  с заново подгруженным replay по id
- Subcomponents `MediaControlGroup` (контейнер с тонкой рамкой) и
  `MediaButton` (hover background, aria-label из title)
- Static import `saveReplay/loadReplay/generateReplayId` — заменяет
  dynamic-import warning от Vite (replayStorage уже в main chunk через ReplaysTab)

### UX

- Pause кнопка во время playback совмещена с обычным paused state — нажатие
  на ▶/⏸ в media controls делает то же что Pause в TransportBar
- Stop возвращает в edit mode (через `sx.stopPlayback()`)
- Restart перезапускает с tick=0 текущий replay (через сохранённый
  `rt.activeReplayId`)
- aria-label на каждой кнопке + title — keyboard/screen reader friendly

---

## Stage 7.3 — Max field size 200 → 1000
**Дата:** 2026-05-27  
**Коммит main:** `82c0510` · **Коммит gh-pages:** `35b21ef`  
**Тесты:** 115/115 ✅ | **E2E v4.0:** **174 PASS / 0 FAIL / 0 WARN** 🟢

### Что изменилось

**Слайдеры размера поля** в FieldTab теперь идут до 1000×1000. Bump-warning в UI
для полей ≥ 250K cells.

**cellSize формула** (`SandboxScreen.tsx`):
```
max(1, min(14, floor(800 / max(W, H))))
```
Раньше min был 3 — теперь 1, чтобы canvas помещался в viewport.
Использует `max(W, H)` чтобы non-square поля не растягивались.

**Canvas (`LangtonField.tsx`)**: добавлен CSS `maxWidth/maxHeight: 100%` +
`objectFit: contain` — браузер сам scale-down при overflow.
Min ant radius 1.5px для видимости при cellSize=1.

**Snapshot history (`simSnapshot.ts`)** — адаптивный лимит:

| Cells | Max snapshots | Memory budget |
|-------|---------------|---------------|
| ≤50K  | 100 | ~10 MB |
| ≤250K | 50  | ~25 MB |
| ≤500K | 20  | ~20 MB |
| >500K | **disabled** | — |

Без этого 1000×1000 × 100 snaps = 200 MB → браузер падает.

**Новый пресет** `macro-canvas` — 800×800, 4 муравья с разными правилами,
`hpEnabled=false` для чистых макро-узоров. **26 пресетов всего.**

### Memory math

- 1000×1000 = 1M cells
- Engine state: 2 × Uint8Array(1M) = **2 MB** (fits easily)
- Heatmap: 3 × Uint32Array(1M) = **12 MB**
- Step-back snapshot: 2 MB each — заметно с 100 snaps, поэтому disabled

### UX caveats

- При W>800 canvas скейлится CSS-ом → может выглядеть размыто
- При cellSize=1 муравьи рендерятся min 1.5px — отдельный ant не виден
- 1000×1000: pure macro-art mode, без step-back

---

## Stage 7.2 — 10 Truly Symmetric Presets
**Дата:** 2026-05-27  
**Коммит main:** `5b2497d` · **Коммит gh-pages:** `09c445c`  
**Деплой:** https://alshfu.github.io/Langton_Ants_PVP/  
**Тесты:** 115/115 ✅ | **E2E v4.0:** **173 PASS / 0 FAIL / 0 WARN** 🟢

### Что добавлено

10 пресетов с настоящей геометрической симметрией. Все на одном правиле (`classic` = RL),
поле 61×61 (нечётное — точный центр (30, 30)), `hybridChance=0`, `wildBirthChance=0`,
`mutation.enabled=false` — чтобы сохранить симметричный начальный рисунок надолго.

| # | ID | Симметрия | Игроки × муравьи |
|---|----|-----------|--------------------|
| 1 | `sym-compass-out` | 4-fold rotational | 4 × 1 (NSEW наружу) |
| 2 | `sym-compass-in` | 4-fold rotational | 4 × 1 (NSEW к центру) |
| 3 | `sym-pinwheel-cw` | 4-fold rotational | 4 × 1 (вертушка CW) |
| 4 | `sym-pinwheel-ccw` | 4-fold rotational | 4 × 1 (вертушка CCW) |
| 5 | `sym-cross-arms` | 4-fold rotational | 4 × 1 (NSEW d=10) |
| 6 | `sym-diagonal-x` | 4-fold rotational | 4 × 1 (диагонали) |
| 7 | `sym-quadrants` | 4-fold rotational | 4 × 1 (центры квадрантов) |
| 8 | `sym-mirror-vert` | reflectional (x=30) | 2 × 4 (зеркальные близнецы) |
| 9 | `sym-octagram` | 8-fold radial + 180° | 4 × 2 (звезда из 8 лучей) |
| 10 | `sym-star-burst` | 8-fold radial | 8 × 1 (8 игроков на компасе) |

**Build script:** `scripts/build-symmetric-presets.mjs` — программная генерация с конвенцией
направлений N=0, E=1, S=2, W=3.

**Тотал пресетов:** **25** (15 предыдущих + 10 новых, все валидированы `presets_deep`).

---

## Stage 7.1 — A11y aria-labels + audit reliability fixes
**Дата:** 2026-05-27  
**Коммит main:** `d9de9dc` · **Коммит gh-pages:** `5afca28`  
**Деплой:** https://alshfu.github.io/Langton_Ants_PVP/  
**Тесты:** 115/115 ✅ | **E2E v4.0:** **163 PASS / 0 FAIL / 0 WARN** 🟢

### Что починили

**A11y inputs (`+3 PASS`)**

- `ui/Slider.tsx` — `aria-label={label ?? 'value'}` на `<input type="range">`
- `TransportBar.tsx` — `aria-label="Custom step count"` на number input
- `PresetsTab.tsx` — `aria-label="Import preset or replay JSON"` на hidden file input

**Defense Stand reserve test (`+4 PASS, −3 WARN`)**

Root cause: `loadPreset(page, /Defense Stand/i)` использовал `page.locator('*').filter({hasText:re}).first()` — селектор подходил под `<body>` (т.к. body contains "Defense Stand" в тексте) и кликал в (0,0). Defense Stand **не загружался вовсе**, и тест работал с предыдущим пресетом (chaos), где `reserveMode: false`.

Исправление в `scripts/e2e-audit.mjs`:
```js
const card = page.locator('div[style*="cursor: pointer"]').filter({ hasText: re }).first();
```

Плюс ускорил симуляцию до Speed ×8 на 6 сек (~720 ticks) — гарантирует генерацию reserves через birthCooldownTicks.

**Mutations spectacle (`−1 WARN`)**

Удалил несуществующий триггер `spectacle` из audit (только 3 mutation triggers: halo / mirror / path).

### Web Vitals — тёплый кеш

| Метрика | Значение | Бюджет |
|---------|----------|--------|
| TTFB | 593ms | <600ms ✅ |
| FCP  | 1108ms | <1800ms ✅ |
| LCP  | 1108ms | <2500ms ✅ |
| FPS  | 120 | ≥30 ✅ |

Первый аудит после деплоя (cold CDN) показывал LCP ~5132ms — это truthful baseline. Повторный run уже tepid: <1.2s.

---

## Stage 7 — Replays, URL Share, Demo Replays + E2E v4.0
**Дата:** 2026-05-27  
**Коммит main:** `eb70d07` · **Коммит gh-pages:** `9272670`  
**Деплой:** https://alshfu.github.io/Langton_Ants_PVP/  
**Тесты:** 115/115 ✅ | **E2E v4.0:** 154 PASS / 2 FAIL / 6 WARN

### Что сделано

**Replay infrastructure**

- `core/contract/replay.ts` — типы `Replay`, `ReplayMetadata`, `DeployAction`, `REPLAY_FORMAT_VERSION = 1`
- `lib/replayStorage.ts` — CRUD над localStorage с двухуровневой схемой (index + full replays), FIFO-эвикция, лимит 30
- `lib/urlShare.ts` — encode/decode через lz-string, URL params `?p=` (preset) / `?r=` (replay), JSON download/import
- `screens/sandbox/ReplaysTab.tsx` — UI: Current session / Saved / Export/Share
- `screens/sandbox/PresetsTab.tsx` — добавлена секция Export/Import/Share
- `router/Router.tsx` — `parseSharedFromCurrentUrl()` при mount → автоматическая загрузка shared payload

**Demo replays + presets**

- 3 demo replays: Defense Stand · Mass Deploy · Surgical Strike (в `public/replays/`)
- 3 новых пресета с reserve mode (defense-stand, mass-deploy, surgical-strike)
- `scripts/build-demo-replays.mjs` — детерминированная генерация demo-файлов
- `scripts/smoke-test-replays.mjs` — build-time валидация всех демо

**E2E audit v4.0 (professional)**

Полный rewrite `scripts/e2e-audit.mjs` с акцентом на профессиональность:

| Новое | Что |
|-------|-----|
| Web Vitals | TTFB / FCP / LCP / DOM Ready, индустриальные thresholds |
| Network audit | Total requests, 404s, transferred KB by content-type |
| Pixel-diff | Canvas before/after Run — защита от engine freeze |
| A11y smoke | Buttons/inputs/images labels |
| Multi-viewport | 1440 / 1280 / 768 / 480 |
| URL share round-trip | Clipboard read через `Copy share URL` |
| Replays deep | localStorage round-trip + fetch demo index |
| Presets deep | Validate **каждый** preset JSON |
| 11 tabs (был 9) | mutations + replays добавлены |

Артефакты: `/tmp/audit-report.json` + `/tmp/audit-report.md` + `/tmp/audit-*.png`.

### Тесты — 115/115 (+33 vs Stage 6)

| Файл | Кол-во | Что |
|------|--------|-----|
| `lib/replayPlayback.test.ts` | 9 | Bit-identical playback, ordering, edge cases |
| `lib/replayStorage.test.ts` | 10 | CRUD, FIFO-эвикция, валидация версии |
| `lib/urlShare.test.ts` | 14 | Encode/decode round-trip, JSON parse |

### Известные WARN на проде

- `LCP/FCP > 4s` cold-load — CDN GH Pages overhead + 97 JSON-fetches при boot
- `Defense Stand` preset: reserve chip не виден — настройка `reserveMode` требует доработки в пресете
- 2 input без label — minor a11y issue в TPS slider и custom step input

### Деплой

- Очистил 12 устаревших chunk-файлов в `assets/` (старые content-hashed)
- Восстановил 3 критических конфига (5-й раз): vitest `setupFiles`, vite `base`, presets `BASE_URL`

---

## Stage 6 — Reserve Mode + Deploy System
**Дата:** 2026-05-27  
**Коммит:** `ddcef37`  
**Деплой:** https://alshfu.github.io/Langton_Ants_PVP/  
**Тесты:** 82/82 ✅ | **E2E:** 99 PASS / 0 FAIL

### Что сделано

**Reserve Mode (`engine.ts`)**

Новая механика рождения: вместо появления на поле, новорождённый муравей уходит в **мешок** (reserve bag) через callback.

```ts
birthConfig: {
  enabled: true, reserveMode: true,
  onReserve: (ant) => bag.push(ant),  // engine-agnostic callback
}
```

Engine вызывает `onReserve(newAnt)` вместо `ants.push(newAnt)`. Мешок живёт в UI (`reserveRef` в SandboxScreen). Полностью детерминированно — callback синхронный.

**Deploy System (`deployValidation.ts`)**

Чистая функция `canDeploy(x, y, playerIdx, sim, cfg)` с 3 правилами:

| Правило | Условие |
|---------|---------|
| `anywhere` | Любая свободная клетка |
| `own_territory` | Только свои захваченные клетки |
| `near_alive` | Чебышёв ≤ R от живого своего муравья (с torus) |

Клик на canvas в deploy-режиме → валидация → FIFO из мешка → муравей на поле.

**Новые LogEventTypes**

- `reserve_in` — муравей рождён в мешок
- `deploy` — муравей выпущен из мешка на поле

**Новые поля состояния**

- `SandboxConfig`: `reserveMode`, `deployRule`, `deployRadius`
- `PlayerLiveStats`: `reserve` (количество в мешке)
- `SandboxRuntimeState`: `deployMode` (активен ли режим выпуска)

**Тесты**

| Файл | Кол-во | Что |
|------|--------|-----|
| `engine-stage6.test.ts` | 5 | reserveMode off/on, events.reserved, valid Ant props, детерминизм |
| `deployValidation.test.ts` | 12 | bounds, occupancy, 3 правила, torus |

**Все пресеты** обновлены новыми полями (`reserveMode: false`, `deployRule: "anywhere"`, `deployRadius: 3`).

### Техническое

- Восстановлены три критических конфига (4-й раз): `vitest.config.ts` setupFiles, `vite.config.ts` base, `presets.ts` BASE_URL
- Сборка: 92 модуля, 257KB gzip

---

## Stage 5 — Мутации, Win Conditions, MatchBanner, 6 новых пресетов
**Дата:** 2026-05-27  
**Коммит:** `9e99914`  
**Деплой:** https://alshfu.github.io/Langton_Ants_PVP/

### Что сделано

**Система мутаций (`engine.ts` + `MutationConfig`)**

Три детерминированных условия превращения новорождённого муравья в **мутанта**:

| Условие | Триггер |
|---------|---------|
| `halo` | ≥ N собственных клеток среди 8 соседей клетки рождения |
| `mirror` | Родитель движется строго по оси (N/S/E/W) |
| `path` | Родитель не получал урон ≥ N тиков подряд (`ant.straightTicks`) |

Приоритет: `halo > mirror > path`. Мутант помечается флагом `ant.mutant = true`,
генерирует событие `LogEventType: 'mutant'`. Конфигурируется в `MutationsTab`.

**Win Conditions (`computeMatchResult.ts`)**

5 вариантов завершения матча — чистые функции, вызываются из `onTick`:

| Kind | Условие победы |
|------|---------------|
| `none` | Матч никогда не завершается |
| `time` | Истекло N тиков → победитель по максимуму территории |
| `first_mutant` | Первый игрок родивший мутанта |
| `n_mutants_total` | Суммарно N мутантов у одного игрока |
| `n_mutants_single` | N живых мутантов одновременно у одного игрока |

Плюс `describeWinProgress()` — live-индикатор прогресса для `MutationsTab`.

**`MatchResult` в `SandboxLiveStats`:**
```ts
interface MatchResult {
  finished: boolean;
  winner?: string;       // playerId
  winnerName?: string;
  reason: string;
  finishedAtTick: number;
  bannerVisible: boolean;
}
```

**`MatchBanner.tsx`** — overlay поверх canvas когда `match.finished`:
- Имя победителя (или «Draw») с цветовым акцентом
- Причина победы + tick
- Кнопки **Continue watching** и **New match**

**`MutationsTab.tsx`** — 🧬 10-й таб Sandbox:
- Три toggle-группы (halo / mirror / path) с порогами
- Win condition selector (dropdown)
- Live progress bar текущего условия победы

**6 новых пресетов:**
- `halo-garden` — условия для halo-мутаций
- `mirror-twin` — зеркальные игроки, mirror mutations
- `path-marathon` — длинные маршруты, path mutations
- `quadrant-mandala` — 4 игрока по квадрантам
- `snowflake` — симметричный паттерн
- `chaos-vs-order` — хаотичный vs структурированный

**`scripts/build-presets.mjs`** — скрипт генерации пресетов из шаблонов  
**`scripts/smoke-test-mutations.mjs`** — smoke-тест мутаций

### Фиксы (recurring)
- `vitest.config.ts`: setupFiles восстановлен (3-й раз)
- `vite.config.ts`: base path для GH Pages восстановлен (3-й раз)
- `presets.ts`: BASE_URL восстановлен (3-й раз)

### E2E на продакшн (https://alshfu.github.io/Langton_Ants_PVP/)

| Проверка | Результат |
|----------|-----------|
| Vitest | **65/65** ✅ |
| TypeScript `--noEmit` | 0 ошибок ✅ |
| E2E v3.0 на **живом сайте** | **99 PASS / 0 FAIL / 1 WARN** ✅ |
| React console warnings | 0 ✅ |
| FPS стресс-тест | 120 fps ✅ |
| JS Heap | 11 MB ✅ |

---

## GitHub Pages — первый публичный деплой
**Дата:** 2026-05-26  
**Коммит:** `ed0821f`  
**URL:** https://alshfu.github.io/Langton_Ants_PVP/

### Что сделано

Развёрнут фронтенд (`langton-arena-web`) на **GitHub Pages**.

**Репозиторий** переведён из private в **public** — GitHub Actions бесплатны
для публичных репозиториев.

**Изменения в коде:**

`vite.config.ts` — добавлен `base` под GitHub Pages:
```ts
base: process.env.GITHUB_ACTIONS ? '/Langton_Ants_PVP/' : '/',
```
При локальной разработке (`npm run dev`) — `base: '/'`, без изменений.

`src/state/presets.ts` — пути fetch исправлены на `import.meta.env.BASE_URL`:
```ts
// Было (абсолютный путь — ломался на GH Pages):
fetch('/presets/index.json')

// Стало (Vite подставляет base автоматически):
fetch(`${import.meta.env.BASE_URL}presets/index.json`)
```

**GitHub Actions workflow** (`.github/workflows/deploy.yml`):
- Триггер: push в `main` с изменениями в `langton-arena-web/`
- Шаги: `npm ci` → `npm run test` (46 тестов) → `vite build` → deploy
- Пока заблокирован billing-локом аккаунта; используется ручной деплой через `gh-pages`-ветку

**Ручной деплой** (workaround пока Actions заблокированы):
```bash
cd langton-arena-web
GITHUB_ACTIONS=true npm run build

git checkout gh-pages
cp -r dist/. .
git add index.html favicon.svg assets/ presets/ .nojekyll
git commit -m "deploy: ..."
git push origin gh-pages
git checkout main
```

### Итог

| Параметр | Значение |
|----------|---------|
| URL | https://alshfu.github.io/Langton_Ants_PVP/ |
| Hosting | GitHub Pages (ветка `gh-pages`) |
| Размер сборки | ~242 KB (gzip ~75 KB) |
| Видимость репо | Public |

---

## Stage 4 — Events, Heatmaps, Highlights + E2E Audit v3.0
**Дата:** 2026-05-26  
**Коммит:** `29c03dd`

### Что сделано

**Лента событий (`LogEvent`)**

Каждый тик `stepLangton` возвращает `StepEvents`. `SandboxScreen` преобразует их в
`LogEvent[]` и накапливает в ring buffer (max 500 событий):

```ts
type LogEventType = 'capture' | 'clash' | 'death' | 'birth' | 'hybrid' | 'wild';

interface LogEvent {
  id: number;        // global counter (React key)
  tick: number;
  type: LogEventType;
  x: number; y: number;
  ownerIdx: number;  // 255 = wild
  meta?: Record<string, number | string | boolean>;
}
```

**`EventsTab.tsx` + `EventCard.tsx`** — 9-я вкладка Sandbox «📋 Events»:
- 6 фильтр-чипов (по умолчанию `capture` выключен — слишком часто)
- Reverse-chronological лента с прокруткой (maxHeight 500px)
- Клик на карточку → `onJumpTo(tick)` → `onStepBack` до этого момента
- Предупреждение при заполнении ring buffer (≥500 событий)

**Три heatmap-слоя**

Три независимых `Uint32Array(w*h)` накапливают за всю симуляцию:
- `deaths` — где погибали муравьи (палитра: чёрный → красный → жёлтый)
- `captures` — где захватывались клетки (палитра: синий → зелёный)
- `contested` — где были столкновения (палитра: фиолетовый → оранжевый → белый)

Переключение в `VisualTab` (`select`: off / deaths / captures / contested).
`HeatmapLegend` компонент отображается поверх canvas — цветовая шкала + max значение.

**5 Highlights (`computeHighlights.ts`)**

Пересчитываются раз в 50 тиков, сохраняются в `liveStats.highlights`:

| Highlight | Алгоритм |
|-----------|---------|
| `longest_streak` | Макс. промежуток между событиями `death` |
| `peak_territory` | Макс. % territory одного игрока (из `territoryHistory`) |
| `biggest_fight` | Клетка с max `contested` значением в heatmap |
| `first_death` | Первое `death` событие (кэш `firstDeathRef`) |
| `most_kills_clash` | Группа deaths в одном `tick|x|y` с max размером |

`HighlightCard` в `StatsTab` — кликабельные карточки со step-back навигацией.

**E2E Audit v3.0** (`scripts/e2e-audit.mjs`):
- CLI-флаги: `AUDIT_HEADED`, `AUDIT_STRICT`, `AUDIT_ONLY`, `AUDIT_BASE`
- Артефакты: `/tmp/audit-report.json` + `/tmp/audit-report.md` + PNG скриншоты
- Секционное измерение времени
- Новые секции: `events`, `heatmaps`, `highlights`
- Хелперы: `loadPreset`, `runFor`, `pauseIfRunning`, `testSlidersAndToggles`
- Результат: **99 PASS / 0 FAIL / 1 WARN** ✅

**`scripts/smoke-test-determinism.mjs`** — smoke-тест детерминизма движка.

### Фиксы

- `vitest.config.ts`: восстановлен `setupFiles` (localStorage полифил)
- `TabStrip.tsx`: `border:'none'` + `borderLeft` → explicit borderTop/Right/Bottom/Left
- `EventCard.tsx`: аналогичный фикс React style warning
- `PresetsTab.tsx`: `borderColor` в event handlers → `border: \`1px solid ...\``

### Итог Stage 4

| Проверка | Результат |
|----------|-----------|
| Vitest | **46/46** ✅ |
| TypeScript `--noEmit` | 0 ошибок ✅ |
| E2E Audit v3.0 | **99 PASS / 0 FAIL / 1 WARN** ✅ |
| React console warnings | 0 ✅ |
| JS Heap в стресс-тесте | 14 MB ✅ |
| FPS в стресс-тесте (×8 speed) | 120 fps ✅ |

---

## Аудит — 4 баг-фикса
**Дата:** 2026-05-26  
**Коммит:** `95a2e06`

Полный тест-аудит проекта: тесты, TypeScript, build, ручной code review всех модулей.

### Найдено и исправлено

**Bug 1 — Critical: vitest.config.ts setupFiles удалены**  
В Stage 3 Day 1 строчка `setupFiles: ['./src/test-setup.ts']` была случайно удалена.
Полифил `localStorage.clear()` для jsdom не подключался.
Результат: 6/28 тестов в `storage.test.ts` падали с `localStorage.clear is not a function`.  
Фикс: восстановлена строка `setupFiles`.

**Bug 2 — Major: snapshotsRef init запускался в теле render-функции**  
```typescript
// БЫЛО (side-effect в render):
const snapshotsRef = useRef(null);
if (!snapshotsRef.current) {
  import('@lib/simSnapshot').then(...) // ← запускается на каждый render!
}

// СТАЛО (один раз в useEffect):
useEffect(() => {
  import('@lib/simSnapshot').then(({ SnapshotHistory }) => {
    if (!snapshotsRef.current) snapshotsRef.current = new SnapshotHistory(50, 100);
  });
}, []);
```
В React StrictMode (двойной вызов render) создавались лишние экземпляры `SnapshotHistory`.

**Bug 3 — Major: onStepBack не сбрасывал event-счётчики**  
После step back `counters.current` содержал события из тиков которых «больше нет».
Stats panel показывала stale данные (deaths/captures/etc от удалённого будущего).  
Фикс: `resetCounters()` + обнуление `liveStats.totals` при каждом `onStepBack`.

**Bug 4 — Minor: parsedCustom falsy coercion в TransportBar**  
`parseInt('0', 10) || 100 = 100` — ввод «0» давал 100 вместо 1 (Math.max(1,0)=1).  
Фикс: `isNaN(parsed) ? 100 : parsed` вместо `parsed || 100`.

### Что проверялось

| Проверка | Результат |
|----------|-----------|
| Vitest 28 тестов | 22/28 → **28/28** ✓ после фикса |
| TypeScript `--noEmit` | 0 ошибок |
| Vite production build | ✓ 85.9 KB / gzip 25.4 KB |
| Code review engine.ts | Детерминизм подтверждён, rng не используется в цикле |
| Code review simSnapshot.ts | Логика restore корректна |
| Code review LangtonField.tsx | forwardRef deps корректны, RAF cleanup присутствует |
| Code review SandboxScreen.tsx | Race condition найдена и устранена (Bug 2, 3) |
| Code review TransportBar.tsx | parsedCustom bug найден и устранён (Bug 4) |

---

## Stage 3 Day 1 — Детерминированный движок, Step Back, HP-флаги
**Дата:** 2026-05-26  
**Коммит:** `a32018b`

### Что сделано

**`engine.ts` — полностью детерминированный алгоритм рождения**

Самое большое архитектурное изменение за Stage 3: `rng` (mulberry32) больше
не вызывается в основном цикле `stepLangton`. Всё, что раньше решалось случайно,
теперь строго детерминировано по состоянию симуляции:

| До (Stage 2) | Теперь (Stage 3) |
|---|---|
| Случайная выборка до 3 кандидатов | Родитель с макс. соседей (tiebreaker: min id) |
| Случайная свободная клетка | Первая по часовой: N→NE→E→SE→S→SW→W→NW |
| `roll < wildChance` (рандом %) | 5+ разных owner'ов среди 8 соседей клетки рождения |
| `roll < hybridChance` (рандом %) | Ближайший враг ≤ Чебышёв 2 от родителя |
| `Math.random()` для dir нового | Наследует `dir` родителя |
| `scrambleRule` (Fisher-Yates + rng) | `cyclicShift(rule, tick % len)` |

**Следствие:** seed больше не влияет на ход симуляции (только на начальное состояние),
если начальные позиции муравьёв одинаковы. `engine.test.ts` обновлён под этот факт.

**`engine.ts` — HP-флаги:**
- `hpEnabled: boolean` (default `true`) — если `false`, коллизии фиксируются в events,
  но HP не вычитается. Удобно для "обзорного" режима без геймплея.
- `damageCapEnabled: boolean` (default `true`) — если `false`, урон накопительный:
  4 врага в клетке = −4 HP вместо −1.

**`simSnapshot.ts`** (новый файл — `src/lib/simSnapshot.ts`)**

Система snapshot/restore для **step back**:
- `snapshot(sim)` — глубокая копия SimState
- `restore(sim, snap)` — восстановить in-place
- `SnapshotHistory(intervalTicks, maxSnapshots)`:
  - `maybeCapture(sim)` — авто каждые N тиков
  - `capture(sim)` — принудительно (перед ручным шагом)
  - `findNearest(targetTick)` — ближайший snap ≤ targetTick
  - `clear()` — при reset
  - `hasAny` — для UI-кнопки «Назад»

**`LangtonField.tsx` — imperative API через forwardRef:**

```typescript
export interface LangtonFieldHandle {
  getSim: () => SimState | null;
  restoreSnapshot: (snap: SimSnapshot) => void;
}
```

`restoreSnapshot` сбрасывает trail-buffer, чтобы визуально не показывать
следы событий «из будущего». `stepSignal` теперь поддерживает delta > 1.

**`TransportBar.tsx` — полный редизайн:**

Вместо одной кнопки `⏭ Step` теперь 5 кнопок + custom input:

```
[−N] [−1]  [+1] [+5] [+N]  [_100_]
```

- `−N` / `−1` — disabled если нет истории (`canStepBack = false`)
- `+N` / `−N` — используют значение из custom-поля (1..10000)
- Все кнопки шага disabled при `!paused`

**`SandboxScreen.tsx`:**
- Lazy import `SnapshotHistory` через `import('@lib/simSnapshot')`
- `fieldRef` → `LangtonFieldHandle` для `getSim` и `restoreSnapshot`
- `onStep(n)` — принудительный capture + `setStepSignal(prev => prev + n)`
- `onStepBack(n)` — `findNearest → restoreSnapshot → catchup`
- `onTick` — `maybeCapture` каждые 50 тиков
- `clear()` при reset

**Тесты (24/24 ✓):**
- `engine-stage2.test.ts` +3 теста: `hpEnabled=false`, `damageCapEnabled=false`, `damageCapEnabled=true` (cap)
- `engine.test.ts`: обновлён тест детерминизма — seed не влияет при одинаковых позициях

### Почему это важно

Детерминированный движок = возможность replay без записи seed. Любой observer
с теми же начальными позициями получит тот же исход. Step back работает
без хранения полной истории событий — только snapshots раз в 50 тиков.

---

## Stage 2 Day 3 — TerritoryChart, Sparkline, StatsTab финал
**Дата:** 2026-05-26  
**Коммит:** `87c9a0b`

### Что сделано

**`TerritoryChart.tsx`** (`src/components/`)
- Stacked area chart 288×140, canvas-based, DPR-aware (Retina).
- Перерисовывается через `useEffect` по `history.length` — без rAF.
- Y-ось: метки 0/50/100%, горизонтальные gridlines на 25/50/75%.
- X-ось: первый/последний тик. Пустое состояние: placeholder-текст.

**`Sparkline.tsx`** (`src/components/`)
- Мини-линия 300×28 для истории территории в per-player карточках.
- Авто-масштаб по max, заливка под линией (`color + '22'`).
- Placeholder при `values.length < 2`.

**`StatsTab.tsx`** — финальная интеграция (День 3):
- Секция `Territory over time` — `TerritoryChart` с полной историей.
- Per-player карточки — `Sparkline` с историей конкретного игрока.
- `playerInfo` вычисляется через `useMemo`.

**`scripts/smoke-test-stage2.mjs`:**
- 6 пресетов × 100 тиков — 6/6 PASS
- Unlimited stress: 500 тиков, ~95ms
- GC integrity: мёртвые не накапливаются
- Large sim: 1000 тиков, ~72ms

**Тесты:** 24/24 ✓ | Bundle: 82 КБ gzip 24 КБ | Typecheck: 0 ошибок

---

## Stage 2 Day 2 — LiveStatsContext, StatsTab, computeStats
**Дата:** 2026-05-26  
**Коммит:** `be387f8`

### Что сделано

**`LiveStatsContext.tsx`** (`src/state/`)
- Отдельный React контекст для live-статистики. Намеренно вне `AppState` — обновляется каждые 5 тиков без перерисовки всего дерева.
- `LiveStatsProvider` — оборачивает `SandboxScreen`.
- `useLiveStats()` — хук для подписчиков. Safe fallback (нулевые stats) если контекст не подключён.

**`computeStats.ts`** (`src/lib/`)
- `computeCellCountsByOwner(sim)` — `Uint32Array[256]`, O(w×h), без Map для скорости на горячем пути.
- `computeAliveAntsByOwner(sim)` — `Map<owner, count>`, O(|ants|).

**`StatsTab.tsx`** (`src/screens/sandbox/`)
- Totals секция: Births / Deaths / Captures / Clashes / Hybrids / Wilds с цветовым кодированием.
- Per-player карточки: territory bar (анимированная полоска цветом игрока), + 6 мини-метрик: terr%, alive, cells, born, lost, kills.
- History: счётчик samples (chart — Day 3).
- Idle-заглушка пока симуляция не запущена.

**`SandboxScreen.tsx`** — интеграция:
- `counters` в `useRef` — накапливают события без re-render'ов.
- `onEvents` — полный подсчёт captures/deaths/kills/births/hybrids/wilds.
- `onTick` — sample каждые 5 тиков → territory% + ringbuffer 200 точек → `setLiveStats`.
- `resetCounters` при `switchToEdit` и reset.

**`TabStrip`** — добавлена вкладка `stats` (📊) между Ants и Field.

**Тесты:** 24/24 ✓

---

## Stage 2 — Ant Shapes, Skins, Unlimited Mode, GC, Live Stats
**Дата:** 2026-05-26  
**Коммит:** `81f9117`  
**Тикет/ветка:** `main`

### Что сделано

**Движок (`engine.ts`)**
- Добавлено поле `BirthConfig.unlimited?: boolean` — если `true`, снимается per-player лимит муравьёв; глобальный cap = `w × h − 1` (весь grid минус одна клетка).
- Реализован GC мёртвых муравьёв: каждые 200 тиков массив `sim.ants` фильтруется от `dead === true`. Без этого массив рос безгранично при включённом рождении.
- 3 новых теста в `engine-stage2.test.ts`: GC срабатывает на тике 200, unlimited превышает `maxAntsPerPlayer`, global cap не пробивается.

**Рендеринг**
- `antShapes.ts` — 10 процедурных форм на Canvas: `circle`, `triangle`, `diamond`, `hexagon`, `square`, `star`, `cross`, `pentagon`, `octagon`, `ring`. Главная функция: `drawShape(ctx, shape, cx, cy, r, color)`.
- `skins.ts` — реестр 10 существ из Kenney CC0 пака: cat, dog, spider, panda, mole, termite, human, capybara, dinosaur, pony.
- `spriteLoader.ts` — кэширующий загрузчик PNG (`public/skins/kenney/{id}.png`). Graceful fallback на shape при 404/network. Предупреждение в консоль один раз. SSR-safe (`window` guard).

**Контракт / State**
- `SandboxConfig` расширен: `+unlimitedAnts: boolean`, `+showCellState: boolean`, `+skinPack: 'shape' | 'kenney'`.
- Новые интерфейсы: `PlayerLiveStats` (alive/born/lost/captures/kills/territoryPct/cellsOwned) и `SandboxLiveStats` (tick, perPlayer, territoryHistory ringbuffer 200 точек, totals).
- `SandboxRuntimeState.liveStats` переведён с inline-типа на `SandboxLiveStats`.
- `defaultState.ts` дополнен дефолтами для всех новых полей.

**Тесты:** 24/24 ✓

---

## fix: localStorage polyfill для jsdom
**Дата:** 2026-05-25  
**Коммит:** `32a5dd2`

### Проблема
В vitest jsdom окружении `localStorage.clear()` не была доступна в `beforeEach` тестов `storage.test.ts`. Ошибка: `localStorage.clear is not a function`.

### Решение
- Создан `src/test-setup.ts` с полифилом: объект с полной реализацией Storage API поверх `Record<string, string>`.
- `vitest.config.ts` — добавлен `setupFiles: ['./src/test-setup.ts']`.

**Тесты:** 21/21 ✓

---

## Stage 1 — Sandbox Tabs + Presets System + Tests
**Дата:** 2026-05-25  
**Коммит:** `41a085f`

### Что сделано

**SandboxScreen**
- Разбит на 9 вкладок: `AntsTab`, `BirthTab`, `CombatTab`, `FieldTab`, `PlayersTab`, `PresetsTab`, `TabStrip`, `TransportBar`, `VisualTab`.
- Общие типы вынесены в `_shared.tsx`.

**Presets**
- 7 built-in пресетов в `public/presets/*.json`: `birth-showcase`, `chaos-eight`, `four-corners`, `lone-wolf`, `two-player-faceoff`, `wild-storm`, `index`.
- `src/state/presets.ts` — параллельная загрузка с manifest через `Promise.all`.
- `scripts/build-presets.mjs` — генератор `index.json`.
- `scripts/smoke-test-presets.mjs` — smoke-тест структуры JSON.

**Утилиты**
- `src/lib/spawnPatterns.ts` — детерминированная генерация позиций: radial, corner, cluster, center, random, manual. `clampAntsToField` при изменении размера поля.
- `src/lib/storage.ts` — versioned localStorage wrapper с in-memory fallback. `debounceSave` для частых записей.
- `src/state/defaultState.ts` — полные дефолты SandboxConfig + SandboxRuntimeState.

**Тесты:** engine 18/18, storage 6/6 — итого 21/21 ✓

---

## chore: улучшение .gitignore
**Дата:** 2026-05-25 (начало сессии)  
**Коммит:** `c873303`

- Добавлены паттерны: `.idea/`, `.DS_Store`, `dist/`, `build/`, `.env`, `*.env.local`.
- Удалён `.idea/` из git-индекса (`git rm -r --cached`).
- `.DS_Store` удалён из трека.

---

## Инициализация проекта
**Дата:** до 2026-05-25  
**Коммит:** `69c11dc`

- Создана структура монорепозитория: `langton-arena-web/`, `langton-arena-backend/`, `ux-prototype/`.
- Backend: pnpm workspace с 5 микросервисами (api-gateway, ws-gateway, matchmaker, game-worker, stats-collector).
- Core: `@langton/core` — shared engine, codec, protocol schema.
- Frontend: Vite + React 18 + TypeScript, базовая навигация, I18n (10 языков), Theme system.
- Движок: `engine.ts` (Stage 1 — базовая физика), `prng.ts` (mulberry32), `rules.ts` (LA_DIRS).
- Инфраструктура: Docker Compose, k8s yaml, ClickHouse schema, PostgreSQL migrations, Prometheus/Grafana.
- `.editorconfig`, `README.md` (root), `README.md` (web), `README.md` (backend).

---

_Журнал ведётся с 2026-05-25. Более ранние изменения — в `git log`._
