# Game Engine

Ядро игры — детерминированная симуляция клеточного автомата Лэнгтона с поддержкой
нескольких игроков, захвата территории, HP и рождения муравьёв.

**Расположение:**
- `langton-arena-backend/core/src/langton/` — канонический источник
- `langton-arena-web/src/core/langton/` — копия для клиентского предсказания

---

## Правило Лэнгтона

Классическое правило:
1. Муравей смотрит на цвет текущей клетки
2. Если **белая** → повернуть направо, покрасить в чёрный, шагнуть вперёд
3. Если **чёрная** → повернуть налево, покрасить в белый, шагнуть вперёд

В Langton Arena расширено:
- Произвольные строковые правила (`'RL'`, `'LLRR'`, `'RLLR'`, …) — каждый символ соответствует одному состоянию клетки
- Клетки окрашиваются в цвет владельца
- Захват клетки противника → столкновение → HP

---

## Фазы одного тика (`stepLangton`)

```
1. Движение   — каждый живой муравей: повернуть → покрасить → шагнуть
2. Коллизии   — группы ≥2 разных игроков в одной клетке → damage (если hpEnabled)
3. Рождение   — если birthConfig.enabled: детерминированный spawn
4. GC         — каждые 200 тиков: удалить мёртвых из sim.ants
```

---

## PRNG — Seeded Random

Используется только для **инициализации**. Начиная со **Stage 3** — не задействован в основном цикле.

```ts
// prng.ts
export function mulberry32(seed: number) {
  return function(): number {
    seed |= 0; seed = seed + 0x6D2B79F5 | 0
    let t = Math.imul(seed ^ seed >>> 15, 1 | seed)
    t = t + Math.imul(t ^ t >>> 7, 61 | t) ^ t
    return ((t ^ t >>> 14) >>> 0) / 4294967296
  }
}
```

Seed матча хранится в PostgreSQL → одинаковое начальное состояние = одинаковый ход симуляции.

---

## Полностью детерминированный алгоритм рождения (Stage 3)

До Stage 3 использовался PRNG для: выбора родителя, свободной клетки, решения wild/hybrid.
Начиная со Stage 3 — всё детерминировано по состоянию симуляции:

### Выбор родителя
Муравей с **максимальным** числом собственных клеток среди 8 соседей.  
Tiebreaker: наименьший `id` (строковое сравнение) → стабильность между запусками.

### Клетка рождения
Первая свободная по **часовой стрелке** начиная с севера:

```
N(0,-1) → NE(1,-1) → E(1,0) → SE(1,1) → S(0,1) → SW(-1,1) → W(-1,0) → NW(-1,-1)
```

Если все 8 заняты — рождение пропускается.

### Wild-муравей
**Условие:** 5+ разных `owner`-значений среди 8 соседей клетки рождения.  
Правило: `cyclicShift(rule, tick % rule.length)` — сдвиг на tick позиций влево.  
`'RLR'.cyclicShift(1)` → `'LRR'`

### Hybrid-муравей
**Условие:** ближайший (Чебышёв ≤ 2) вражеский муравей.  
Tiebreaker: наименьший `id`. Правило: `mixRules(parent.rule, other.rule)` (≤ 6 символов).  
**Приоритет:** Wild > Hybrid.

### Направление новорождённого
Наследует `dir` родителя (не рандомизируется).

---

## HP-флаги (Stage 3)

| Флаг | Тип | Дефолт | Описание |
|------|-----|--------|----------|
| `hpEnabled` | `boolean` | `true` | Если `false` — коллизии фиксируются, но HP не меняется |
| `damageCapEnabled` | `boolean` | `true` | Если `false` — урон накопительный: n врагов = −n HP |

**Обзорный режим** (`hpEnabled = false`): муравьи бессмертны, клетки всё равно захватываются.
Полезно для демонстрации паттернов без игровой механики.

---

## Детерминизм — гарантии

