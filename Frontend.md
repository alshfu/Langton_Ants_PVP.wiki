# Frontend

Два фронтенда в репозитории:

| Папка | Стек | Статус |
|-------|------|--------|
| `ux-prototype/` | Vanilla JSX, без сборки | Прототип v1, референс |
| `langton-arena-web/` | React 18 + Vite + TypeScript | **Актуальный** |

---

## langton-arena-web

### Структура

```
src/
├── main.tsx              ← Точка входа React
├── App.tsx               ← Корневой компонент
├── core/                 ← Копия shared game engine
│   ├── langton/          (engine, prng, rules, engine.test, engine-stage2.test)
│   ├── contract/         (AppState types / state.ts)
│   └── shared/           (skins, constants)
├── screens/              ← 10 экранов
│   └── sandbox/          ← 10 вкладок SandboxScreen
├── ui/                   ← Базовые UI-компоненты (Button, Slider, Eyebrow, …)
├── state/                ← AppState (React Context) + LiveStatsContext
├── theme/                ← Темизация
├── i18n/                 ← Локализация
├── router/               ← Роутинг
├── components/           ← LangtonField, TerritoryChart, Sparkline, antShapes, HeatmapLegend
└── lib/                  ← Утилиты (simSnapshot, computeStats, computeHighlights, heatmapColors, spriteLoader, storage, spawnPatterns)
```

### Алиасы путей (vite.config.ts)

```ts
'@'          → src/
'@core'      → src/core/
'@theme'     → src/theme/
'@i18n'      → src/i18n/
'@state'     → src/state/
'@ui'        → src/ui/
'@screens'   → src/screens/
'@router'    → src/router/
'@lib'       → src/lib/
'@components'→ src/components/
```

---

## Экраны

| Файл | Экран |
|------|-------|
| `MenuScreen.tsx` | Главное меню |
| `MatchmakingScreen.tsx` | Поиск матча, очередь |
| `LobbyScreen.tsx` | Лобби перед матчем |
| `MatchScreen.tsx` | Live HUD во время матча |
| `ResultScreen.tsx` | Итоги, XP/SR дельты |
| `ProfileScreen.tsx` | Профиль — свой или чужой по `?user=ID`, ELO/W-L-D, recent matches |
| `LeaderboardScreen.tsx` | 🏆 Top players by ELO, pagination 25/page, click row → profile |
| `SandboxScreen.tsx` | Песочница (web-only), mobile-aware (column layout + horizontal TabStrip ≤720px) |
| `SettingsScreen.tsx` | Настройки (8 категорий) |
| `ChangelogScreen.tsx` | Список изменений |
| `CreditsScreen.tsx` | Авторы |

---

## SandboxScreen — вкладки

Разбит на **11 вкладок** (`src/screens/sandbox/`):

| Файл | Вкладка | Назначение |
|------|---------|-----------|
| `PlayersTab.tsx` | 👥 Players | Игроки, цвета, правила |
| `AntsTab.tsx` | 🐜 Ants | Список муравьёв, параметры |
| `StatsTab.tsx` | 📊 Stats | Live-статистика, TerritoryChart, Sparkline, Highlights |
| `EventsTab.tsx` + `EventCard.tsx` | 📋 Events | Лента событий с фильтром и step-back |
| `FieldTab.tsx` | ⬜ Field | Размер поля, сетка, trail |
| `CombatTab.tsx` | ⚔️ Combat | HP-флаги, damageCapEnabled |
| `BirthTab.tsx` | ✚ Birth | Рождение, unlimited, лимиты + **Reserve & Deploy** (Stage 6) |
| `MutationsTab.tsx` | 🧬 Mutations | **Stage 5**: mutation conditions + win condition + live progress |
| `VisualTab.tsx` | ✨ Visual | Скины, формы, цвет фона, heatmap mode |
| `PresetsTab.tsx` | ★ Presets | Built-in пресеты (16 шт.), Export/Import/Share (Stage 7) |
| `ReplaysTab.tsx` | 🎬 Replays | **Stage 7**: запись, сохранение, воспроизведение, share |
| `TransportBar.tsx` | — | Нижняя панель управления (вне вкладок) |

