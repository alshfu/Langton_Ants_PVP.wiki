# API: spriteLoader.ts

**Путь:** `langton-arena-web/src/lib/spriteLoader.ts`

Загрузчик и кэш спрайтов из `public/skins/kenney/`. Поддерживает SSR,
делает graceful fallback при 404 или сетевых ошибках.

---

## Внутренние типы

### `SpriteEntry` _(не экспортируется)_

```typescript
interface SpriteEntry {
  img:       HTMLImageElement;
  attempted: boolean;   // загрузка завершилась (успех или ошибка)
  failed:    boolean;   // 404 / network error
}
```

Хранится в `Map<string, SpriteEntry>` (`cache`) в замыкании модуля.

---

## Функции

### `getSprite(skinId)`

```typescript
export function getSprite(skinId: string): HTMLImageElement | null
```

Получить спрайт по ID.

**Алгоритм:**
1. Если `window === undefined` — возвращает `null` (SSR safety).
2. Если спрайт в кэше и не упал → возвращает `HTMLImageElement`.
3. Если спрайт в кэше и `failed === true` → возвращает `null`.
4. Если `skinId` не найден в `KENNEY_SKINS` → возвращает `null`.
5. Иначе — создаёт `new Image()`, стартует загрузку, пишет в кэш, возвращает `img`.

**Важно:** возвращённый элемент может ещё не быть загружен. Перед рисованием проверять:

```typescript
const sprite = getSprite(skinId);
if (sprite && sprite.complete && sprite.naturalWidth > 0) {
  ctx.drawImage(sprite, cx - r, cy - r, r * 2, r * 2);
} else {
  // fallback: drawShape(...)
}
```

| Параметр | Тип | Описание |
|----------|-----|----------|
| `skinId` | `string` | ID скина из `KENNEY_SKINS` (e.g. `'cat'`) |

**Возвращает:** `HTMLImageElement | null`

---

### `skinIdForPlayer(playerIndex)`

```typescript
export function skinIdForPlayer(playerIndex: number): string
```

Маппинг индекса игрока на ID скина. Циклит по `KENNEY_SKINS.length` если игроков > 10.

```typescript
skinIdForPlayer(0)   // → 'cat'
skinIdForPlayer(10)  // → 'cat' (цикл)
skinIdForPlayer(11)  // → 'dog'
```

| Параметр | Тип | Описание |
|----------|-----|----------|
| `playerIndex` | `number` | 0-based индекс игрока |

**Возвращает:** `string` — ID скина

---

### `_clearSpriteCache()`

```typescript
export function _clearSpriteCache(): void
```

Очищает внутренний кэш и сбрасывает флаг предупреждения. **Только для тестов.**

```typescript
import { _clearSpriteCache } from '@lib/spriteLoader';

beforeEach(() => {
  _clearSpriteCache();
});
```

---

## Поведение при ошибках

- При первой ошибке загрузки любого спрайта выводится `console.warn`:
  ```
  [skins] Kenney sprites not found in public/skins/kenney/.
  Add PNG files (e.g. cat.png, dog.png) or use 'shape' skin pack.
  ```
- Предупреждение печатается **один раз** за сессию (`warnedMissing` флаг).
- Все последующие запросы к упавшему `skinId` возвращают `null` без повторных попыток.

---

## Связанные модули

- [`skins.ts`](./API-skins) — реестр `KENNEY_SKINS`
- [`antShapes.ts`](./API-antShapes) — fallback процедурные формы
