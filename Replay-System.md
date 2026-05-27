# Replay System

> **Stage 7 (Frontend, Sandbox).** Полная инфраструктура replay-инпутов: запись, сохранение, воспроизведение, share. Полностью клиентская реализация (без бэкенда).

---

## Идея

Симуляция Langton полностью **детерминирована**: один и тот же `SandboxConfig` + одинаковые deploy-inputs в те же тики = bit-identical результат (см. [[Game-Engine#детерминизм]]).

Вместо записи каждого кадра сохраняется только **timeline inputs**:

```ts
interface Replay {
  version: 1;
  metadata: ReplayMetadata;
  config: SandboxConfig;           // ~1KB — полная конфигурация
  deployTimeline: DeployAction[];  // ~10–100 entries, ~50B each
}
```

**Типичный размер:** 1.5–3 KB для среднего матча (vs MB для frame-by-frame).

---

## Архитектура

```mermaid
flowchart LR
    A[User clicks Run] --> B[SandboxScreen<br/>snapshot startConfig]
    B --> C[Engine runs ticks]
    C --> D{Deploy click?}
    D -- yes --> E[Push DeployAction<br/>to session.deploys]
    D -- no  --> C
    E --> C
    C --> F[User stops & Save]
    F --> G[ReplaysTab.handleSave]
    G --> H[saveReplay → localStorage]
    H --> I[Available in Saved replays list]

    I --> J[User clicks Play]
    J --> K[loadReplay → restore config]
    K --> L[Re-run engine, replay deploys at same ticks]
    L --> M[bit-identical result]
```

---

## Запись

`SandboxScreen` держит `sessionRef`:

```ts
const sessionRef = useRef<CurrentSession>({
  deploys: [],
  startConfig: null,
  currentTick: 0,
});
```

При переходе **edit → run** (нажатие Run):
1. `startConfig = structuredClone(state.sandbox)` — снимок текущей конфигурации
2. `deploys = []`, `currentTick = 0`
3. Engine стартует с этим config + seed

При каждом deploy click:
```ts
sessionRef.current.deploys.push({
  tick: sim.tick,
  playerIdx,
  x, y,
});
```

На `Pause`/`Reset` сессия остаётся в памяти — `ReplaysTab.handleSave` доступен до явного `Reset` или нового `Run`.

---

## Сохранение

`ReplaysTab.handleSave`:

```ts
const replay: Replay = {
  version: 1,
  metadata: {
    id: generateReplayId(),                 // 'replay-<ts>-<rnd>'
    name: saveName.trim() || `Session at t${session.currentTick}`,
    createdAt: Date.now(),
    durationTicks: session.currentTick,
    deployCount: session.deploys.length,
  },
  config: session.startConfig!,
  deployTimeline: [...session.deploys],
};
saveReplay(replay);                          // [[API-replayStorage]]
```

См. [[API-replayStorage]] для деталей: схема ключей, FIFO-эвикция (30 max), валидация.

---

## Воспроизведение

`SandboxScreen.onPlay(replay)`:

1. `loadPreset(replay.config)` — восстанавливает изначальный config
2. `setMode('run')` — стартует engine
3. На каждый tick: ищет deploys с `action.tick === sim.tick` → выпускает муравья из мешка через `applyDeploy(...)`
4. После последнего deploy остаётся в run mode — пользователь может продолжить вручную или Reset

```ts
// псевдокод playback loop
for (const action of replay.deployTimeline) {
  while (sim.tick < action.tick) stepLangton(sim);
  applyDeploy(action.playerIdx, action.x, action.y);
}
```

**Bit-identical guarantee** держится при:
- неизменности версии engine (`version: 1` в replay)
- одинаковом PRNG seed (часть `SandboxConfig.seed`)
- идентичной структуре tick → events

См. тесты `src/lib/replayPlayback.test.ts` (9 тестов) для проверки полной воспроизводимости.

---

## Share / Export

Два механизма:

### 1. URL share (`?r=<base64>`)

```
https://alshfu.github.io/Langton_Ants_PVP/?r=N4Ig1glgdgJ...
```

- `encodeReplayForUrl(replay)` — LZ-string compression (см. [[API-urlShare]])
- Типичный URL: 2–8 KB
- При open: [[Router]] вызывает `parseSharedFromCurrentUrl()`, сохраняет в localStorage с пометкой `-shared`, alerts пользователю

### 2. JSON download

- `downloadJson('replay-<safe-name>.json', replay)` — pretty-printed JSON
- Импорт: drag-drop или file picker в PresetsTab `Export / Import / Share` секции
- `parseJsonFile(text)` distinguish по полям: `metadata + config + deployTimeline` = replay

---

## Demo replays

`public/replays/` содержит 3 demo replay-файла, генерируемые скриптом `scripts/build-demo-replays.mjs`:

| Файл | Преsetname | Deploys | Duration |
|------|-----------|---------|----------|
| `demo-Defense Stand · careful builder.json` | Defense Stand | ~12 | ~500 ticks |
| `demo-Mass Deploy · wave attack.json` | Mass Deploy | ~30 | ~800 ticks |
| `demo-Surgical Strike · precision drops.json` | Surgical Strike | ~8 | ~400 ticks |

Smoke-test: `scripts/smoke-test-replays.mjs` валидирует каждый файл при сборке (структура, ordering, bounds, players idx).

---

## Версионирование

```ts
export const REPLAY_FORMAT_VERSION = 1;
```

Несовместимые изменения:
- Изменение `SandboxConfig` shape → bump version + migration
- Новое поле в `DeployAction` → bump version
- Изменение алгоритма PRNG → bump version

Все loaders (`loadReplay`, `decodeFromUrl`, `parseJsonFile`) отвергают replay с `version !== 1` явным сообщением. Это защита от silent data corruption.

---

## Тесты

| Файл | Тесты | Покрытие |
|------|-------|----------|
| `src/lib/replayPlayback.test.ts` | 9 | Bit-identical playback, ordering, edge cases |
| `src/lib/replayStorage.test.ts` | 10 | CRUD, FIFO-эвикция, версия, валидация |
| `src/lib/urlShare.test.ts` | 14 | Encode/decode round-trip, JSON file parse |
| `scripts/smoke-test-replays.mjs` | — | Build-time валидация demo-файлов |

E2E (Playwright):
- `replays_deep` секция — `localStorage` round-trip + fetch demo index
- `url_share` секция — clipboard round-trip с `Copy share URL`

См. [[E2E-Audit]] для деталей.

---

## Связанные модули

- [[API-replay]] — types & invariants
- [[API-replayStorage]] — localStorage CRUD
- [[API-urlShare]] — URL/JSON encode/decode
- [[API-ReplaysTab]] — UI
- [[Game-Engine]] — детерминизм-фундамент
- [[E2E-Audit#replays_deep]] — автотесты