**Тесты:** 115/115 (vitest). **E2E v4.0:** 154 PASS на продакшне.

---

## AppState

Единый источник состояния через React Context:

```ts
// src/state/AppStateProvider.tsx
const AppStateContext = createContext<AppState>(defaultState)
```

Структура состояния (10 под-состояний):

```ts
interface AppState {
  menu:        MenuState
  matchmaking: MatchmakingState
  lobby:       LobbyState
  match:       MatchState        // live сетка, муравьи, HP, события
  result:      ResultState
  reward:      RewardState
  tutorial:    TutorialState
  profile:     ProfileState
  sandbox:     SandboxState
  settings:    SettingsState
}
```

---

## LiveStatsContext

Отдельный React-контекст для live-статистики. **Намеренно** не часть AppState
(чтобы не вызывать ре-рендер всего дерева на каждый тик):

```typescript
// src/state/LiveStatsContext.tsx
<LiveStatsProvider>
  <SandboxScreen />
</LiveStatsProvider>

// Использование:
const { liveStats, setLiveStats } = useLiveStats();
```

Структура данных — `SandboxLiveStats` из [`state.ts`](./API-state).

---

## LangtonField — Canvas компонент

**Путь:** `src/components/LangtonField.tsx`

Canvas-компонент с imperative API через `forwardRef`.

### Props

```typescript
export interface LangtonFieldProps {
  w: number;  h: number;        // размер поля в клетках
  cellSize: number;             // пикселей на клетку
  ants: AntConfig[];            // конфигурация муравьёв
  palette: string[];            // цвета по owner-index
  shapes?: AntShapeId[];        // форма каждого игрока
  skinPack?: 'shape' | string;  // 'shape' = процедурная, иначе — Kenney-скин
  tps?: number;                 // тиков в секунду (default: 12)
  paused?: boolean;
  seed?: number;
  collisionCooldownTicks?: number;
  /** Stage 3: false → HP не вычитается, муравьи неуязвимы. */
  hpEnabled?: boolean;
  /** Stage 3: false → урон накопительный. */
  damageCapEnabled?: boolean;
  birthConfig?: BirthConfig | null;
  showGrid?: boolean;
  showTrail?: boolean;
  showCellState?: boolean;
  antScale?: number;
  bg?: string;
  stepSignal?: number;          // каждые +N → N шагов вперёд
  onEvents?: (ev: StepEvents) => void;
  onTick?: (sim: SimState) => void;
  editMode?: boolean;
  selectedAntId?: string | null;
  onCellClick?: (x, y) => void;
  onCellContextMenu?: (x, y) => void;
  onCellWheel?: (x, y, delta) => void;
}
```

### LangtonFieldHandle (imperative API)

```typescript
export interface LangtonFieldHandle {
  /** Получить текущий SimState (ссылка, не копия). */
  getSim: () => SimState | null;
  /** Восстановить sim из snapshot (для step back). */
  restoreSnapshot: (snap: SimSnapshot) => void;
}
```

```typescript
// Использование:
const fieldRef = useRef<LangtonFieldHandle>(null);

<LangtonField ref={fieldRef} ... />

// Получить состояние:
const sim = fieldRef.current?.getSim();

// Откатить до snapshot:
fieldRef.current?.restoreSnapshot(nearest);
```

> `restoreSnapshot` также сбрасывает trail-buffer, чтобы не показывать
> визуальные следы событий которых «ещё не было».

### stepSignal

```typescript
// Шаг вперёд на N тиков:
setStepSignal(prev => prev + N);

// LangtonField вычисляет delta = current - prev и делает delta шагов.
// delta <= 0 игнорируется (step back обрабатывается через restoreSnapshot).
```

---

## TransportBar

**Путь:** `src/screens/sandbox/TransportBar.tsx`

Нижняя панель управления симуляцией.

### Props

