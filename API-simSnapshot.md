# API: simSnapshot.ts

**Путь:** `langton-arena-web/src/lib/simSnapshot.ts`

Сохранение и восстановление полного состояния симуляции (`SimState`).
Используется для **step back** в Sandbox: каждые N тиков сохраняется snapshot,
при откате восстанавливается ближайший snapshot и (если нужно) проигрывается
нужное число тиков вперёд.

---

## Интерфейс `SimSnapshot`

```typescript
export interface SimSnapshot {
  tick:                   number;
  ownerCopy:              Uint8Array;
  stateCopy:              Uint8Array;
  antsCopy:               Ant[];
  lastBirthTickByOwner:   Record<number, number>;
}
```

| Поле | Описание |
|------|----------|
| `tick` | Тик симуляции в момент snapshot |
| `ownerCopy` | Глубокая копия `sim.owner` (новый Uint8Array) |
| `stateCopy` | Глубокая копия `sim.state` (новый Uint8Array) |
| `antsCopy` | Поверхностная копия каждого `Ant` (`{ ...a }`) |
| `lastBirthTickByOwner` | Копия `sim.lastBirthTickByOwner` |

> **Примечание:** `rng` не копируется — движок начиная со Stage 3 не использует PRNG в основном цикле.

---

## Функции

### `snapshot(sim)`

```typescript
export function snapshot(sim: SimState): SimSnapshot
```

Глубокая копия sim для последующего восстановления. Не мутирует `sim`.

```typescript
const snap = snapshot(sim);
// позже...
restore(sim, snap);
```

---

### `restore(sim, snap)`

```typescript
export function restore(sim: SimState, snap: SimSnapshot): void
```

Восстанавливает `sim` из snapshot. Перезаписывает поля in-place.

| Условие | Поведение |
|---------|-----------|
| `sim.owner.length === snap.ownerCopy.length` | Данные копируются `set()` |
| Размеры не совпадают | owner/state пропускаются (не должно происходить) |

---

## Класс `SnapshotHistory`

Менеджер snapshot'ов с фиксированным интервалом. Хранит до `maxSnapshots` последних snapshot'ов.

```typescript
export class SnapshotHistory {
  constructor(intervalTicks = 100, maxSnapshots = 100)
}
```

### Методы

| Метод | Описание |
|-------|----------|
| `maybeCapture(sim)` | Сохраняет snapshot если `tick % intervalTicks === 0` |
| `capture(sim)` | Принудительно сохраняет (например при tick=0 или перед ручным шагом) |
| `findNearest(targetTick)` | Найти snapshot с `tick <= targetTick`. `null` если нет |
| `clear()` | Очистить всю историю (при reset симуляции) |
| `size` | Количество сохранённых snapshot'ов |
| `hasAny` | `true` если есть хоть один snapshot — для UI-кнопки «Назад» |

---

## Использование в Sandbox (step back)

```typescript
// SandboxScreen.tsx — инициализация
const snapshotsRef = useRef<SnapshotHistory | null>(null);
// lazy import чтобы не блокировать первый рендер
import('@lib/simSnapshot').then(({ SnapshotHistory }) => {
  snapshotsRef.current = new SnapshotHistory(50, 100);
});

// Каждый тик — автоматическое сохранение каждые 50 тиков
const onTick = useCallback((sim: SimState) => {
  snapshotsRef.current?.maybeCapture(sim);
  if (snapshotsRef.current?.hasAny) setCanStepBack(true);
  // ...
}, []);

// Перед каждым ручным шагом — принудительное сохранение
const onStep = useCallback((n: number) => {
  const sim = fieldRef.current?.getSim();
  if (sim) snapshotsRef.current?.capture(sim);
  setStepSignal((prev) => prev + n);
}, []);

// Step back — откат на N тиков
const onStepBack = useCallback((n: number) => {
  const sim = fieldRef.current?.getSim();
  const targetTick = Math.max(0, sim.tick - n);
  const nearest = snapshotsRef.current?.findNearest(targetTick);
  if (!nearest) return;

  fieldRef.current?.restoreSnapshot(nearest);  // применяет snapshot in-place
  const toCatchUp = targetTick - nearest.tick;
  if (toCatchUp > 0) setStepSignal((prev) => prev + toCatchUp);
}, []);
```

---

## Связанные модули

- [`engine.ts`](./API-engine) — `SimState`, `Ant`, `stepLangton`
- `LangtonField.tsx` — [`LangtonFieldHandle.restoreSnapshot`](./Frontend#langtonfieldhandle)
- `SandboxScreen.tsx` — интеграция SnapshotHistory + TransportBar
- [`TransportBar.tsx`](./Frontend#transportbar) — кнопки −N / −1 / +1 / +5 / +N
