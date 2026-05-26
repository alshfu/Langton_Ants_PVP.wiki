# API: antShapes.ts

**Путь:** `langton-arena-web/src/components/antShapes.ts`

Процедурный рендер 10 форм муравьёв на Canvas. Без побочных эффектов — только рисование на `ctx`.

---

## Типы

### `ShapeId`
```ts
type ShapeId =
  | 'circle' | 'triangle' | 'diamond' | 'hexagon' | 'square'
  | 'star'   | 'cross'    | 'pentagon'| 'octagon' | 'ring';
```
Идентификатор формы. Соответствует полю `shape` в `PLAYER_PALETTE`.

---

## Функции

### `drawShape(ctx, shape, cx, cy, r, color): void`

Главная функция — диспатч по `shape`.

| Параметр | Тип | Описание |
|----------|-----|----------|
| `ctx` | `CanvasRenderingContext2D` | Контекст Canvas |
| `shape` | `ShapeId` | Тип формы |
| `cx` | `number` | Центр X |
| `cy` | `number` | Центр Y |
| `r` | `number` | Радиус (половина размера) |
| `color` | `string` | CSS-цвет (`#rrggbb`, `rgba(...)`) |

**Пример:**
```ts
import { drawShape } from '@components/antShapes';

drawShape(ctx, 'star', 50, 50, 8, '#ff4444');
drawShape(ctx, 'hexagon', 100, 50, 6, '#44ff44');
```

---

## Приватные функции (не экспортируются)

| Функция | Описание |
|---------|----------|
| `drawCircle(ctx, cx, cy, r)` | `arc(0, 2π)` |
| `drawTriangle(ctx, cx, cy, r)` | Равносторонний треугольник вершиной вверх |
| `drawDiamond(ctx, cx, cy, r)` | Ромб (квадрат повёрнутый 45°) |
| `drawPolygon(ctx, cx, cy, r, n)` | Регулярный n-угольник |
| `drawStar(ctx, cx, cy, r, points)` | Звезда с `points` лучами, внутренний радиус `r×0.4` |
| `drawCross(ctx, cx, cy, r)` | Крест «+», толщина `r×0.4` |
| `drawRing(ctx, cx, cy, r)` | Кольцо, толщина линии `r×0.35` |

---

## Карта форм

| ShapeId | Рендер |
|---------|--------|
| `circle` | ● Круг |
| `triangle` | ▲ Треугольник |
| `diamond` | ◆ Ромб |
| `hexagon` | ⬡ Шестиугольник |
| `square` | ■ Квадрат |
| `star` | ★ Звезда 5 лучей |
| `cross` | ✚ Крест |
| `pentagon` | ⬠ Пятиугольник |
| `octagon` | ⯃ Восьмиугольник |
| `ring` | ○ Кольцо |
