# API: EventsTab + EventCard

**Пути:**
- `langton-arena-web/src/screens/sandbox/EventsTab.tsx`
- `langton-arena-web/src/screens/sandbox/EventCard.tsx`

Вкладка **📋 Events** (9-я вкладка Sandbox) — хронологическая лента событий симуляции
с фильтрацией по типу и навигацией step-back по клику.

---

## LogEvent (из `state.ts`)

```ts
export type LogEventType = 'capture' | 'clash' | 'death' | 'birth' | 'hybrid' | 'wild';

export interface LogEvent {
  id: number;         // Глобальный счётчик (React key)
  tick: number;
  type: LogEventType;
  x: number;
  y: number;
  ownerIdx: number;   // Игрок-владелец события (255 = wild)
  meta?: Record<string, number | string | boolean>;  // Допданные
}
```

**Ring buffer:** `SandboxLiveStats.events` хранит максимум **500 событий**. При переполнении
самые старые удаляются (`events.slice(-500 + newEvents.length)`).

---

## Типы событий

| Тип | Описание | `ownerIdx` | `meta` |
|-----|----------|-----------|-------|
| `capture` | Клетка захвачена | захватчик | — |
| `clash` | Столкновение в клетке | — (255) | `ants: число` |
| `death` | Муравей погиб | умерший | — |
| `birth` | Новый муравей | родитель | `isHybrid`, `isWild` |
| `hybrid` | Гибридный муравей | родитель | — |
| `wild` | Дикий муравей | 255 | — |

---

## EventsTab

### Props

```ts
interface EventsTabProps {
  onJumpTo: (tick: number) => void;
}
```

`onJumpTo` — коллбэк из `SandboxScreen.onStepBack()`.

### Поведение

1. **Фильтр** — 6 чипов (по умолчанию включены все кроме `capture` — их слишком много)
2. **Список** — reverse-chronological: новые события сверху
3. **Кнопка EventCard** → `onJumpTo(event.tick)` → `onStepBack` в SandboxScreen
4. **Буфер полон** (≥500 событий) → предупреждение «Ring buffer full»

```tsx
<EventsTab onJumpTo={(tick) => onStepBack(sim.tick - tick)} />
```

---

## EventCard

### Props

```ts
interface EventCardProps {
  event: LogEvent;
  onJumpTo: (tick: number) => void;
}
```

### Визуал

- Левая граница цветом типа события:
  - `capture` → `T.info` (синий)
  - `clash` → `T.warning` (жёлтый)
  - `death` → `T.danger` (красный)
  - `birth` → `T.success` (зелёный)
  - `hybrid` → `#C77DFF` (фиолетовый)
  - `wild` → `#8E8E93` (серый)
- Формат строки: `t<tick>  <type>  <● playerName> (<x>,<y>)`
- `title="Click to step back to tick N"` для Playwright-запросов

---

## Генерация событий в SandboxScreen

Событии генерируются в `onEvents`-коллбэке `LangtonField`:

```ts
onEvents={(stepEvents) => {
  const newEvents: LogEvent[] = [];

  // Deaths
  for (const { ant } of stepEvents.deaths) {
    newEvents.push({
      id: ++eventIdCounter.current,
      tick: sim.tick,
      type: 'death',
      x: ant.x, y: ant.y,
      ownerIdx: ant.ownerIdx,
    });
  }

  // Clashes
  for (const clash of stepEvents.clashes) {
    newEvents.push({ type: 'clash', meta: { ants: clash.ants.length }, ... });
  }

  // Captures, births, hybrids, wilds — аналогично

  // Ring buffer (max 500):
  setLiveStats(prev => ({
    ...prev,
    events: [...prev.events, ...newEvents].slice(-500),
  }));
}}
```

---

## Связанные страницы

- [`API-state`](./API-state) — `LogEvent`, `LogEventType`, `SandboxLiveStats`
- [`API-LiveStatsContext`](./API-LiveStatsContext) — контекст откуда `EventsTab` читает события
- [`API-computeHighlights`](./API-computeHighlights) — highlights на основе событий
- [`API-simSnapshot`](./API-simSnapshot) — step back куда прыгают по клику
- [`Frontend`](./Frontend) — SandboxScreen, StatsTab
