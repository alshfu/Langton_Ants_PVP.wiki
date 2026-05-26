# API: heatmapColors.ts

**Путь:** `langton-arena-web/src/lib/heatmapColors.ts`

Цветовые шкалы (palettes) для **heatmap overlay** на поле. Каждая шкала состоит из
нескольких `ColorStop`, между которыми линейно интерполируется RGB.

---

## Типы

```ts
export type HeatmapType = 'deaths' | 'captures' | 'contested';
```

---

## Палитры

| Тип | Диапазон цветов | Назначение |
|-----|-----------------|-----------|
| `deaths` | чёрный → тёмно-красный → красный → оранжевый → жёлтый | Зоны смертей муравьёв |
| `captures` | тёмно-синий → циан → зелёный → светло-зелёный | Продуктивные зоны захватов |
| `contested` | фиолетовый → пурпурный → оранжевый → белый | Зоны столкновений (clashes) |

---

## Функции

### `heatmapColor(type, value)` → `[r, g, b]`

Возвращает RGB-компоненты [0..255] для нормализованного значения [0..1].

```ts
export function heatmapColor(
  type: HeatmapType,
  value: number,   // [0..1], зажимается
): [number, number, number]
```

Алгоритм: находит пару `ColorStop` с `a.t <= value <= b.t`, линейно интерполирует.

**Пример:**
```ts
import { heatmapColor } from '@lib/heatmapColors';

const [r, g, b] = heatmapColor('deaths', 0.75);
// → [250, 130, 30] (оранжевый — высокая зона смертей)
```

**Использование в LangtonField (canvas overlay):**
```ts
// Для каждой клетки при heatmap-рендеринге:
const raw = heatmap[y * w + x];
const norm = maxValue > 0 ? raw / maxValue : 0;
const [r, g, b] = heatmapColor(mode, norm);
ctx.fillStyle = `rgba(${r},${g},${b},${opacity})`;
ctx.fillRect(x * cellSize, y * cellSize, cellSize, cellSize);
```

---

### `heatmapLegendStops(type)` → `Array<{t, rgb}>`

Возвращает 5 контрольных точек для `HeatmapLegend`.

```ts
export function heatmapLegendStops(
  type: HeatmapType,
): Array<{ t: number; rgb: [number, number, number] }>
```

Точки: `t ∈ [0, 0.25, 0.5, 0.75, 1.0]`.

**Использование в HeatmapLegend:**
```ts
const stops = heatmapLegendStops(type);
const gradient = stops
  .map(({ t, rgb }) => `rgb(${rgb[0]},${rgb[1]},${rgb[2]}) ${(t * 100).toFixed(0)}%`)
  .join(', ');
// → "rgb(20,0,0) 0%, rgb(...) 25%, ..."
```

---

## Данные Heatmap в SandboxScreen

```ts
// Ref для трёх heatmap-слоёв:
const heatmapRef = useRef<{
  w: number;
  h: number;
  deaths:       Uint32Array;
  captures:     Uint32Array;
  contested:    Uint32Array;
  maxDeaths:    number;
  maxCaptures:  number;
  maxContested: number;
}>(null!);

// Инициализация при смене размера поля:
heatmapRef.current = {
  w, h,
  deaths:    new Uint32Array(w * h),
  captures:  new Uint32Array(w * h),
  contested: new Uint32Array(w * h),
  maxDeaths: 0, maxCaptures: 0, maxContested: 0,
};

// Обновление из события:
// death:   heatmapRef.current.deaths[y*w+x]++
// capture: heatmapRef.current.captures[y*w+x]++
// clash:   heatmapRef.current.contested[y*w+x]++
```

---

## Связанные страницы

- [`API-HeatmapLegend`](./API-HeatmapLegend) — React-компонент легенды overlay
- [`API-computeHighlights`](./API-computeHighlights) — `computeBiggestFight` использует contested heatmap
- [`Frontend`](./Frontend) — `VisualTab`, `LangtonField`, `SandboxScreen`
