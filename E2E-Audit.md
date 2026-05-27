# E2E Audit

> **scripts/e2e-audit.mjs v4.0 — professional Playwright-based audit.** Прогоняет 27 секций по задеплоенному сайту: web vitals, network, все 11 табов, transport, canvas, replays, URL share, multi-viewport, A11y. Артефакты — JSON/MD отчёт + скриншоты.

---

## Запуск

```bash
# Минимальный — продакшн (default rules)
AUDIT_BASE=https://alshfu.github.io/Langton_Ants_PVP node scripts/e2e-audit.mjs

# С окном (отладка)
AUDIT_HEADED=1 AUDIT_BASE=... node scripts/e2e-audit.mjs

# Strict — WARN тоже считать FAIL
AUDIT_STRICT=1 AUDIT_BASE=... node scripts/e2e-audit.mjs

# Только указанные секции
AUDIT_ONLY=boot,tabs,replays_deep AUDIT_BASE=... node scripts/e2e-audit.mjs
```

Exit codes:
- `0` — all green (или WARN при strict=0)
- `1` — есть FAIL (или WARN при strict=1)
- `2` — необработанное исключение

---

## Секции (27)

| # | Секция | Что проверяет |
|---|--------|---------------|
| 1 | `boot` | Загрузка страницы, title, нет console-errors |
| — | `vitals` (внутри boot) | TTFB / FCP / LCP / DOM Ready |
| 2 | `nav` | Переход в Sandbox |
| 3 | `tabs` | Открытие **11 табов** (presets, players, ants, stats, events, field, combat, birth, mutations, visual, replays) |
| 4 | `presets_deep` | Fetch + validate **каждого** preset JSON |
| 5 | `presets` | UI loading пресета из списка |
| 6 | `players` / `ants` / `field` / `combat` / `birth` / `mutations` / `visual` | Слайдеры + тогглы каждого таба |
| 7 | `mutations_content` | Проверка наличия mutation triggers + win conditions |
| 8 | `stats` | Charts canvas, tick counter, territory % |
| 9 | `events` | Filter chips + event cards |
| 10 | `heatmaps` | 3 mode switch (deaths/captures/contested) |
| 11 | `highlights` | 5 highlight types rendered |
| 12 | `deploy` | Stage 6 — reserve chip, deploy button, mini block |
| 13 | `replays_deep` | localStorage round-trip + demo replays index fetch |
| 14 | `url_share` | Export/Import/Share buttons + clipboard round-trip |
| 15 | `transport` | Run/Pause/Reset, Steps +1/+5/+25/-1, Speed ×0.25..×16, TPS slider, Re-roll |
| 16 | `canvas` | LMB/Shift+LMB/RMB clicks, wheel zoom, corners |
| 17 | `pixel` | **Canvas pixel-diff** — before/after running ensures engine actually animates |
| 18 | `stress` | 5s FPS measurement (target ≥30, fail <15) |
| 19 | `a11y` | Buttons/images/inputs labels |
| 20 | `viewports` | Render check at 1440/1280/768/480 px |
| 21 | `memory` | `performance.memory` heap usage |
| 22 | `network` | Total requests, 404s, transferred KB by content-type |

---

## Web Vitals

| Метрика | Good | Needs improvement | Poor |
|---------|------|-------------------|------|
| TTFB | <600ms | <1500ms | ≥1500ms (info-only) |
| FCP | <1800ms | <3000ms | ≥3000ms (FAIL) |
| LCP | <2500ms | <4000ms | ≥4000ms (FAIL) |

> Замеры через `performance.getEntriesByType('paint')` + `PerformanceObserver({type:'largest-contentful-paint', buffered:true})`. На GH Pages cold-start LCP/FCP могут быть >5s — это **truthful baseline**, не дефект audit.

---

## Pixel-diff

Уникальная проверка: canvas screenshot **до** Run vs **после** 1.2с Run. Сравнение byte-by-byte:

```js
if (buf1.length !== buf2.length || !buf1.equals(buf2)) {
  pass('PIXEL', 'Canvas animation', `...`);
} else {
  fail('PIXEL', 'Canvas animation', 'engine may be frozen');
}
```

Дешёвая, но мощная защита от регрессий: если engine не двигает муравьёв (фриз, broken raf-loop), pixel-diff моментально это обнаружит.

---

## Network audit

Слушаются `request` / `response` / `requestfailed`:

```
NETWORK = {
  requests,         // общее число
  failed,           // status >= 400
  fourOhFour,       // только 404
  totalBytes,
  byType: {         // по content-type
    js, css, html, json, font, image, other
  }
}
```

Финальная таблица в отчёте показывает структуру: сколько KB JS, JSON, fonts. Помогает обнаружить регрессии bundle size.

---

## A11y smoke

```js
{
  buttonsTotal, buttonsNoLabel,    // textContent || aria-label || title
  images, imagesNoAlt,              // alt attribute
  inputs, inputsNoLabel,            // aria-label || <label for=> || parent <label> || placeholder
}
```

Не претендует на полный axe-core, но покрывает базовый smoke: нет ли «безымянных» кнопок и инпутов, которые ломают screen reader.

---

## Multi-viewport

После основных тестов — итеративно меняет viewport:

| Profile | Размер |
|---------|--------|
| desktop | 1440 × 900 |
| laptop  | 1280 × 800 |
| tablet  | 768 × 1024 |
| mobile  | 480 × 800 |

Проверяет — нет ли JS-ошибок при layout shift на узких экранах. Скрин каждого профиля → `/tmp/audit-viewport-<name>.png`.

---

## Артефакты

| Путь | Содержимое |
|------|------------|
| `/tmp/audit-report.json` | Полный отчёт: summary, timing, metrics, network, entries |
| `/tmp/audit-report.md` | Человеко-читаемый — вставляется в DEVLOG |
| `/tmp/audit-*.png` | Скриншоты каждой секции |
| `/tmp/audit-pixel-before.png` / `-after.png` | Pixel-diff frames |
| `/tmp/audit-viewport-*.png` | Каждый viewport |

---

## Console-error policy

Allowlist (известный безвредный шум):
- `Download the React DevTools`
- `[vite] connected`, `[vite] connecting`

**Всё остальное** (`error` или `warning` уровень) — FAIL/WARN соответственно. Этот строгий подход ловит React style warnings (см. в [[CLAUDE-Recurring-Bugs]] для подробностей).

---

## CI/CD integration

```bash
# В release-pipeline:
GITHUB_ACTIONS=true npm run build && \
  deploy_to_gh_pages && \
  AUDIT_BASE=https://alshfu.github.io/Langton_Ants_PVP \
  AUDIT_STRICT=1 \
  node scripts/e2e-audit.mjs || exit 1
```

`STRICT=1` гарантирует **zero-warning policy** на релизных бранчах.

---

## Связанные

- [[Frontend]] — структура приложения, которое тестируется
- [[Devlog#stage-7]] — историческая запись о v4.0
- [[Replay-System#тесты]] — какие replay-сценарии проверяются
