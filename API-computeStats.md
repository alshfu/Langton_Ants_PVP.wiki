# API: computeStats.ts

**Путь:** `langton-arena-web/src/lib/computeStats.ts`

Чистые функции для подсчёта статистики из `SimState`. Без React, без side effects.
Оптимизированы для горячего пути — вызываются каждые 5 тиков в `onTick`.

---

## Функции

### `computeCellCountsByOwner(sim)`

```typescript
export function computeCellCountsByOwner(sim: SimState): Uint32Array
```

Подсчитывает количество клеток, принадлежащих каждому owner.

**Возвращает:** `Uint32Array` длиной 256 — индекс = owner-код, значение = количество клеток.

| Индекс | Owner |
|--------|-------|
| `0` | Нейтральные клетки |
| `1..N` | Игрок с индексом `i-1` |
| `255` | Wild |

**Сложность:** O(w × h) — один проход по `sim.owner` Uint8Array.

**Почему массив, не Map:** на горячем пути `Uint32Array[i]++` в несколько раз быстрее `Map.get/set`.

```typescript
const counts = computeCellCountsByOwner(sim);
// Клеток у игрока 0:
const player0Cells = counts[1];     // owner-код = playerIndex + 1
// Нейтральных:
const neutral = counts[0];
// Wild:
const wild = counts[255];
```

---

### `computeAliveAntsByOwner(sim)`

```typescript
export function computeAliveAntsByOwner(sim: SimState): Map<number, number>
```

Подсчитывает живых муравьёв по owner (0-based playerIndex).

**Возвращает:** `Map<owner, count>` — только для owner'ов у которых есть живые муравьи.

**Сложность:** O(|sim.ants|) — проход по всем муравьям, `dead` пропускаются.

```typescript
const alive = computeAliveAntsByOwner(sim);
const player1Alive = alive.get(1) ?? 0;
```

---

## Использование в SandboxScreen

```typescript
// В onTick (каждые 5 тиков):
const cellCounts  = computeCellCountsByOwner(sim);
const aliveByOwner = computeAliveAntsByOwner(sim);
const totalCells   = sim.w * sim.h;

cfg.players.forEach((p, pi) => {
  const cells = cellCounts[pi + 1] ?? 0;
  const pct   = cells / totalCells;
  perPlayer[p.id] = {
    ...accumulated,
    alive:        aliveByOwner.get(pi) ?? 0,
    cellsOwned:   cells,
    territoryPct: pct,
  };
});
```

---

## Связанные модули

- [`engine.ts`](./API-engine) — `SimState` (поля `owner: Uint8Array`, `ants: Ant[]`)
- [`state.ts`](./API-state) — `PlayerLiveStats`, `SandboxLiveStats`
- `SandboxScreen.tsx` — вызывает обе функции в `onTick`
