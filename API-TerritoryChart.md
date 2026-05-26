# API: TerritoryChart.tsx

**Путь:** `langton-arena-web/src/components/TerritoryChart.tsx`

Canvas-based stacked area chart — показывает историю территории каждого игрока во времени.
Не использует rAF — перерисовывается через `useEffect` при изменении `history.length`.

---

## Props

```typescript
interface TerritoryChartProps {
  history:  HistoryPoint[];   // ringbuffer из SandboxLiveStats.territoryHistory
  players:  PlayerInfo[];     // id + color + name
  width?:   number;           // default 280
  height?:  number;           // default 120
  bg?:      string;           // фон (default 'transparent')
  fg?:      string;           // цвет осей/текста (default '#5A5870')
}

interface PlayerInfo {
  id:    string;
  color: string;
  name:  string;
}

interface HistoryPoint {
  tick:     number;
  byPlayer: Record<string, number>;  // playerID → territoryPct [0..1]
}
```

---

## Использование

```tsx
<TerritoryChart
  history={stats.territoryHistory}
  players={players.map(p => ({ id: p.id, color: p.color, name: p.name }))}
  width={288}
  height={140}
  fg={T.textMuted}
/>
```

---

## Алгоритм отрисовки

**Stacked area:** каждый игрок — один слой, нарисованный от нижней до верхней кромки:

1. **Нижняя кромка** = сумма территорий всех предыдущих игроков в каждой точке.
2. **Верхняя кромка** = + территория текущего игрока.
3. Полигон закрашивается `color + 'D0'` (83% opacity).

**DPR:** Канвас масштабируется с учётом `devicePixelRatio` (max 2×) для чёткости на Retina.

**Оси:**
- Y-axis: метки `0 / 50 / 100` слева
- X-axis: первый/последний тик снизу
- Горизонтальные линии сетки на 25/50/75%: `fg + '22'` (почти прозрачные)

**Пустое состояние:** `history.length === 0` → текст `no data yet · start running`.

---

## Производительность

- `useEffect` зависит от `history.length` (не от самого массива), то есть перерисовка происходит только когда добавляется новая точка (каждые 5 тиков).
- Не подписан на каждый тик — нет постоянного rAF-цикла.

---

## Связанные модули

- [`StatsTab.tsx`](./API-StatsTab) — потребитель
- [`state.ts`](./API-state) — `SandboxLiveStats.territoryHistory`
- [`LiveStatsContext.tsx`](./API-LiveStatsContext) — источник данных