| Гарантия | Реализация |
|----------|-----------|
| Нет `Math.random()` | `mulberry32` только при init, не в цикле |
| Нет float-арифметики | Только целые числа в логике |
| Стабильный порядок обработки | Владельцы сортируются по id перед рождением |
| Детерминированный выбор родителя | Max соседей + min id |
| Детерминированная клетка рождения | Часовая стрелка |
| Детерминированный wild | 5+ owner'ов в соседях |
| Детерминированный hybrid | Ближайший враг |
| Replay bit-identical | `Replay` восстанавливает config + deploys → same outputs ([[Replay-System]]) |

Проверяется тестами:
- `engine.test.ts` / `engine-stage2.test.ts` — core determinism
- `engine-stage5.test.ts` — mutations determinism
- `engine-stage6.test.ts` — reserve mode determinism
- `replayPlayback.test.ts` — end-to-end replay correctness

---

## GC и память

```typescript
// Каждые 200 тиков:
if (sim.tick % 200 === 0) {
  sim.ants = ants.filter((a) => !a.dead);
}
```

Без GC массив `ants` рос бы безгранично при включённом рождении.
Мёртвые муравьи сохраняются до GC для корректного событийного учёта в тике.

---

## Step Back (Snapshot System)

Для функции **откатить тик назад** в Sandbox используется `SnapshotHistory`:

```typescript
// src/lib/simSnapshot.ts
const history = new SnapshotHistory(intervalTicks=50, maxSnapshots=100);

// Каждые 50 тиков автоматически:
history.maybeCapture(sim);

// Перед ручным шагом — принудительно:
history.capture(sim);

// Откат на N тиков:
const nearest = history.findNearest(sim.tick - N);
fieldRef.current?.restoreSnapshot(nearest);
```

Подробнее — [`API: simSnapshot.ts`](./API-simSnapshot).

---

---

## Stage 4 — Events, Heatmaps, Highlights

### Event Log (LogEvent)

Каждый тик `stepLangton` возвращает `StepEvents`. `SandboxScreen` преобразует их в
`LogEvent[]` и накапливает в **ring buffer** (max 500):

```ts
export interface LogEvent {
  id: number;         // Глобальный счётчик (React key)
  tick: number;
  type: LogEventType; // 'capture' | 'clash' | 'death' | 'birth' | 'hybrid' | 'wild'
  x: number; y: number;
  ownerIdx: number;   // 255 = wild
  meta?: Record<string, number | string | boolean>;
}
```

Отображается в **EventsTab** с фильтром по типу и step-back-навигацией.

### Heatmaps

Три независимых `Uint32Array` накапливают данные за всю симуляцию:

| Слой | Когда инкрементируется | Палитра |
|------|----------------------|---------|
| `deaths` | событие `death` | чёрный → красный → жёлтый |
| `captures` | событие `capture` | синий → зелёный |
| `contested` | событие `clash` | фиолетовый → оранжевый → белый |

Выбор режима (`off / deaths / captures / contested`) — в **VisualTab**.
Легенда отображается компонентом `HeatmapLegend` поверх canvas.

### Highlights

5 «ярких моментов» пересчитываются раз в 50 тиков в `onTick`:

| Highlight | Алгоритм |
|-----------|---------|
| `longest_streak` | Макс. промежуток между deaths |
| `peak_territory` | Макс. % территории одного игрока |
| `biggest_fight` | Клетка с max clash-событий (contested heatmap) |
| `first_death` | Первое событие `death` |
| `most_kills_clash` | Группа смертей в одном tick+cell |

Клик на `HighlightCard` → step back до `highlight.tickStart`.

---

## Stage 5 — Mutations + Win Conditions

### Mutation System

Три детерминированных условия превращения новорождённого муравья в мутанта.
Проверяются в конце фазы **Рождение**, приоритет: `halo > mirror > path`.

