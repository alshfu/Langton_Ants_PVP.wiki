# API · `core/contract/replay.ts`

> **Stage 7 · Replay format contract.** Описывает структуру `Replay` — компактного и детерминированно воспроизводимого матча.

`Replay = SandboxConfig + timeline of deploy inputs`. Воспроизведение — тот же engine с тем же конфигом и теми же inputs в те же тики → **bit-identical результат** (благодаря детерминизму Stage 3+).

---

## Типы

### `DeployAction`

Атомарная запись действия игрока в run mode:

```ts
interface DeployAction {
  tick: number;        // тик когда был сделан клик
  playerIdx: number;   // индекс по cfg.players
  x: number;           // координата деплоя
  y: number;
}
```

### `ReplayMetadata`

Лёгкий объект для UI-списка — хранится в `langton.replays.index`:

```ts
interface ReplayMetadata {
  id: string;            // 'replay-<timestamp>-<rnd6>'
  name: string;          // user-defined или auto
  createdAt: number;     // ms since epoch
  durationTicks: number;
  deployCount: number;
  presetName?: string;   // если основан на пресете
}
```

### `Replay`

Полный объект — хранится в `langton.replay.<id>`:

```ts
interface Replay {
  version: 1;                        // REPLAY_FORMAT_VERSION
  metadata: ReplayMetadata;
  config: SandboxConfig;             // полная конфигурация → bit-identical replay
  deployTimeline: DeployAction[];    // хронологический порядок (tick ascending)
}
```

### Константы

```ts
export const REPLAY_FORMAT_VERSION = 1;
```

`version: 1` гарантирует совместимость. Любое нарушение формата (изменение SandboxConfig schema, новые поля Engine) **требует bump** этой константы и стратегии миграции.

---

## Инварианты

| Инвариант | Проверка |
|-----------|----------|
| `deployTimeline` отсортирован по `tick` ascending | По построению — recording UI append-only |
| `playerIdx < config.players.length` | Validation в `smoke-test-replays.mjs` |
| `0 ≤ x < width`, `0 ≤ y < height` | Validation in audit + UI deployValidation |
| `version === 1` | Все load helpers отвергают другие версии |

---

## Связанные модули

- [[API-replayStorage]] — localStorage CRUD над `Replay`
- [[API-urlShare]] — encode `Replay` для URL share / JSON export
- [[API-ReplaysTab]] — UI вкладка для управления replays
- [[API-state]] — `SandboxConfig` (часть `Replay`)
- [[API-engine]] — детерминированный движок (replay reliability)
