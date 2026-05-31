# 🐜 Langton Arena — Wiki

> Многопользовательская PvP-игра на основе клеточного автомата Лэнгтона.  
> 2–10 игроков захватывают территорию на общей сетке в реальном времени.

🚀 **Живое приложение:** [alshfu.com](https://alshfu.com/) _(Stage 12.1 — mobile-first, PWA-installable, 0 overflow/0 small taps)_

![Stage](https://img.shields.io/badge/stage-12.1_mobile_audit_clean-brightgreen?style=flat-square)
![Tests](https://img.shields.io/badge/tests-534%2F535_(web343%2Bsrv191%2F192)-brightgreen?style=flat-square)
![Grids](https://img.shields.io/badge/grids-square_%7C_triangle_%7C_hexagonal-blue?style=flat-square)
![E2E](https://img.shields.io/badge/E2E_v4.0-129%2F131_PASS-brightgreen?style=flat-square)
![Mobile](https://img.shields.io/badge/mobile_audit-0_overflow_0_small_taps-brightgreen?style=flat-square)
![Vitals](https://img.shields.io/badge/LCP-1836ms-yellow?style=flat-square)
![Field](https://img.shields.io/badge/max_field-1000%C3%971000-blue?style=flat-square)
![Presets](https://img.shields.io/badge/presets-26-blue?style=flat-square)
![Tabs](https://img.shields.io/badge/sandbox_tabs-11-blue?style=flat-square)
![Mobile](https://img.shields.io/badge/PWA-installable-brightgreen?style=flat-square)

---

## 📚 Архитектура и руководства

| Страница | Описание |
|----------|----------|
| [[User-Manual]] | 📖 **Полный мануал пользователя** — все кнопки, вкладки, функции со скриншотами |
| [[Getting Started]] | Установка, запуск, быстрый старт |
| [[Architecture]] | Обзор архитектуры системы |
| [[Backend Services]] | 5 микросервисов подробно |
| [[Frontend]] | React-клиент, экраны, стейт |
| [[Game Engine]] | Симуляция муравья, детерминизм, PRNG |
| [[WebSocket Protocol]] | Сообщения, MessagePack, схема |
| [[Database Schema]] | PostgreSQL, Redis, ClickHouse |
| [[Matchmaking]] | ELO/SR алгоритм, expanding window |
| [[Replay System]] | Формат реплеев, запись, share — Stage 7 |
| [[Deployment]] | Docker Compose, Kubernetes |
| [[E2E-Audit]] | Playwright audit v4.0 — 27 секций, Web Vitals, pixel-diff |
| [[Contributing]] | Как участвовать в разработке |

---

## 🔬 API Reference — Frontend

### Движок и физика

| Страница | Файл | Описание |
|----------|------|----------|
| [[API-engine]] | `core/langton/engine.ts` | `Ant`, `SimState`, `BirthConfig`, `makeLangtonState`, `stepLangton` |

### Контракт состояния

| Страница | Файл | Описание |
|----------|------|----------|
| [[API-state]] | `core/contract/state.ts` | `AppState`, `SandboxConfig`, `PlayerLiveStats`, `SandboxLiveStats`, все типы |

### Рендеринг и визуал

| Страница | Файл | Описание |
|----------|------|----------|
| [[API-antShapes]] | `components/antShapes.ts` | 10 процедурных форм Canvas: `drawShape`, `ShapeId` |
| [[API-skins]] | `core/shared/skins.ts` | Реестр `KENNEY_SKINS`, интерфейс `CreatureSkin` |
| [[API-spriteLoader]] | `lib/spriteLoader.ts` | `getSprite`, `skinIdForPlayer`, `_clearSpriteCache` |

### Утилиты

| Страница | Файл | Описание |
|----------|------|----------|
| [[API-spawnPatterns]] | `lib/spawnPatterns.ts` | `generateAnts`, `clampAntsToField`, 5 паттернов |
| [[API-storage]] | `lib/storage.ts` | `load`, `save`, `remove`, `debounceSave` — versioned localStorage |
| [[API-computeStats]] | `lib/computeStats.ts` | `computeCellCountsByOwner`, `computeAliveAntsByOwner` |
| [[API-simSnapshot]] | `lib/simSnapshot.ts` | `snapshot`, `restore`, `SnapshotHistory` — step back механика |

### Статистика и UI

| Страница | Файл | Описание |
|----------|------|----------|
| [[API-LiveStatsContext]] | `state/LiveStatsContext.tsx` | `LiveStatsProvider`, `useLiveStats` — отдельный контекст live-stats |
| [[API-StatsTab]] | `screens/sandbox/StatsTab.tsx` | Вкладка 📊 Stats: totals, per-player карточки, sparkline, highlights |
| [[API-TerritoryChart]] | `components/TerritoryChart.tsx` | Stacked area chart 288×140, canvas-based |
| [[API-Sparkline]] | `components/Sparkline.tsx` | Мини-линия истории территории в per-player карточке |

### Stage 4 — Events, Heatmaps, Highlights

| Страница | Файл | Описание |
|----------|------|----------|
| [[API-EventsTab]] | `screens/sandbox/EventsTab.tsx` + `EventCard.tsx` | Вкладка 📋 Events: ring buffer событий, фильтр, step-back по клику |
| [[API-HeatmapLegend]] | `components/HeatmapLegend.tsx` + `HighlightCard.tsx` | Легенда heatmap overlay + карточка highlight в StatsTab |
| [[API-computeHighlights]] | `lib/computeHighlights.ts` | 5 алгоритмов: longest_streak, peak_territory, biggest_fight, first_death, most_kills_clash |
| [[API-heatmapColors]] | `lib/heatmapColors.ts` | Цветовые палитры deaths/captures/contested; `heatmapColor`, `heatmapLegendStops` |

### Stage 5 — Mutations, Win Conditions, Match Result

| Страница | Файл | Описание |
|----------|------|----------|
| [[API-computeMatchResult]] | `lib/computeMatchResult.ts` | 5 win conditions + `describeWinProgress`; `MatchResult`, `WinCondition` |
| [[API-MutationsTab]] | `screens/sandbox/MutationsTab.tsx` + `MatchBanner.tsx` | Вкладка 🧬 Mutations + overlay победителя |

### Stage 6 — Reserve Mode + Deploy System

| Страница | Файл | Описание |
|----------|------|----------|
| [[API-deployValidation]] | `lib/deployValidation.ts` | `canDeploy` — 3 правила (anywhere/own_territory/near_alive), чистая функция |

### Stage 7 — Replays, URL Share, Demo Replays

| Страница | Файл | Описание |
|----------|------|----------|
| [[API-replay]] | `core/contract/replay.ts` | `Replay`, `ReplayMetadata`, `DeployAction`, `REPLAY_FORMAT_VERSION` |
| [[API-replayStorage]] | `lib/replayStorage.ts` | `saveReplay`, `loadReplay`, FIFO-эвикция, `REPLAYS_LIMIT=30` |
| [[API-urlShare]] | `lib/urlShare.ts` | LZ-string encode/decode + JSON download/import |
| [[API-ReplaysTab]] | `screens/sandbox/ReplaysTab.tsx` | 🎬 Replays вкладка: record/save/play + Export/Share |

### Stage 9.6 — Google OAuth + session JWT

| Страница | Файл | Описание |
|----------|------|----------|
| [[API-auth]] | `mvp-server/src/auth.ts` + `authApi.ts` + `web/lib/auth.ts` + `state/AuthContext.tsx` | HS256 JWT, Google verify, REST endpoints, React provider, AuthChip |

### Stage 11 — Leaderboards + Profile

| Страница | Файл | Описание |
|----------|------|----------|
| [[API-leaderboard]] | `mvp-server/src/leaderboardApi.ts` + `web/lib/leaderboard.ts` | `GET /api/leaderboard?limit&offset&minMatches` → rank-sorted users + W/L/D + verified flag |
| [[API-userProfile]] | `mvp-server/src/userApi.ts` + `web/lib/userProfile.ts` | `GET /api/user/:id` + `/matches` — без PII (email/sub/deviceId), outcome для запрошенного user |

### Stage 12 — Mobile-first interface

| Страница | Файл | Описание |
|----------|------|----------|
| [[API-useIsMobile]] | `web/lib/useIsMobile.ts` | Reactive hook на `innerWidth ≤720` — resize + orientationchange |

---

## 📓 Журнал изменений

| Страница | Описание |
|----------|----------|
| [[Devlog]] | Хронологический девлог всех обновлений и доработок |

---

## 🗂 Структура репозитория

```
Langton_Ants_PVP/
├── ux-prototype/          ← Vanilla JSX прототип v1 (референс)
├── langton-arena-web/     ← React клиент v2 (Vite + TypeScript) — актуальный фронт
└── langton-arena-backend/ ← Бэкенд monorepo (5 микросервисов)
```

## ⚡ Быстрый старт

```bash
# Фронт
cd langton-arena-web && npm install && npm run dev
# → http://localhost:5173

# Бэкенд
cd langton-arena-backend
docker-compose -f infra/docker/docker-compose.dev.yml up -d
pnpm install && pnpm migrate && pnpm dev
```

## 🛠 Стек

**Фронт:** React 18 · Vite · TypeScript · Canvas API · WebSocket  
**Бэкенд:** Node.js · TypeScript 5 · Fastify · pnpm workspaces  
**БД:** PostgreSQL 16 · Redis 7 · ClickHouse  
**Инфра:** Docker · Kubernetes · Prometheus · Grafana
