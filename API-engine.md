# API: engine.ts

**Путь:** `langton-arena-web/src/core/langton/engine.ts`

Полный движок симуляции Лэнгтона. Детерминированный, чистый (без React, без DOM).
Поддерживает: HP, иммунитет, damage cap (опциональный), рождение/гибриды/дикие,
GC мёртвых муравьёв. Начиная со **Stage 3** движок полностью детерминирован —
`rng` используется только для инициализации, а не в основном цикле.

---

## Интерфейсы

### `Ant`

```typescript
export interface Ant {
  id:              string;        // уникальный ID ('p0_a0', 'birth_42_7', ...)
  owner:           number;        // индекс игрока (0-based); 255 = wild
  x:               number;        // текущая X-координата
  y:               number;        // текущая Y-координата
  dir:             0 | 1 | 2 | 3; // направление: 0=N, 1=E, 2=S, 3=W
  rule:            string;        // строка правила Лэнгтона ('RL', 'LLRR', ...)
  hp:              number;        // текущие HP
  maxHp:           number;        // максимальные HP
  lastDamageTick:  number;        // тик последнего урона (иммунитет)
  bornAt:          number;        // тик рождения
  dead?:           boolean;       // помечен мёртвым (до GC)
  isHybrid?:       boolean;       // родился как гибрид
  isWild?:         boolean;       // дикий (owner=255)
}
```

---

### `BirthConfig`

```typescript
export interface BirthConfig {
  enabled:          boolean;  // включить механику рождения
  minNeighbors:     number;   // минимум своих соседних клеток для рождения
  cooldownTicks:    number;   // тики кулдауна между рождениями per player
  maxAntsPerPlayer: number;   // максимум живых муравьёв на игрока
  hybridChance:     number;   // (не используется в Stage 3) — оставлен для совместимости
  wildChance:       number;   // (не используется в Stage 3) — оставлен для совместимости

  /** Stage 2. Если true — maxAntsPerPlayer игнорируется.
   *  Глобальный cap = fieldW × fieldH − 1. */
  unlimited?: boolean;
}
```

> **Stage 3 note:** `hybridChance` и `wildChance` больше не используются в движке.
> Wild и Hybrid определяются детерминированными правилами (см. ниже).

---

### `SimState`

```typescript
export interface SimState {
  w:    number;      // ширина поля
  h:    number;      // высота поля
  tick: number;      // текущий тик (инкрементируется в stepLangton)

  ants:  Ant[];          // все муравьи (живые + мёртвые до GC)
  owner: Uint8Array;     // w*h: owner_grid (0=нейтрал, 1..N=игроки, 255=wild)
  state: Uint8Array;     // w*h: state_grid физики (0..rule.length-1)

  collisionCooldownTicks:  number;                  // тики иммунитета после урона
  /** Stage 3: false → HP не вычитается, муравьи неуязвимы (обзорный режим). */
  hpEnabled:               boolean;
  /** Stage 3: false → урон накопительный (n врагов = −n HP). */
  damageCapEnabled:        boolean;
  birthConfig:             BirthConfig | null;      // null = рождение отключено
  lastBirthTickByOwner:    Record<number, number>;  // последний тик рождения по игроку
  rng:  PRNG;    // Mulberry32 PRNG инстанс (используется только при init)
  seed: number;  // изначальный seed
}
```

**`owner` grid кодирование:**
- `0` — нейтральная клетка
- `1..N` — клетка принадлежит игроку `owner - 1`
- `255` — wild

---

### `StepEvents`

```typescript
export interface StepEvents {
  captures:   Array<{ x, y, owner }>;
  collisions: Array<{ x, y, antIds: string[] }>;
  damage:     Array<{ id, owner, hp, enemies }>;
  deaths:     Array<{ id, owner, x, y }>;
  births:     Array<{ id, owner, x, y, isHybrid, isWild }>;
}
```

Возвращается из `stepLangton`. Используется для анимаций, звуков и обновления `liveStats`.

---

### `MakeStateConfig`

```typescript
export interface MakeStateConfig {
  w:  number;
  h:  number;
  ants: Array<Omit<Ant, 'maxHp' | 'lastDamageTick' | 'bornAt'> & { maxHp?: number }>;
  seed?:                   number;   // default: 1
  collisionCooldownTicks?: number;   // default: 5
  /** Stage 3. false → HP не вычитается, муравьи неуязвимы. По умолчанию true. */
  hpEnabled?:              boolean;  // default: true
  /** Stage 3. false → урон накопительный (n врагов = −n HP). По умолчанию true. */
  damageCapEnabled?:       boolean;  // default: true
  birthConfig?:            BirthConfig | null;  // default: null
}
```

---

## Функции

### `makeLangtonState(config)`

