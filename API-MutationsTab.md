# API: MutationsTab + MatchBanner

**Пути:**
- `langton-arena-web/src/screens/sandbox/MutationsTab.tsx`
- `langton-arena-web/src/components/MatchBanner.tsx`

---

## MutationsTab

**10-й таб Sandbox** — `🧬 Mutations`.  
Конфигурация mutation conditions и win condition. Live-индикатор прогресса.

### Структура вкладки

```
┌─────────────────────────────────┐
│ Mutations (master toggle)       │
│  [ON/OFF]                       │
├─────────────────────────────────┤
│ Halo condition       [toggle]   │
│  Min neighbors       [4..8]     │
├─────────────────────────────────┤
│ Mirror condition     [toggle]   │
│  Mirror radius       [1..4]     │
├─────────────────────────────────┤
│ Path condition       [toggle]   │
│  Straight ticks      [3..30]    │
├─────────────────────────────────┤
│ Win condition        [select]   │
│  none / time / first_mutant     │
│  n_mutants_total / n_mutants_single │
│  survival                       │
│  Threshold N         [slider]   │
├─────────────────────────────────┤
│ Progress                        │
│  "time: 342 / 1000 ticks"       │
└─────────────────────────────────┘
```

### Зависимости

- `useAppState` → `state.sandbox.mutation`, `state.sandbox.winCondition`
- `useLiveStats` → `stats.match`, `stats.perPlayer` (для прогресса)
- `describeWinProgress()` из `computeMatchResult.ts`
- `sx.patchSandbox({ mutation: ... })` / `sx.patchSandbox({ winCondition: ... })`

### Win condition — threshold

Показывается только если `kind ∈ ['time', 'n_mutants_total', 'n_mutants_single']`:

| Kind | Slider range | Label |
|------|-------------|-------|
| `time` | 100..5000 | Ticks |
| `n_mutants_total` | 1..20 | Total mutants |
| `n_mutants_single` | 1..10 | Simultaneous mutants |

---

## MatchBanner

**Путь:** `src/components/MatchBanner.tsx`

Полупрозрачный overlay поверх canvas при `match.finished && match.bannerVisible`.

### Props

```ts
interface MatchBannerProps {
  match: MatchResult;
  onContinue: () => void;  // bannerVisible = false (finished остаётся)
  onReset: () => void;     // switchToEdit() — полный сброс
}
```

### Внешний вид

```
┌──────────────────────────────────────────────────┐
│                                                  │
│             🏆  Player 1  wins                   │  ← цвет игрока
│                                                  │
│    Time limit · Player 1 leads with 42.3%        │
│                tick 1000                         │
│                                                  │
│    [ Continue watching ]  [ New match ]          │
│                                                  │
└──────────────────────────────────────────────────┘
```

- Абсолютный overlay `position: 'fixed'` поверх всего
- Draw (все eliminated): текст «Draw — all eliminated»
- Цвет акцента берётся из `state.sandbox.players[winnerIdx].color`

### Использование в SandboxScreen

```tsx
{liveStats.match.finished && liveStats.match.bannerVisible && (
  <MatchBanner
    match={liveStats.match}
    onContinue={() => setLiveStats(prev => ({
      ...prev,
      match: { ...prev.match, bannerVisible: false },
    }))}
    onReset={switchToEdit}
  />
)}
```

---

## Пресеты Stage 5

13 пресетов (7 обновлены + 6 новых):

| Пресет | Описание | Mutation |
|--------|----------|---------|
| `halo-garden` | Плотные колонии → halo mutations | Halo |
| `mirror-twin` | Зеркальные игроки по оси | Mirror |
| `path-marathon` | Длинные маршруты без урона | Path |
| `quadrant-mandala` | 4 игрока по квадрантам | — |
| `snowflake` | Симметричный паттерн 6 игроков | — |
| `chaos-vs-order` | Хаотичный vs структурированный | Mixed |

---

## Связанные страницы

- [`API-computeMatchResult`](./API-computeMatchResult) — алгоритмы win conditions
- [`API-state`](./API-state) — `MutationConfig`, `WinCondition`, `MatchResult`
- [`Game-Engine`](./Game-Engine) — mutation conditions в движке
- [`Frontend`](./Frontend) — SandboxScreen, StatsTab
