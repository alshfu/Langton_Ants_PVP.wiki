# API: spawnPatterns.ts

**Путь:** `langton-arena-web/src/lib/spawnPatterns.ts`

Чистые функции генерации стартовых позиций муравьёв. Без React, без side effects.
Детерминизм через `mulberry32` PRNG с переданным seed.

---

## Типы

### `SpawnContext`

```typescript
export interface SpawnContext {
  playerIndex:  number;   // 0-based индекс игрока
  totalPlayers: number;   // всего игроков (для радиального распределения)
  fieldW:       number;   // ширина поля
  fieldH:       number;   // высота поля
  antCount:     number;   // сколько муравьёв сгенерировать
  seed:         number;   // seed для детерминированного random
}
```

---

## Функции

### `generateAnts(pattern, ctx)` _(главная)_

```typescript
export function generateAnts(
  pattern: SpawnPattern,
  ctx: SpawnContext
): SandboxAntConfig[]
```

Диспатч по паттерну. Возвращает массив `SandboxAntConfig` с ID формата `p{i}_a{j}`.

| Значение `pattern` | Поведение |
|--------------------|-----------|
| `'radial'` | Равномерно по сектору окружности |
| `'corner'` | В углу поля (угол зависит от `playerIndex % 4`) |
| `'cluster'` | Случайный кластер в зоне игрока по оси X |
| `'center'` | Компактная группа в центре поля |
| `'random'` | Случайные координаты по всему полю |
| `'manual'` | Возвращает `[]` (расстановка через UI) |

**Exhaustive check:** неизвестный паттерн типизируется как `never`.

---

### `clampAntsToField(ants, w, h)`

```typescript
export function clampAntsToField(
  ants: SandboxAntConfig[],
  w: number,
  h: number
): { ants: SandboxAntConfig[]; clamped: number }
```

Подрезает координаты всех муравьёв до границ поля `[0, w-1] × [0, h-1]`.
Используется когда размер поля уменьшается в настройках и муравьи оказались вне границ.

**Возвращает:**
- `ants` — новый массив с обновлёнными координатами
- `clamped` — количество муравьёв, координаты которых были изменены

```typescript
const { ants: clamped, clamped: count } = clampAntsToField(existingAnts, 50, 50);
if (count > 0) console.log(`${count} ants moved inside field`);
```

---

## Детали паттернов

### `radial`

Каждый игрок получает сектор `2π / totalPlayers`. Муравьи равномерно распределяются внутри сектора на радиусе `min(w, h) * 0.35` от центра.

```
     Player 0
       ↑
 P3 ←   → P1
       ↓
     Player 2
```

### `corner`

```
P0(NW) ──────── P1(NE)
   |                |
P3(SW) ──────── P2(SE)
```

Муравьи расставляются компактной линией от угла, смещение `2 + i` клеток.

### `cluster`

Зона по X: `(playerIndex + 1) * fieldW / (totalPlayers + 1)`.
Случайный разброс ±4 клетки по обоим осям. Seed: `seed + playerIndex * 1000`.

### `center`

Центр поля. Смещение по X = `(playerIndex - 1) * 2 + (i % 3) - 1`.
Подходит для 1–3 игроков, при большем количестве перекрываются.

### `random`

Полностью случайные координаты по всему полю.
Seed: `seed + playerIndex * 7919` (простое число для развязки между игроками).

---

## ID муравьёв

```typescript
// Автогенерация:
`p${playerIndex}_a${seqNumber}`   // e.g. 'p0_a0', 'p1_a3'

// Ручная расстановка (через UI):
`manual_${seq}`
```

---

## Связанные модули

- [`prng.ts`](./Game-Engine#prng) — `mulberry32` PRNG
- [`state.ts`](./API-state) — `SandboxAntConfig`, `SpawnPattern`
