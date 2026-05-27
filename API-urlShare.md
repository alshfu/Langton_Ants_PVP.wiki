# API · `lib/urlShare.ts`

> **Stage 7 · URL share + JSON export/import для presets и replays.** Использует [lz-string](https://github.com/pieroxy/lz-string) `compressToEncodedURIComponent` + типизированный payload с версионированием.

---

## Размеры payload в URL

| Объект | Размер URL |
|--------|------------|
| Мини SandboxConfig (1 player, 10×10) | ~500–1500 chars |
| Полный config (10 муравьёв) | ~1500–3000 chars |
| Replay 500 ticks, 10 deploys | ~2000–3500 chars |
| Replay 5000 ticks, 100 deploys | ~8000–12000 chars |

> Chrome принимает URL до 32K chars, Safari ~80K. Если URL длиннее 30000 — UI предлагает скачать `.json`.

---

## URL-параметры

| Параметр | Значение | Что внутри |
|----------|----------|------------|
| `?p=...` | `URL_PARAM_PRESET` | сжатый `SandboxConfig` |
| `?r=...` | `URL_PARAM_REPLAY` | сжатый `Replay` |

---

## Encode

```ts
encodePresetForUrl(config: SandboxConfig): string
encodeReplayForUrl(replay: Replay): string
buildShareUrl(encoded: string, kind: 'preset' | 'replay'): string
```

Сериализация:

```
JSON.stringify({ kind, version: URL_FORMAT_VERSION, data })
  → LZString.compressToEncodedURIComponent(...)
  → URL-safe base64-like string
```

`buildShareUrl` склеивает `${origin}${pathname}?p=<encoded>` или `?r=<encoded>`. Работает с GH Pages base path (`/Langton_Ants_PVP/`).

---

## Decode

```ts
decodeFromUrl(encoded: string): DecodeResult
parseSharedFromCurrentUrl(): DecodeResult | null
clearSharedFromUrl(): void
```

`DecodeResult` — defensive structure:

```ts
{ ok: boolean; kind?: 'preset' | 'replay'; data?: ...; reason?: string }
```

Гарантирует валидацию:
- Decompression не упал
- JSON parse прошёл
- `kind` присутствует и распознан
- `version === URL_FORMAT_VERSION` (отвергает старые форматы)
- Для replay: `version === REPLAY_FORMAT_VERSION` И `Array.isArray(deployTimeline)`

`parseSharedFromCurrentUrl()` читает `window.location.search`, пробует сначала `?p`, потом `?r`. **Вызывается из [[Router]]** при mount приложения.

`clearSharedFromUrl()` использует `history.replaceState` — убирает share-параметры **без перезагрузки** страницы, чтобы F5 не перезагружал тот же payload снова.

---

## JSON file export/import

```ts
downloadJson(filename: string, data: SandboxConfig | Replay): void
parseJsonFile(text: string): ParsedJsonFile
```

`downloadJson`:
1. `new Blob([JSON.stringify(data, 2)], { type: 'application/json' })`
2. `URL.createObjectURL`, `a.click()`, cleanup
3. **setTimeout 100ms перед revoke** — некоторые браузеры теряют link при немедленном revoke

`parseJsonFile` distinguish — по полям объекта:
- Есть `metadata` + `config` + `deployTimeline` → `replay`
- Есть `players` + `width` + `height` → `preset`
- Иначе → ошибка

Гарантирует обратную совместимость для разных форматов экспорта.

---

## Тесты

`src/lib/urlShare.test.ts` — 14 тестов:

- Encode/decode preset round-trip
- Encode/decode replay round-trip
- Decode отвергает empty / malformed / неверную версию
- Decode отвергает replay с неверной версией формата
- `parseSharedFromCurrentUrl` читает `?p=` и `?r=`
- `parseSharedFromCurrentUrl` возвращает `null` без параметров
- `parseJsonFile` распознаёт preset
- `parseJsonFile` распознаёт replay
- `parseJsonFile` отвергает нераспознанный JSON

---

## Версионирование

```ts
export const URL_FORMAT_VERSION = 1;
```

Любое breaking-change в LZ-string алгоритме или payload structure → bump этой константы + миграция в `decodeFromUrl`. Сейчас single version.

---

## Связанные модули

- [[API-replay]] — `Replay` контракт
- [[API-replayStorage]] — куда сохраняется decoded replay при URL-load
- [[Router]] — где вызывается `parseSharedFromCurrentUrl`
