# Frontend

Два фронтенда в репозитории:

| Папка | Стек | Статус |
|-------|------|--------|
| `ux-prototype/` | Vanilla JSX, без сборки | Прототип v1, референс |
| `langton-arena-web/` | React 18 + Vite + TypeScript | **Актуальный** |

---

## langton-arena-web

### Структура

```
src/
├── main.tsx              ← Точка входа React
├── App.tsx               ← Корневой компонент
├── core/                 ← Копия shared game engine
│   ├── langton/          (engine, prng, rules)
│   ├── contract/         (AppState types)
│   └── shared/           (constants, formatting)
├── screens/              ← 10 экранов
├── ui/                   ← Базовые UI-компоненты
├── state/                ← AppState (React Context)
├── theme/                ← Темизация
├── i18n/                 ← Локализация
├── router/               ← Роутинг
├── components/           ← LangtonField (Canvas)
└── lib/                  ← Утилиты (audio)
```

### Алиасы путей (vite.config.ts)

```ts
'@'          → src/
'@core'      → src/core/
'@theme'     → src/theme/
'@i18n'      → src/i18n/
'@state'     → src/state/
'@ui'        → src/ui/
'@screens'   → src/screens/
'@router'    → src/router/
'@lib'       → src/lib/
```

---

## Экраны

| Файл | Экран |
|------|-------|
| `MenuScreen.tsx` | Главное меню |
| `MatchmakingScreen.tsx` | Поиск матча, очередь |
| `LobbyScreen.tsx` | Лобби перед матчем |
| `MatchScreen.tsx` | Live HUD во время матча |
| `ResultScreen.tsx` | Итоги, XP/SR дельты |
| `ProfileScreen.tsx` | Профиль, история, статистика |
| `SandboxScreen.tsx` | Песочница (web-only) |
| `SettingsScreen.tsx` | Настройки (8 категорий) |
| `ChangelogScreen.tsx` | Список изменений |
| `CreditsScreen.tsx` | Авторы |

---

## AppState

Единый источник состояния через React Context:

```ts
// src/state/AppStateProvider.tsx
const AppStateContext = createContext<AppState>(defaultState)
```

Структура состояния (10 под-состояний):

```ts
interface AppState {
  menu:        MenuState
  matchmaking: MatchmakingState
  lobby:       LobbyState
  match:       MatchState        // live сетка, муравьи, HP, события
  result:      ResultState
  reward:      RewardState
  tutorial:    TutorialState
  profile:     ProfileState
  sandbox:     SandboxState
  settings:    SettingsState
}
```

---

## Темизация

```ts
// src/theme/tokens.ts
export const tokens = {
  colors: { bg, surface, text, accent, danger, success, ... },
  spacing: { xs, sm, md, lg, xl },
  radius:  { sm, md, lg, full },
  shadow:  { sm, md, lg },
}
```

```tsx
// src/theme/ThemeProvider.tsx
<ThemeProvider theme="dark">
  <App />
</ThemeProvider>
```

Темы: `dark` | `light` | `high-contrast` | `colorblind-deuteranopia` | `colorblind-protanopia` | `colorblind-tritanopia`

---

## Локализация

```ts
// src/i18n/translations.ts
export const translations = {
  en: { 'menu.play': 'Play', ... },
  ru: { 'menu.play': 'Играть', ... },
  // + uk, de, es, fr, zh, ja, ko, pt
}
```

```tsx
const { t } = useI18n()
<button>{t('menu.play')}</button>
```

---

## LangtonField — Canvas компонент

```tsx
// src/components/LangtonField.tsx
<LangtonField
  grid={matchState.grid}
  ants={matchState.ants}
  width={600}
  height={600}
/>
```

Использует `useRef<HTMLCanvasElement>` + `requestAnimationFrame` для рендера сетки.
