# API: StatsTab.tsx

**Путь:** `langton-arena-web/src/screens/sandbox/StatsTab.tsx`

Вкладка **📊 Stats** в Sandbox. Отображает live-статистику симуляции в реальном времени.
Данные получает через `useLiveStats()`, обновляется каждые 5 тиков (~3 раза/сек на default speed).

---

## Экспортируемые компоненты

### `StatsTab`

```typescript
export function StatsTab(): JSX.Element
```

Главный компонент вкладки. Без пропсов — читает всё из контекстов.

**Три секции:**

#### 1. Idle-заглушка
Показывается когда `mode !== 'run' && tick === 0`:
```
Run the simulation to see live statistics.
```

#### 2. Totals (`tick N`)
6 метрик за весь run. Каждая — `StatRow` с цветовым кодированием:

| Метрика | Цвет |
|---------|------|
| Births | `T.success` (зелёный) |
| Deaths | `T.danger` (красный) |
| Captures | `T.info` (синий) |
| Clashes | `T.warning` (жёлтый) |
| Hybrids | `#C77DFF` (фиолетовый) |
| Wilds | `#8E8E93` (серый) |

#### 3. By player
Per-player карточки `PlayerCard`. Для каждого игрока:
- **Territory bar** — заполненная полоска цветом игрока (ширина = `territoryPct * 100%`), анимация `transition: width .2s`
- **6 мини-карточек** `Mini` в сетке 3×2:

| Label | Значение | Цвет |
|-------|---------|------|
| `terr` | `XX.X%` | цвет игрока |
| `alive` | число | дефолт |
| `cells` | число с разделителем | дефолт |
| `born` | число | success |
| `lost` | число | danger |
| `kills` | число | warning |

#### 4. History (при `tick > 0`)
Счётчик samples: `N samples · last N*5 ticks`. Заглушка для графика (Day 3).

---

## Приватные компоненты

### `StatRow`

```typescript
function StatRow({ label, value, color }: {
  label: string;
  value: number;
  color: string;
}): JSX.Element
```

Строка label/value с цветной цифрой. Фон `T.bgOverlay`.

### `PlayerCard`

```typescript
function PlayerCard({ color, name, ruleId, children }: {
  color:   string;
  name:    string;
  ruleId:  string;
  children: React.ReactNode;
}): JSX.Element
```

Карточка с шапкой: `PlayerSwatch` + имя + ruleId. Граница `1px solid T.border`.

### `Mini`

```typescript
function Mini({ label, value, color?, accent? }: {
  label:   string;
  value:   string;
  color?:  string;   // цвет значения
  accent?: string;   // левый бордер (для terr%)
}): JSX.Element
```

Компактная метрика: label (9px, `T.textDim`) + value (11px, bold).

---

## Подключение

В `TabStrip.tsx` — вкладка `stats` между `ants` и `field`:
```typescript
{ id: 'stats', icon: '📊', label: 'Stats', description: 'Live statistics during simulation' }
```

В `SandboxScreen.tsx`:
```typescript
case 'stats': return <StatsTab />;
```

---

## Связанные модули

- [`LiveStatsContext.tsx`](./API-LiveStatsContext) — `useLiveStats()`
- [`state.ts`](./API-state) — `SandboxLiveStats`, `PlayerLiveStats`
- [`_shared.tsx`](https://github.com/alshfu/Langton_Ants_PVP/blob/main/langton-arena-web/src/screens/sandbox/_shared.tsx) — `Section`, `PlayerSwatch`
