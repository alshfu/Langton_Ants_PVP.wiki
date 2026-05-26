# API: computeMatchResult.ts

**Путь:** `langton-arena-web/src/lib/computeMatchResult.ts`

Чистые функции для детекции победы. 5+1 типов win conditions.
Вызываются в `SandboxScreen` из `onTick` каждый тик.

---

## Типы из `state.ts`

```ts
export interface MutationConfig {
  enabled: boolean;
  // Halo: ≥ N собственных клеток среди 8 соседей клетки рождения
  haloEnabled: boolean;
  haloMinNeighbors: number;   // 4..8, default 6
  // Mirror: точка рождения симметрична через врага в радиусе R
  mirrorEnabled: boolean;
  mirrorRadius: number;        // 1..4, default 2
  // Path: родитель ≥ N тиков без урона подряд
  pathEnabled: boolean;
  pathStraightTicks: number;   // 3..30, default 10
}

export type WinConditionKind =
  | 'none'
  | 'time'
  | 'first_mutant'
  | 'n_mutants_total'
  | 'n_mutants_single'
  | 'survival';

export interface WinCondition {
  kind: WinConditionKind;
  threshold: number;  // N для time / n_mutants_total / n_mutants_single
}

export interface MatchResult {
  finished: boolean;
  winnerId?: string;
  winnerName?: string | null;
  reason: string;
  finishedAtTick: number;
  bannerVisible: boolean;
}
```

**`PlayerLiveStats` — Stage 5 поля:**
```ts
mutants: number;       // Всего мутантов рождённых игроком
mutantsAlive: number;  // Живых мутантов прямо сейчас
```

---

## Win Conditions

| Kind | Условие победы | Использует |
|------|---------------|-----------|
| `none` | Матч никогда не завершается | — |
| `time` | ≥ N тиков → победитель по max `territoryPct` | `threshold` |
| `first_mutant` | Первый игрок у кого `mutants > 0` | — |
| `n_mutants_total` | Первый игрок набравший `mutants ≥ N` | `threshold` |
| `n_mutants_single` | Первый с `mutantsAlive ≥ N` одновременно | `threshold` |
| `survival` | Остался один живой игрок (все остальные с `alive === 0`) | — |

---

## Главная функция

### `computeMatchResult(args)` → `MatchResult`

```ts
export function computeMatchResult(args: {
  currentTick: number;
  winCondition: WinCondition;
  perPlayer: Record<string, PlayerLiveStats>;
  players: Array<{ id: string; name: string }>;
  prevMatch: MatchResult;
}): MatchResult
```

- Если `prevMatch.finished === true` — возвращает `prevMatch` без изменений
- Если `winCondition.kind === 'none'` — всегда возвращает не-финишный result
- Иначе — проверяет соответствующее условие, возвращает обновлённый `MatchResult`

**Использование в SandboxScreen:**
```ts
// В onTick:
const newMatch = computeMatchResult({
  currentTick: sim.tick,
  winCondition: state.sandbox.winCondition,
  perPlayer: liveStats.perPlayer,
  players: state.sandbox.players,
  prevMatch: liveStats.match,
});
if (newMatch.finished && !liveStats.match.finished) {
  setLiveStats(prev => ({ ...prev, match: newMatch }));
}
```

---

### `describeWinProgress(winCondition, perPlayer, players)` → `string`

Возвращает строку текущего прогресса для live-индикатора в `MutationsTab`.

```ts
export function describeWinProgress(
  winCondition: WinCondition,
  perPlayer: Record<string, PlayerLiveStats>,
  players: PlayerRef[],
): string
```

Примеры возвращаемых строк:
- `"time: 342 / 1000 ticks"`
- `"first_mutant: P1=0 P2=0"`
- `"n_mutants_total: P1=2/5 P2=1/5"`
- `"n_mutants_single: max alive = 0/3"`
- `"survival: 3 players alive"`

---

## Мутации в движке (`engine.ts`)

Каждый рождённый муравей проверяется на mutation conditions:

### Halo condition
```ts
// Если среди 8 соседей клетки рождения ≥ haloMinNeighbors клеток того же owner:
const ownNeighbors = count8Neighbors(birthCell, ownerIdx, grid);
if (ownNeighbors >= cfg.haloMinNeighbors) → mutant
```

### Mirror condition
```ts
// Если родитель движется строго по оси И есть враг в радиусе mirrorRadius:
if (parent.dir % 2 === 0 && hasEnemyInRadius(parent, mirrorRadius)) → mutant
```

### Path condition
```ts
// ant.straightTicks — инкрементируется каждый тик без урона, сбрасывается при damage:
if (parent.straightTicks >= cfg.pathStraightTicks) → mutant
```

**Приоритет:** `halo > mirror > path`  
Мутант: `ant.mutant = true`, генерирует `LogEvent { type: 'mutant' }`.

---

## Тесты

`src/lib/computeMatchResult.test.ts` (216 строк):
- `computeMatchResult`: все 5 видов условий, idempotency при finished=true, draw detection
- `describeWinProgress`: форматирование строк

`src/core/langton/engine-stage5.test.ts` (188 строк):
- Mutation off by default
- Halo condition: правильный порог, нет мутаций без достаточного количества соседей
- Path condition: straightTicks инкрементируется/сбрасывается
- Приоритет halo > mirror > path

---

## Связанные страницы

- [`API-MutationsTab`](./API-MutationsTab) — UI для MutationConfig + WinCondition
- [`API-state`](./API-state) — `MutationConfig`, `WinCondition`, `MatchResult`, `PlayerLiveStats`
- [`Game-Engine`](./Game-Engine) — мутации в контексте цикла тика
- [`Frontend`](./Frontend) — SandboxScreen, StatsTab
