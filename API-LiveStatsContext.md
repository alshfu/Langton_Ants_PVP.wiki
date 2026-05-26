# API: LiveStatsContext.tsx

**Путь:** `langton-arena-web/src/state/LiveStatsContext.tsx`

Отдельный React контекст для live-статистики симуляции. Намеренно вынесен из `AppState` —
обновляется каждые 5 тиков (несколько раз в секунду), и re-render через AppState затронул бы
всё дерево. Локальный контекст обновляет только подписчиков.

---

## Компоненты и хуки

### `LiveStatsProvider`

```typescript
export function LiveStatsProvider({
  value,
  children,
}: {
  value: SandboxLiveStats;
  children: React.ReactNode;
}): JSX.Element
```

Provider-компонент. Оборачивает `SandboxScreen` целиком:

```tsx
// В SandboxScreen.tsx:
<LiveStatsProvider value={liveStats}>
  {/* всё дерево */}
</LiveStatsProvider>
```

`liveStats` — state из `useState<SandboxLiveStats>`, обновляется в `onTick` каждые 5 тиков.

---

### `useLiveStats()`

```typescript
export function useLiveStats(): SandboxLiveStats
```

Хук для чтения live-статистики. Используется в `StatsTab`.

**Возвращает:** `SandboxLiveStats` — текущее состояние статистики.

**Safe fallback:** если контекст не подключён (компонент вне `SandboxScreen`) — возвращает
пустые нулевые stats, не бросает ошибку.

```tsx
function StatsTab() {
  const stats = useLiveStats();
  return <div>Tick: {stats.tick}</div>;
}
```

---

## Архитектурное решение

```
AppState (React Context)          LiveStatsContext (отдельный контекст)
  ├── sandbox config         ←→     ├── tick
  ├── sandboxRuntime.mode           ├── perPlayer { alive, born, lost, ... }
  └── userPresets                   ├── territoryHistory [200 точек]
                                    └── totals { births, deaths, ... }
```

Счётчики копятся в `useRef` (без re-render'а) на каждый event.  
В `SandboxLiveStats` state пушится только каждые 5 тиков из `onTick`.

---

## Связанные модули

- [`state.ts`](./API-state) — `SandboxLiveStats`, `PlayerLiveStats`
- [`StatsTab.tsx`](./API-StatsTab) — потребитель через `useLiveStats()`
- `SandboxScreen.tsx` — источник данных (`onEvents` + `onTick`)
