# API: storage.ts

**Путь:** `langton-arena-web/src/lib/storage.ts`

Обёртка над `localStorage` с версионированием схемы, `try/catch` и graceful fallback
на in-memory `Map` (SSR, private mode, QuotaExceeded).

---

## Внутренняя схема

Все данные оборачиваются в конверт перед записью в `localStorage`:

```typescript
interface Envelope<T> {
  v:       number;  // SCHEMA_VERSION (текущий: 1)
  data:    T;
  savedAt: number;  // Date.now() в момент сохранения
}
```

Ключи имеют префикс `langton.` — например, ключ `'sandbox.config'`
хранится как `langton.sandbox.config`.

---

## Константы

| Константа | Значение | Описание |
|-----------|----------|----------|
| `PREFIX` | `'langton.'` | Префикс всех ключей |
| `SCHEMA_VERSION` | `1` | Версия схемы конверта |

---

## Функции

### `load<T>(key)`

```typescript
export function load<T>(key: string): T | null
```

Прочитать и десериализовать значение.

**Возвращает `null` если:**
- Ключ отсутствует в хранилище
- JSON битый (очищает ключ, чтобы не возвращать ошибку повторно)
- Версия схемы (`env.v`) не совпадает с `SCHEMA_VERSION`

```typescript
const cfg = load<SandboxConfig>('sandbox.config');
if (cfg) { /* используем */ }
```

| Параметр | Тип | Описание |
|----------|-----|----------|
| `key` | `string` | Ключ без префикса `langton.` |

---

### `save<T>(key, data)`

```typescript
export function save<T>(key: string, data: T): boolean
```

Сериализовать и сохранить значение.

**Возвращает:**
- `true` — запись попала в `localStorage`
- `false` — запись попала только в memory-fallback (quota/private/SSR)

```typescript
save('sandbox.config', config);
```

| Параметр | Тип | Описание |
|----------|-----|----------|
| `key` | `string` | Ключ без префикса |
| `data` | `T` | Любой JSON-сериализуемый объект |

---

### `remove(key)`

```typescript
export function remove(key: string): void
```

Удалить ключ из `localStorage` и memory-fallback.

```typescript
remove('sandbox.config');
```

---

### `debounceSave<T>(key, delayMs)`

```typescript
export function debounceSave<T>(key: string, delayMs: number): (data: T) => void
```

Фабрика debounce-функции для частых записей (например, при перемещении ползунка).

```typescript
// Один раз создаём:
const persist = debounceSave<SandboxConfig>('sandbox.config', 500);

// Вызываем при каждом изменении — реально пишет не чаще 1 раза в 500 мс:
persist(newConfig);
```

| Параметр | Тип | Описание |
|----------|-----|----------|
| `key` | `string` | Ключ без префикса |
| `delayMs` | `number` | Задержка перед записью в мс |

**Возвращает:** функцию `(data: T) => void`

---

## Fallback-стратегия

```
localStorage доступен?
  YES → читаем/пишем localStorage
  NO  → используем in-memory Map (теряется при перезагрузке страницы)
```

Причины недоступности localStorage:
- SSR (нет `window`)
- Браузер в private mode
- `QuotaExceededError` при записи

---

## Тесты

Покрыто в `src/lib/storage.test.ts`:

| Тест | Что проверяет |
|------|---------------|
| save + load round-trip | Сохранение и чтение сложного объекта |
| missing key → null | Отсутствующий ключ возвращает null |
| remove → null | Удалённый ключ возвращает null |
| corrupted JSON → null | Битый JSON обрабатывается gracefully |
| complex nested objects | Вложенные объекты/массивы не теряют данные |
| overwrite | Перезапись возвращает новое значение |

Запуск: `pnpm test` в `langton-arena-web/`
