# API: Sparkline.tsx

**Путь:** `langton-arena-web/src/components/Sparkline.tsx`

Canvas-based мини-линия для inline-визуализации одного метрика во времени.
Используется в per-player карточках `StatsTab` для истории территории.

---

## Props

```typescript
interface SparklineProps {
  values:  number[];   // массив значений; [0..1] или авто-нормализуется по max
  width?:  number;     // default 120
  height?: number;     // default 24
  color?:  string;     // цвет линии и заливки (default '#FFD60A')
  fill?:   boolean;    // заливка под линией (default true)
}
```

---

## Использование

```tsx
// В per-player карточке StatsTab:
const playerHistory = stats.territoryHistory.map(pt => pt.byPlayer[p.id] ?? 0);

<Sparkline
  values={playerHistory}
  color={p.color}
  width={300}
  height={28}
/>
```

---

## Алгоритм

1. **Авто-масштаб:** `max = Math.max(1, ...values)`. Если все значения ≤ 1 — масштаб 0..1. Если больше — нормализует по max.
2. **Линия:** `strokeStyle = color`, `lineWidth = 1.2`, `lineCap/lineJoin = round`.
3. **Заливка** (если `fill = true`): полигон под линией, `fillStyle = color + '22'` (почти прозрачный).
4. **Мало данных** (`values.length < 2`): рисует placeholder — горизонтальная черта `color + '20'`.

**DPR:** масштабируется с учётом `devicePixelRatio` (max 2×).

---

## Связанные модули

- [`StatsTab.tsx`](./API-StatsTab) — потребитель
- [`TerritoryChart.tsx`](./API-TerritoryChart) — полноразмерный stacked chart
