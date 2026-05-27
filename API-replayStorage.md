# API · `lib/replayStorage.ts`

> **Stage 7 · LocalStorage CRUD для Replay-объектов.** Двухуровневая схема: компактный индекс метаданных + полные replay-файлы по ID. Лимит 30 записей с FIFO-эвикцией.

---

## Схема ключей

```
langton.replays.index   →  ReplayMetadata[]
langton.replay.<id>     →  Replay  (full)
```

Разделение **намеренное**: индекс читается часто (UI список), полные replay — редко (только при playback). Парсить большой JSON каждый раз для рендера списка — нецелесообразно.

---

## API

### `listReplays(): ReplayMetadata[]`

Возвращает массив метаданных. Безопасно — пустой массив при отсутствии ключа, parse error или non-array значении.

```ts
const replays = listReplays();
replays.sort((a, b) => b.createdAt - a.createdAt);  // новые сверху
```

### `saveReplay(replay): { saved: boolean; evictedId?: string }`

Сохраняет полный replay и обновляет индекс. **FIFO-eviction**: при достижении `REPLAYS_MAX = 30` удаляется самый старый (по `createdAt`).

```ts
const result = saveReplay(replay);
if (!result.saved) console.error('Storage full');
if (result.evictedId) console.log(`Evicted: ${result.evictedId}`);
```

Эвикция атомарная: сначала удаляется полный replay из storage, затем фильтруется индекс.

### `loadReplay(id): Replay | null`

Загружает полный replay. Возвращает `null` при:
- отсутствии ключа `langton.replay.<id>`
- невалидном JSON
- неправильной версии (`version !== 1`)
- отсутствии обязательных полей (`metadata`, `config`, `deployTimeline`)

### `deleteReplay(id): boolean`

Удаляет полный replay + убирает из индекса. Возвращает `false` при storage error.

### `clearAllReplays(): void`

Очищает **все** replays — используется в тестах и при reset settings. Итерирует индекс, удаляет полные, потом сам индекс.

### `generateReplayId(): string`

```
replay-<Date.now()>-<6-char random>
```

Достаточно для практической уникальности (collision при < 1 / 10⁹ операций).

### Константы

```ts
export const REPLAYS_LIMIT = 30;  // алиас REPLAYS_MAX для UI «5/30 saved»
```

---

## Размеры

| Replay | Размер JSON | Comment |
|--------|-------------|---------|
| Мини (50 ticks, 1 deploy) | ~270 B | Из E2E round-trip теста |
| Средний (500 ticks, 10 deploys) | ~1.5–2 KB | Типичный матч |
| Большой (5000 ticks, 100 deploys) | ~8–12 KB | Длинная сессия |

При 30 максимальных replays средняя нагрузка на localStorage — **<500 KB**, что значительно ниже типичного лимита домена (~5 MB).

---

## Тесты

`src/lib/replayStorage.test.ts` — 10 тестов:

- `listReplays` пуст по умолчанию
- `saveReplay` пишет + индекс обновляется
- `saveReplay` возвращает `evictedId` при overflow
- `loadReplay` отвергает `version !== 1`
- `loadReplay` отвергает malformed JSON
- `deleteReplay` убирает из обоих ключей
- `clearAllReplays` чистит все

---

## Связанные модули

- [[API-replay]] — формат `Replay` / `ReplayMetadata`
- [[API-urlShare]] — share URL и JSON export/import
- [[API-ReplaysTab]] — UI потребитель