```typescript
export function makeLangtonState(config: MakeStateConfig): SimState
```

Создаёт начальное состояние симуляции.

**Действия:**
1. Инициализирует `owner` и `state` Uint8Array нулями.
2. Дополняет муравьёв полями `maxHp`, `lastDamageTick: -9999`, `bornAt: 0`.
3. Помечает стартовые клетки каждого муравья в `owner`-grid (`owner + 1`).
4. Инициализирует `mulberry32(seed)` PRNG (только для хранения, в шаге не используется).

```typescript
const sim = makeLangtonState({
  w: 100, h: 100,
  ants: [
    { id: 'p0_a0', owner: 0, x: 30, y: 50, dir: 0, rule: 'RL', hp: 3 },
    { id: 'p1_a0', owner: 1, x: 70, y: 50, dir: 2, rule: 'LR', hp: 3 },
  ],
  seed: 42,
  hpEnabled: true,
  damageCapEnabled: true,
  birthConfig: { enabled: true, minNeighbors: 2, cooldownTicks: 20,
                 maxAntsPerPlayer: 5, hybridChance: 0.1, wildChance: 0.05 },
});
```

---

### `stepLangton(sim)`

```typescript
export function stepLangton(sim: SimState): StepEvents
```

Один тик симуляции. Мутирует `sim` in-place.

**Порядок фаз за тик:**

| Фаза | Описание |
|------|----------|
| **1. Движение** | Каждый живой муравей поворачивает по правилу, инкрементирует state-grid, захватывает клетку, делает шаг |
| **2. Коллизии** | Клетки с ≥2 муравьями от разных игроков. Если `hpEnabled=false` — коллизия фиксируется как событие, но урон не наносится. Иначе damage cap (`damageCapEnabled`) |
| **3. Рождение** | Если `birthConfig.enabled`: полностью детерминированный алгоритм (см. ниже) |
| **4. GC** | Каждые 200 тиков: `sim.ants = ants.filter(a => !a.dead)` |

**HP toggles (Stage 3):**
- `hpEnabled = false` — все коллизии проходят без урона, муравьи бессмертны. Клетки всё равно захватываются.
- `damageCapEnabled = false` — каждый враг в группе наносит `-1 HP` (накопительно). Default: `true` = cap в `-1 HP за тик`.

---

## Детерминированный алгоритм рождения (Stage 3)

Начиная со Stage 3 в `stepLangton` не используется PRNG. Все решения строго детерминированы:

### 1. Выбор родителя
**Правило:** муравей с **максимальным** числом собственных клеток среди 8 соседей.  
**Tiebreaker:** наименьший `id` (лексикографически).

### 2. Клетка рождения
**Правило:** первая свободная клетка по **часовой стрелке**, начиная с севера:  
`N → NE → E → SE → S → SW → W → NW`

Если все 8 соседей заняты → рождение не происходит.

### 3. Направление новорождённого
Наследует `dir` родителя (не рандомизируется).

### 4. Wild-муравей
**Условие:** 5 или более **разных** `owner`-значений среди 8 соседей клетки рождения.  
Правило: `cyclicShift(rule, tick % rule.length)` — детерминированный сдвиг.

### 5. Hybrid-муравей
**Условие:** в радиусе Чебышёва ≤ 2 от родителя есть живой муравей другого игрока.  
Берётся **ближайший** (по Чебышёву, tiebreaker — наименьший `id`).  
Правило: `mixRules(parent.rule, nearest.rule)` — чередование символов, ≤ 6 символов.  
**Приоритет:** Wild > Hybrid. Если оба условия истинны — spawn Wild.

---

## Приватные функции

| Функция | Описание |
|---------|----------|
| `cyclicShift(rule, n)` | Циклический сдвиг символов правила на N позиций влево (для wild). Детерминировано. |
| `mixRules(a, b)` | Чередует символы двух правил, результат ≤ 6 символов |

> **Stage 2 → Stage 3:** `scrambleRule(rule, rng)` (Fisher-Yates shuffle) заменена на `cyclicShift(rule, n)`.

---

## Правила Лэнгтона

| Символ | Поворот |
|--------|---------|
| `R` | +90° по часовой |
| `L` | -90° против часовой |
| `U` | 180° разворот |
| _(другое)_ | Прямо (без поворота) |

State-grid на клетке: `state[i] = (state[i] + 1) % rule.length` после каждого хода муравья.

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

## Связанные модули

- [`prng.ts`](./Game-Engine#prng) — `mulberry32`, `PRNG`
- [`rules.ts`](./Game-Engine#rules) — `LA_DIRS` (вектора движения)
- [`state.ts`](./API-state) — `SandboxConfig`, `BirthConfig` из AppState
- [`simSnapshot.ts`](./API-simSnapshot) — snapshot/restore для step back
