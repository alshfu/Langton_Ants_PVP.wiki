# API: skins.ts

**Путь:** `langton-arena-web/src/core/shared/skins.ts`

Реестр скинов-существ из опционального Kenney CC0 спрайт-пака.
Маппинг: индекс игрока → визуальный персонаж.

---

## Интерфейсы

### `CreatureSkin`

```typescript
export interface CreatureSkin {
  id:       string;  // Идентификатор файла без расширения (e.g. 'cat')
  creature: string;  // Имя для UI (e.g. 'Cat')
  emoji:    string;  // Emoji-fallback если PNG не загрузился
}
```

| Поле | Тип | Описание |
|------|-----|----------|
| `id` | `string` | Имя файла в `public/skins/kenney/{id}.png` |
| `creature` | `string` | Читаемое имя персонажа |
| `emoji` | `string` | Fallback символ для Canvas/UI при отсутствии PNG |

---

## Константы

### `KENNEY_SKINS`

```typescript
export const KENNEY_SKINS: ReadonlyArray<CreatureSkin>
```

Неизменяемый массив из **10** предустановленных скинов.

| Индекс | `id` | `creature` | `emoji` |
|--------|------|-----------|---------|
| 0 | `cat` | Cat | 🐱 |
| 1 | `dog` | Dog | 🐶 |
| 2 | `spider` | Spider | 🕷 |
| 3 | `panda` | Panda | 🐼 |
| 4 | `mole` | Mole | 🦫 |
| 5 | `termite` | Termite | 🐜 |
| 6 | `human` | Human | 🧑 |
| 7 | `capybara` | Capybara | 🦫 |
| 8 | `dinosaur` | Dinosaur | 🦖 |
| 9 | `pony` | Pony | 🦄 |

---

## Файловая структура

PNG-файлы кладутся в:

```
langton-arena-web/
  public/
    skins/
      kenney/
        cat.png       ← 32×32 px PNG
        dog.png
        spider.png
        ...
```

Если файлы отсутствуют — `spriteLoader.ts` делает fallback на процедурные формы из `antShapes.ts`. Предупреждение в консоли печатается **один раз**.

---

## Связанные модули

- [`spriteLoader.ts`](./API-spriteLoader) — загрузчик и кэш PNG по `id`
- [`antShapes.ts`](./API-antShapes) — процедурные формы (fallback)
- [`state.ts`](./API-state) — `SandboxConfig.skinPack: 'shape' | 'kenney'`
