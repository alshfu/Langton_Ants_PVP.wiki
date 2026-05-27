# API · `screens/sandbox/ReplaysTab.tsx`

> **Stage 7 · Вкладка 🎬 Replays.** UI-точка управления реплеями: текущая запись, список сохранённых, export/share.

---

## Структура

```
┌─ Current session ────────────────────┐
│ ● REC · tick 234 · 5 deploys         │  ← live indicator (только run mode)
│ Name: [text input            ]       │
│ [💾 Save replay]                     │
└──────────────────────────────────────┘
┌─ Saved replays (5/30) ───────────────┐
│ Demo · Defense Stand · 12 deploys    │
│ [▶ Play]   [🗑]                       │
│ ────                                  │
│ Session at t1024 · 8 deploys · 2h ago │
│ [▶ Play]   [🗑]                       │
└──────────────────────────────────────┘
┌─ Export / Share ─────────────────────┐
│ Select replay: [v]                   │
│ [💾 Download .json]                  │
│ [🔗 Copy share URL]                  │
└──────────────────────────────────────┘
```

---

## Props

```ts
interface ReplaysTabProps {
  getCurrentSession: () => CurrentSession;
  onPlay: (replay: Replay) => void;
  onSaveSuccess?: (id: string) => void;
}

interface CurrentSession {
  deploys: DeployAction[];
  startConfig: SandboxConfig | null;
  currentTick: number;
}
```

**Lifting state up** — текущая сессия живёт в `SandboxScreen`, ReplaysTab — pure view. `onPlay` принимает replay → SandboxScreen загружает config + воспроизводит timeline.

---

## Поведение

### Recording

Live recording активно только при `state.sandboxRuntime.mode === 'run'`. В edit mode — disabled placeholder.

`canSave = recording && deploys.length > 0 && startConfig != null` — кнопка Save active только при наличии хотя бы одного deploy и зафиксированного `startConfig`. Это гарантирует, что без deploys мы не плодим мусор.

### Save

```ts
const replay: Replay = {
  version: 1,
  metadata: {
    id: generateReplayId(),
    name: saveName.trim() || `Session at t${session.currentTick}`,
    createdAt: Date.now(),
    durationTicks: session.currentTick,
    deployCount: session.deploys.length,
  },
  config: session.startConfig,        // зафиксированный на момент Run
  deployTimeline: [...session.deploys],
};
saveReplay(replay);                    // → [[API-replayStorage]]
```

Имя по умолчанию — `Session at t<tick>`. Errors всплывают через `setError`.

### Play

`onPlay(replay)` делегируется наверх. `SandboxScreen`:
1. `loadPreset(replay.config)` — восстанавливает изначальный config
2. Запускает run mode
3. Перематывает `deployTimeline` в исходные тики

См. [[Replay-System#playback]] для деталей playback-loop.

### Delete

Confirm-prompt → `deleteReplay(id)` → refresh list.

---

## Export / Share — `ReplayExportSection`

Подкомпонент. Принимает `list` + `getReplay`:

**Download .json**
1. Lazy-import `downloadJson` из [[API-urlShare]]
2. Safe filename: `replay-${name.replace(/[^a-z0-9-]/gi, '_').slice(0, 40)}.json`
3. Полный `Replay` JSON pretty-printed

**Copy share URL**
1. Lazy-import `encodeReplayForUrl` + `buildShareUrl`
2. Compress → `?r=<base64>`
3. Если URL > 30000 chars → отказ с подсказкой использовать Download
4. `navigator.clipboard.writeText(url)` или fallback `window.prompt`

---

## A11y / UX

- `<input type="text">` для имени — autofocus, placeholder
- Disabled state у Save: `cursor: 'not-allowed'`, серая палитра
- Empty state саvanned replays — dashed border + suggestion text
- Toast/error внутри секции — не обрывает workflow

---

## Связанные

- [[API-replay]] — формат
- [[API-replayStorage]] — CRUD
- [[API-urlShare]] — export/import
- [[Replay-System]] — общая архитектура playback
