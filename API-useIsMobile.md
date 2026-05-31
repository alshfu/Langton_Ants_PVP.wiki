# API · useIsMobile

Stage 12 reactive hook для mobile-first layout.

## `lib/useIsMobile.ts`

```ts
function useIsMobile(breakpoint = 720): boolean
```

Возвращает `true`, если `window.innerWidth ≤ breakpoint`. Слушает `resize` и `orientationchange`, чтобы reactively обновлять компоненты при переключении ориентации устройства.

```ts
const isMobile = useIsMobile();
return isMobile
  ? <TabStrip orientation="horizontal" />
  : <TabStrip orientation="vertical" />;
```

## Где используется

- `SandboxScreen.tsx` — column vs row layout, sidebar vs top TabStrip, padding/overflow.
- `screens/sandbox/TransportBar.tsx` — flexWrap + только essential controls на mobile.
- `screens/sandbox/TabStrip.tsx` — orientation prop.
- `MatchScreen.tsx` — скрытие meta-chips (seed, match-id, gridType) на mobile.
- `BotInviteDialog.tsx` — компактнее padding/gap.
- `ProfileScreen.tsx` / `LeaderboardScreen.tsx` — узкие columns + меньше padding.

## Breakpoint

`720px` — iPad portrait и любой смартфон в landscape подпадают под mobile. Desktop layout с 340px sidebar требует ~720px минимум, иначе canvas сжимается.

## SSR safety

`typeof window === 'undefined'` → возвращает `false` (desktop по умолчанию). Никакого hydration mismatch у Vite не возникает — приложение чисто CSR.

См. также: [[Frontend]] · [[Devlog]]
