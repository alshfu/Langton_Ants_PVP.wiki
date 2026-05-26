# API: computeHighlights.ts

**Путь:** `langton-arena-web/src/lib/computeHighlights.ts`

Набор чистых функций для вычисления **5 highlights** — «самых ярких моментов» симуляции.
Вызывается в `SandboxScreen` раз в 50 тиков (в `onTick`-коллбэке).
Результат сохраняется в `liveStats.highlights` и отображается в `StatsTab`.

---

## Типы из `state.ts`

```ts
export type HighlightType =
  | 'longest_streak'
  | 'peak_territory'
  | 'biggest_fight'
  | 'first_death'
  | 'most_kills_clash';

export interface Highlight {
  id: string;
  type: HighlightType;
  tickStart: number;     // Tick для step-back по клику
  tickEnd?: number;
  title: string;
  description: string;
  ownerIdx?: number;     // Привязка к игроку (для цвета точки)
  value: number;         // Числовое значение для сортировки
  x?: number;            // Координаты на канвасе (если применимо)
  y?: number;
}
```

---

## Функции

### `computeLongestStreak(events, currentTick)` → `Highlight | null`

Находит **самую длинную серию тиков без смертей**.

```ts
export function computeLongestStreak(
  events: LogEvent[],
  currentTick: number,
): Highlight | null
```

- Анализирует все события типа `'death'`, сортирует по tick
- Вычисляет промежутки: 0→first_death, между смертями, last_death→currentTick
- Если смертей нет — возвращает `null`
- `type: 'longest_streak'`, `value: maxStreakLength`

---

### `computePeakTerritory(history, players)` → `Highlight | null`

Находит **пиковый % территории** одного игрока за всё время.

```ts
export function computePeakTerritory(
  history: SandboxLiveStats['territoryHistory'],
  players: PlayerRef[],
): Highlight | null
```

- Перебирает `territoryHistory` — массив `{tick, byPlayer: Record<playerId, pct>}`
- Находит игрока и тик с максимальным значением `pct`
- `type: 'peak_territory'`, `value: peakPct` (0..1)

---

### `computeBiggestFight(heatmap)` → `Highlight | null`

Находит **клетку с максимальным числом столкновений** по contested heatmap.

```ts
export function computeBiggestFight(heatmap: {
  w: number;
  h: number;
  contested: Uint32Array;
  maxContested: number;
}): Highlight | null
```

- Сканирует `heatmap.contested[y * w + x]` до нахождения `maxContested`
- Детерминировано: берёт первую по row-major order
- Если `maxContested === 0` → `null`
- `type: 'biggest_fight'`, `value: maxContested`, содержит `x, y`

---

### `computeFirstDeath(cachedFirstDeath, events, players)` → `Highlight | null`

Находит **первое событие смерти**.

```ts
export function computeFirstDeath(
  cachedFirstDeath: LogEvent | null,
  events: LogEvent[],
  players: PlayerRef[],
): Highlight | null
```

- Использует `cachedFirstDeath` из `firstDeathRef` для O(1) доступа
- Fallback: `events.find(e => e.type === 'death')`
- `type: 'first_death'`, `value: first.tick`, содержит `x, y`

---

### `computeMostKillsInClash(events)` → `Highlight | null`

Находит **clash с максимальным числом смертей** в одном тике/клетке.

```ts
export function computeMostKillsInClash(events: LogEvent[]): Highlight | null
```

- Группирует события `'death'` по ключу `tick|x|y`
- Берёт группу с максимальным размером
- Возвращает `null` если нет группы с ≥2 deaths
- `type: 'most_kills_clash'`, `value: deathCount`

---

### `computeAllHighlights(args)` → `Highlight[]`

Главная функция — **вычисляет все 5 highlights** за один вызов.

```ts
export function computeAllHighlights(args: {
  events: LogEvent[];
  cachedFirstDeath: LogEvent | null;
  history: SandboxLiveStats['territoryHistory'];
  players: PlayerRef[];
  heatmap: { w, h, contested: Uint32Array, maxContested: number };
  currentTick: number;
}): Highlight[]
```

- Вызывает все 5 функций, фильтрует `null`
- Возвращает массив из 0..5 highlights

**Использование в SandboxScreen:**

```ts
// Раз в 50 тиков в onTick:
if (sim.tick % 50 === 0) {
  const highlights = computeAllHighlights({
    events: eventsRef.current,
    cachedFirstDeath: firstDeathRef.current,
    history: liveStats.territoryHistory,
    players: state.sandbox.players,
    heatmap: heatmapRef.current,
    currentTick: sim.tick,
  });
  setLiveStats(prev => ({ ...prev, highlights }));
}
```

---

## Тесты

`src/lib/computeHighlights.test.ts` — 187 строк, покрывает:
- `computeLongestStreak`: пустой массив, одна смерть, несколько смертей, текущий streak длиннее
- `computePeakTerritory`: пустая история, одна запись, несколько игроков
- `computeBiggestFight`: нет данных, все нули, один пик
- `computeFirstDeath`: нет смерти, кэшированная, из массива
- `computeMostKillsInClash`: нет deaths, одна смерть, несколько в разных тиках, tie-группа

---

## Связанные страницы

- [`API-state`](./API-state) — `Highlight`, `HighlightType`, `LogEvent`, `SandboxLiveStats`
- [`API-heatmapColors`](./API-heatmapColors) — цветовые шкалы для `contested` heatmap
- [`API-EventsTab`](./API-EventsTab) — лента событий (источник `events`)
- [`Frontend`](./Frontend) — `SandboxScreen`, `StatsTab`