```ts
// ant.mutant = true → LogEvent { type: 'mutant' }
// ant.straightTicks — инкрементируется без урона, сбрасывается при damage
```

| Условие | Триггер | Конфиг |
|---------|---------|--------|
| **Halo** | ≥ N собственных клеток среди 8 соседей клетки рождения | `haloMinNeighbors: 4..8` |
| **Mirror** | Родитель движется по оси (dir % 2 === 0) + враг в радиусе R | `mirrorRadius: 1..4` |
| **Path** | Родитель без урона ≥ N тиков подряд (`ant.straightTicks`) | `pathStraightTicks: 3..30` |

Мастер-переключатель `MutationConfig.enabled` — если `false`, мутации отключены полностью.

### Win Conditions

Победа проверяется в `computeMatchResult()` каждый тик:

| Kind | Победитель |
|------|-----------|
| `none` | Никогда |
| `time` | Через N тиков — лидер по territory% |
| `first_mutant` | Первый игрок родивший мутанта |
| `n_mutants_total` | Первый набравший N мутантов суммарно |
| `n_mutants_single` | Первый с N живых мутантов одновременно |
| `survival` | Последний выживший (остальные `alive === 0`) |

При завершении — `MatchResult.finished = true` → `MatchBanner` поверх canvas.

---

## Stage 6 — Reserve Mode + Deploy System

### Reserve Mode (`BirthConfig.reserveMode`)

Новорождённые муравьи могут идти в **мешок** вместо поля.
Это позволяет игроку вручную расставлять их в выбранные клетки.

```ts
birthConfig: {
  enabled: true, minNeighbors: 2, cooldownTicks: 5,
  reserveMode: true,
  onReserve: (ant) => bag.push(ant),  // UI-callback
}
```

Engine **не знает о UI** — он вызывает `onReserve(newAnt)` вместо `ants.push(newAnt)`.
Мешок хранится на уровне `SandboxScreen` в `reserveRef`.

### Deploy (`canDeploy`)

Выпуск муравья из мешка на поле:

```ts
import { canDeploy } from '@lib/deployValidation';

const v = canDeploy(x, y, playerIdx, sim, { deployRule, deployRadius });
if (v.ok) {
  const ant = bag.shift()!;
  ant.x = x; ant.y = y;
  sim.ants.push(ant);
}
```

Три правила расстановки:

| deployRule | Условие |
|-----------|---------|
| `anywhere` | Любая свободная клетка |
| `own_territory` | Только свои клетки |
| `near_alive` | Чебышёв ≤ R от живого своего муравья |

### Новые LogEventTypes

| Тип | Когда |
|-----|-------|
| `reserve_in` | Муравей рождён в мешок (не на поле) |
| `deploy` | Муравей выпущен из мешка на поле |

### Детерминизм

Reserve mode не нарушает детерминизм: `onReserve` — чистый callback,
engine вызывает его синхронно в той же последовательности что и `ants.push`.

---

## Связанные страницы

- [`API: engine.ts`](./API-engine) — полная документация интерфейсов и функций
- [`API: simSnapshot.ts`](./API-simSnapshot) — snapshot / restore / SnapshotHistory
- [`API-deployValidation`](./API-deployValidation) — canDeploy, 3 правила, тесты
- [`API-EventsTab`](./API-EventsTab) — лента событий, EventCard
- [`API-heatmapColors`](./API-heatmapColors) — палитры для heatmap overlay
- [`API-HeatmapLegend`](./API-HeatmapLegend) — HeatmapLegend + HighlightCard
- [`API-computeHighlights`](./API-computeHighlights) — 5 highlight-алгоритмов
- [`API-computeMatchResult`](./API-computeMatchResult) — win conditions + MatchResult
- [`API-MutationsTab`](./API-MutationsTab) — MutationsTab UI + MatchBanner
- [`Frontend`](./Frontend) — LangtonField, TransportBar, SandboxScreen
