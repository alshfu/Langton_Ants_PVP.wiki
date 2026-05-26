# API: HeatmapLegend + HighlightCard

**Пути:**
- `langton-arena-web/src/components/HeatmapLegend.tsx`
- `langton-arena-web/src/screens/sandbox/HighlightCard.tsx`

---

## HeatmapLegend

**Путь:** `src/components/HeatmapLegend.tsx`

Мини-легенда поверх Canvas, показывающая цветовую шкалу активного heatmap-режима
и текущее максимальное значение.

### Props

```ts
interface HeatmapLegendProps {
  type: HeatmapType;   // 'deaths' | 'captures' | 'contested'
  maxValue: number;    // Максимум в текущем heatmap (для подписи "max N")
  label: string;       // "Deaths heatmap" / "Captures heatmap" / "Contested heatmap"
}
```

### Внешний вид

Абсолютно позиционированный overlay (bottom-left угла canvas):

```
┌──────────────────────────────┐
│ Deaths heatmap               │
│ ████████████████████████████ │  ← CSS linear-gradient из heatmapLegendStops()
│ 0                   max 127  │
└──────────────────────────────┘
```

- 120px gradient-полоса с 5 контрольными точками
- `pointerEvents: 'none'` — не блокирует клики по canvas

### Использование

```tsx
// В SandboxScreen, рядом с LangtonField:
{heatmapMode !== 'off' && (
  <div style={{ position: 'relative' }}>
    <LangtonField ref={fieldRef} ... />
    <HeatmapLegend
      type={heatmapMode}
      maxValue={heatmapRef.current?.maxDeaths ?? 0}
      label={`${heatmapMode} heatmap`}
    />
  </div>
)}
```

### Зависимости

- `heatmapLegendStops(type)` из [`API-heatmapColors`](./API-heatmapColors)
- `HeatmapType` из `@lib/heatmapColors`

---

## HighlightCard

**Путь:** `src/screens/sandbox/HighlightCard.tsx`

Карточка одного highlight в разделе **StatsTab → Highlights**.
Кликабельна если `tickStart > 0` — при клике откатывается до этого тика.

### Props

```ts
interface HighlightCardProps {
  highlight: Highlight;
  onJumpTo: (tick: number) => void;
}
```

### Иконки и цвета по типу

| Тип | Иконка | Цвет акцента |
|-----|--------|-------------|
| `biggest_fight` | 🔥 | `#FF6B35` (оранжевый) |
| `peak_territory` | 🏆 | `#FFD60A` (золотой) |
| `longest_streak` | ⏱ | `#00C2A8` (бирюзовый) |
| `first_death` | 💀 | `#FF3B30` (красный) |
| `most_kills_clash` | ⚔ | `#C77DFF` (фиолетовый) |

### Поведение

- `canJump = highlight.tickStart > 0`
- `disabled={!canJump}` — `biggest_fight` не прыгает (место, не момент)
- Если highlight привязан к игроку (`ownerIdx` задан) — показывает цветную точку
- `title="Click to step back to tick N"` при `canJump`

### Использование в StatsTab

```tsx
// StatsTab.tsx:
const { liveStats } = useLiveStats();

{liveStats.highlights.length > 0 && (
  <Section title={`Highlights · ${liveStats.highlights.length}`}>
    {liveStats.highlights.map((h) => (
      <HighlightCard key={h.id} highlight={h} onJumpTo={onJumpTo} />
    ))}
  </Section>
)}
```

---

## Связанные страницы

- [`API-heatmapColors`](./API-heatmapColors) — палитры для HeatmapLegend
- [`API-computeHighlights`](./API-computeHighlights) — источник данных для HighlightCard
- [`API-state`](./API-state) — `Highlight`, `HighlightType`
- [`API-simSnapshot`](./API-simSnapshot) — step back при клике на HighlightCard
- [`Frontend`](./Frontend) — StatsTab, VisualTab, SandboxScreen
