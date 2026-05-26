# API: state.ts

**Путь:** `langton-arena-web/src/core/contract/state.ts`

Полный контракт типов AppState для web-клиента. Sandbox v2 (Stage 1–2).
Является источником истины для UI — бэкенд использует расширенную версию из
`langton-arena-backend/docs/interface-contract.md`.

---

## Навигационные типы

### `ScreenId`

```typescript
export type ScreenId =
  | 'menu' | 'matchmaking' | 'lobby' | 'match' | 'result'
  | 'profile' | 'sandbox' | 'settings' | 'credits' | 'changelog';
```

### `LocaleCode`

```typescript
export type LocaleCode = 'en' | 'ru' | 'uk' | 'de' | 'es' | 'fr' | 'zh' | 'ja' | 'ko' | 'pt';
```

---

## Пользователь

### `User`

```typescript
export interface User {
  id:       string;  // UUID
  username: string;
  colorId:  number;  // индекс в палитре цветов
  level:    number;
  sr:       number;  // Skill Rating
}
```

---

## Sandbox — конфигурация

### `SpawnPattern`

```typescript
export type SpawnPattern = 'radial' | 'corner' | 'random' | 'cluster' | 'center' | 'manual';
```

### `Topology`

```typescript
export type Topology = 'torus' | 'wall' | 'bounce' | 'void';
```

| Значение | Поведение на краю |
|----------|-------------------|
| `torus` | Телепортация на противоположный край |
| `wall` | Муравей останавливается у стены |
| `bounce` | Муравей отражается |
| `void` | Муравей погибает |

### `SandboxMode`

```typescript
export type SandboxMode = 'edit' | 'run';
```

---

### `SandboxAntConfig`

```typescript
export interface SandboxAntConfig {
  id:           string;          // 'p{i}_a{j}' или 'manual_{seq}'
  x:            number;
  y:            number;
  dir:          0 | 1 | 2 | 3;  // 0=N, 1=E, 2=S, 3=W
  ruleOverride: string | null;   // null → берётся player.ruleId
}
```

---

### `SandboxPlayerConfig`

```typescript
export interface SandboxPlayerConfig {
  id:           string;
  name:         string;
  color:        string;        // CSS hex, e.g. '#e74c3c'
  ruleId:       string;        // ID правила из реестра
  startHp:      number;
  spawnPattern: SpawnPattern;
  antCount:     number;        // игнорируется при spawnPattern='manual'
  ants:         SandboxAntConfig[];
}
```

---

### `SandboxConfig`

```typescript
export interface SandboxConfig {
  // ── Field ──────────────────────────────────────────────
  width:    number;
  height:   number;
  topology: Topology;
  bgColor:  string;    // CSS hex
  showGrid: boolean;

  // ── Players ────────────────────────────────────────────
  players: SandboxPlayerConfig[];

  // ── Combat ─────────────────────────────────────────────
  hpEnabled:              boolean;
  damageCapEnabled:       boolean;
  collisionCooldownTicks: number;

  // ── Birth ──────────────────────────────────────────────
  birthEnabled:       boolean;
  birthMinNeighbors:  number;
  birthCooldownTicks: number;
  maxAntsPerPlayer:   number;
  hybridChance:       number;  // [0..1]
  wildBirthChance:    number;  // [0..1]

  /** Stage 2: снять лимит per-player; cap = width × height − 1. */
  unlimitedAnts: boolean;

  // ── Visual ─────────────────────────────────────────────
  showGlow:            boolean;
  showTrails:          boolean;
  showHpDots:          boolean;
  showDirectionArrows: boolean;

  /** Stage 2: показывать state-grid поверх territory. */
  showCellState: boolean;

  /** Stage 2: 'shape' = процедурные формы; 'kenney' = PNG спрайты. */
  skinPack: 'shape' | 'kenney';

  antScale:    number;  // множитель размера муравья, default 1.0
  trailDecay:  number;  // скорость угасания следа [0..1]

  // ── Control ────────────────────────────────────────────
  baseTps:         number;  // base ticks-per-second
  speedMultiplier: number;  // умножитель TPS
  seed:            number;  // seed для PRNG
}
```

---

## Stage 2: Live Stats

### `PlayerLiveStats`

```typescript
export interface PlayerLiveStats {
  alive:        number;  // живых муравьёв сейчас
  born:         number;  // всего рождено за run
  lost:         number;  // всего погибших за run
  captures:     number;  // захваченных клеток за run
  kills:        number;  // убитых вражеских муравьёв
  territoryPct: number;  // % территории от общей площади поля
  cellsOwned:   number;  // абсолютное число клеток
}
```

### `SandboxLiveStats`

```typescript
export interface SandboxLiveStats {
  tick: number;

  /** Статистика per-player. Key = SandboxPlayerConfig.id */
  perPlayer: Record<string, PlayerLiveStats>;

  /** История territoryPct, ringbuffer 200 точек. */
  territoryHistory: Array<{
    tick:     number;
    byPlayer: Record<string, number>;  // playerID → territoryPct
  }>;

  /** Глобальные счётчики за весь run. */
  totals: {
    births:   number;
    deaths:   number;
    captures: number;
    clashes:  number;   // коллизий (клеток с конфликтом)
    hybrids:  number;
    wilds:    number;
  };
}
```

---

## Runtime и пресеты

### `SandboxRuntimeState`

```typescript
export interface SandboxRuntimeState {
  mode:           SandboxMode;
  paused:         boolean;
  activePlayerId: string | null;  // выбранный игрок в UI
  selectedAntId:  string | null;  // выбранный муравей
  liveStats:      SandboxLiveStats;
}
```

### `UserPreset`

```typescript
export interface UserPreset {
  id:        string;
  name:      string;
  createdAt: number;   // Date.now()
  config:    SandboxConfig;
}
```

Хранится в `localStorage` через `storage.ts` (`save/load<UserPreset[]>('userPresets')`).

### `BuiltinPreset`

```typescript
export interface BuiltinPreset {
  id:          string;
  name:        string;
  category:    'builtin';
  description: string;
  tags:        string[];
  author:      string;
  config:      SandboxConfig;
}
```

Загружается из `public/presets/*.json`.

---

## Корневое состояние

### `AppState`

```typescript
export interface AppState {
  currentScreen:   ScreenId;
  user:            User;
  locale:          LocaleCode;
  themeId:         string;
  sandbox:         SandboxConfig;
  sandboxRuntime:  SandboxRuntimeState;
  userPresets:     UserPreset[];
}
```

`AppState` управляется через `AppStateProvider` / `useAppState` hook.

---

## Связанные модули

- [`defaultState.ts`](https://github.com/alshfu/Langton_Ants_PVP/blob/main/langton-arena-web/src/state/defaultState.ts) — начальные значения всех полей
- [`engine.ts`](./API-engine) — `BirthConfig`, `SimState` (runtime-представление)
- [`spawnPatterns.ts`](./API-spawnPatterns) — `SpawnPattern`, `SandboxAntConfig`
- [`storage.ts`](./API-storage) — персистентность `UserPreset[]`
