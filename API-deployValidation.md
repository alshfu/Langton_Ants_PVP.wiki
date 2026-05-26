# API: deployValidation.ts

**Путь:** `langton-arena-web/src/lib/deployValidation.ts`

Чистая функция валидации deploy-клика: можно ли выпустить муравья из мешка на поле.

---

## Типы

```ts
export type DeployRule = 'anywhere' | 'own_territory' | 'near_alive';

export interface DeployConfig {
  deployRule: DeployRule;
  deployRadius: number;  // только для near_alive (Чебышёв)
}

export type DeployValidation =
  | { ok: true }
  | { ok: false; reason: string };
```

---

## Главная функция

### `canDeploy(x, y, playerIdx, sim, cfg)` → `DeployValidation`

```ts
export function canDeploy(
  x: number, y: number,
  playerIdx: number,
  sim: SimState,
  cfg: DeployConfig,
): DeployValidation
```

Проверки (в порядке приоритета):

1. **Границы поля** — `x ∈ [0, sim.w)`, `y ∈ [0, sim.h)` → `'Outside the field'`
2. **Занятость** — нет живого муравья в `(x, y)` → `'Cell occupied'`
3. **Правило:**

| deployRule | Условие | Ошибка |
|-----------|---------|--------|
| `anywhere` | Всегда ОК | — |
| `own_territory` | `sim.owner[y*w+x] === playerIdx + 1` | `'Outside your territory'` |
| `near_alive` | Чебышёв ≤ R от любого живого своего муравья (с учётом torus) | `'Too far from your live ants'` |

> Функция **не** проверяет наличие муравьёв в мешке — это делает вызывающий код (SandboxScreen).

---

## Использование в SandboxScreen

```ts
import { canDeploy } from '@lib/deployValidation';

// В обработчике клика на canvas:
const v = canDeploy(x, y, playerIdx, sim, {
  deployRule: cfg.deployRule,
  deployRadius: cfg.deployRadius,
});
if (!v.ok) {
  showToast(v.reason, 'warn');
  return;
}
// Достаём из мешка (FIFO) и добавляем на поле
const ant = bag.shift()!;
ant.x = x;
ant.y = y;
ant.lastDamageTick = sim.tick - 9999; // иммунитет при spawn
sim.ants.push(ant);
```

---

## Тесты

`src/lib/deployValidation.test.ts` (12 тестов):

| Группа | Что проверяется |
|--------|----------------|
| bounds + occupancy | out-of-bounds, занятая, мёртвый не блокирует |
| `anywhere` | всегда OK, нет собственных клеток — OK |
| `own_territory` | своя/чужая/нейтральная клетка |
| `near_alive` | радиус R, мёртвые не считаются, torus, разные игроки |

---

## Связанные страницы

- [`Game-Engine`](./Game-Engine) — Stage 6: reserve mode в engine.ts
- [`API-engine`](./API-engine) — BirthConfig.reserveMode / onReserve
- [`API-state`](./API-state) — SandboxConfig.deployRule / deployRadius
- [`Frontend`](./Frontend) — SandboxScreen deploy handler