```typescript
interface TransportBarProps {
  onStep: (n: number) => void;      // шаг вперёд на N тиков
  onStepBack?: (n: number) => void; // шаг назад на N тиков
  onRun: () => void;                // переход из edit в run
  canStepBack?: boolean;            // есть ли история для отката
}
```

### Элементы управления

```
[▶ Play / ⏸ Pause]  |  step: [−N] [−1] [+1] [+5] [+N] [__100__]
|  [↺ Reset] [⟳ Re-roll]  seed: 42
|  ×: [0.25] [0.5] [1] [2] [4] [8] [16] [32] [64]
|  TPS [====] · 12
[Reset all]
```

- Кнопки `−N` и `−1` неактивны если `!canStepBack`
- Кнопки шага неактивны во время воспроизведения (`!paused`)
- Поле ввода custom (1..10000 тиков) — для `+N` и `−N`

---

## Темизация

```ts
// src/theme/tokens.ts
export const tokens = {
  colors: { bg, surface, text, accent, danger, success, ... },
  spacing: { xs, sm, md, lg, xl },
  radius:  { sm, md, lg, full },
  shadow:  { sm, md, lg },
}
```

Темы: `dark` | `light` | `high-contrast` | `colorblind-deuteranopia` | `colorblind-protanopia` | `colorblind-tritanopia`

---

## Локализация

```ts
// src/i18n/translations.ts
export const translations = {
  en: { 'menu.play': 'Play', ... },
  ru: { 'menu.play': 'Играть', ... },
  // + uk, de, es, fr, zh, ja, ko, pt
}
```

---

## Тестирование

```bash
cd langton-arena-web
npm run test        # vitest + jsdom, 82 теста
```

Тесты:
- `src/core/langton/engine.test.ts` — детерминизм, HP, damage cap (6 тестов)
- `src/core/langton/engine-stage2.test.ts` — GC, unlimited, HP-флаги (9 тестов)
- `src/core/langton/engine-stage5.test.ts` — mutation conditions (6 тестов)
- `src/core/langton/engine-stage6.test.ts` — reserve mode, determinism (5 тестов)
- `src/lib/spawnPatterns.test.ts` — детерминированная генерация координат (10 тестов)
- `src/lib/storage.test.ts` — localStorage с fallback (6 тестов)
- `src/lib/computeHighlights.test.ts` — 5 highlight-алгоритмов (15 тестов)
- `src/lib/computeMatchResult.test.ts` — 5 win conditions (13 тестов)
- `src/lib/deployValidation.test.ts` — canDeploy 3 правила (12 тестов)

---

## Связанные страницы

- [`Game-Engine`](./Game-Engine) — архитектура движка
- [`API-engine`](./API-engine) — интерфейсы SimState, StepEvents, makeLangtonState
- [`API-simSnapshot`](./API-simSnapshot) — snapshot / restore
- [`API-state`](./API-state) — SandboxConfig, SandboxLiveStats
- [`API-antShapes`](./API-antShapes) — процедурные формы
- [`API-skins`](./API-skins) — Kenney CC0 скины
- [`API-spriteLoader`](./API-spriteLoader) — загрузка PNG спрайтов
- [`API-computeStats`](./API-computeStats) — computeCellCountsByOwner, computeAliveAntsByOwner
- [`API-LiveStatsContext`](./API-LiveStatsContext) — React-контекст live-статистики
- [`API-EventsTab`](./API-EventsTab) — лента событий, EventCard, ring buffer
- [`API-HeatmapLegend`](./API-HeatmapLegend) — HeatmapLegend overlay, HighlightCard
- [`API-computeHighlights`](./API-computeHighlights) — 5 highlight-алгоритмов
- [`API-deployValidation`](./API-deployValidation) — canDeploy, 3 правила (anywhere/own_territory/near_alive)
- [`API-heatmapColors`](./API-heatmapColors) — цветовые палитры для heatmap overlay
- [`API-computeMatchResult`](./API-computeMatchResult) — 5 win conditions, MatchResult
- [`API-MutationsTab`](./API-MutationsTab) — MutationsTab UI + MatchBanner overlay
