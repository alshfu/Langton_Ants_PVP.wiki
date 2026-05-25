# Game Engine

Ядро игры — детерминированная симуляция клеточного автомата Лэнгтона с поддержкой нескольких игроков, захвата территории и HP.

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
- Несколько наборов правил (Classic, Spiral, Chaos, …)
- Клетки окрашиваются в цвет владельца
- Захват клетки противника → уменьшение его HP

---

## stepLangton()

Главная функция симуляции — вызывается каждые 100 мс (10 TPS):

```ts
// engine.ts
export function stepLangton(sim: SimState): SimEvent[] {
  const events: SimEvent[] = []

  for (const ant of sim.ants) {
    if (!ant.alive) continue

    const cell = sim.grid[ant.y][ant.x]
    const rule = RULES[ant.ruleSet]

    // 1. Повернуть
    ant.dir = rule.turn(ant.dir, cell.color)

    // 2. Покрасить клетку
    if (cell.owner !== ant.owner) {
      events.push({ type: 'capture', by: ant.owner, from: cell.owner, x: ant.x, y: ant.y })
      applyDamage(sim, cell.owner)
    }
    cell.color = rule.nextColor(cell.color)
    cell.owner = ant.owner

    // 3. Шагнуть вперёд
    ant.x = wrap(ant.x + DIR_DX[ant.dir], sim.width)
    ant.y = wrap(ant.y + DIR_DY[ant.dir], sim.height)
  }

  return events
}
```

---

## PRNG — Seeded Random

Никогда не используется `Math.random()`. Вместо него — mulberry32:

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

Seed матча хранится в PostgreSQL → одинаковый seed + одинаковые входы = битовой идентичный результат.

---

## Рождение муравьёв (birth.ts)

```ts
export function spawnAnts(sim: SimState, players: Player[]): void {
  const rng = mulberry32(sim.seed)
  for (const player of players) {
    sim.ants.push({
      owner:   player.id,
      x:       Math.floor(rng() * sim.width),
      y:       Math.floor(rng() * sim.height),
      dir:     Math.floor(rng() * 4),   // N/E/S/W
      ruleSet: player.selectedRule,
      alive:   true,
      hp:      INITIAL_HP,
    })
  }
}
```

---

## Наборы правил (rules.ts)

```ts
export const RULES: Record<string, AntRule> = {
  classic: {
    turn:      (dir, color) => color === 0 ? turnRight(dir) : turnLeft(dir),
    nextColor: (color)      => color === 0 ? 1 : 0,
  },
  spiral: { ... },
  chaos:  { ... },
}
```

Каждый игрок выбирает набор правил в лобби → влияет на паттерн движения.

---

## Детерминизм — гарантии

| Гарантия | Реализация |
|----------|-----------|
| Нет `Math.random()` | Используется mulberry32 |
| Нет float-арифметики | Только целые числа в логике |
| Один и тот же порядок | Муравьи обходятся по стабильному индексу |
| Одинаковый seed | Хранится в БД, передаётся клиенту |

Проверяется тестом:
```ts
// tests/unit/core/engine.test.ts
it('same seed + same inputs = identical output', () => {
  const sim1 = createSim(SEED)
  const sim2 = createSim(SEED)
  for (let i = 0; i < 1000; i++) {
    expect(stepLangton(sim1)).toEqual(stepLangton(sim2))
  }
})
```
