# Contributing

---

## Быстрый старт

```bash
git clone https://github.com/alshfu/Langton_Ants_PVP
cd Langton_Ants_PVP

# Фронт
cd langton-arena-web && npm install && npm run dev

# Бэкенд
cd langton-arena-backend
docker-compose -f infra/docker/docker-compose.dev.yml up -d
pnpm install && pnpm migrate && pnpm dev
```

---

## Структура веток

```
main          ← стабильная, production-ready
feat/*        ← новые фичи (feat/matchmaking-backfill)
fix/*         ← баги (fix/ws-reconnect-loop)
chore/*       ← инфраструктура, зависимости, документация
```

---

## Соглашения по коду

### TypeScript
- Strict mode включён везде
- Никаких `any` без явного комментария `// eslint-disable-next-line`
- Типы для всех публичных функций

### Форматирование
Настроено через `.editorconfig` в корне:
- 2 пробела для отступов (кроме SQL — 4)
- LF переносы строк
- UTF-8, финальный перенос строки

### Коммиты (Conventional Commits)
```
feat: add backfill logic for disconnected players
fix:  prevent double-tick on reconnect
chore: update pnpm to 9.1.0
docs: add WebSocket protocol page to wiki
test: add SR window unit tests
```

---

## Запуск тестов

```bash
# Все unit-тесты бэкенда
cd langton-arena-backend && pnpm test

# Конкретный файл
pnpm vitest run tests/unit/core/engine.test.ts

# Интеграционные (требуют поднятой инфраструктуры)
pnpm vitest run tests/integration

# Нагрузочные (требуют k6)
k6 run tests/load/k6/basic.js
```

---

## Области для вклада

| Область | Приоритет | Описание |
|---------|----------|----------|
| 🔴 Высокий | Backend wiring | Подключить сервисы друг к другу |
| 🔴 Высокий | WebSocket integration | Соединить фронт с ws-gateway |
| 🟡 Средний | Test coverage | Покрыть integration-тесты |
| 🟡 Средний | i18n | Перевести оставшиеся строки |
| 🟢 Низкий | Новые правила муравьёв | Добавить в `core/src/langton/rules.ts` |
| 🟢 Низкий | Темы | Новые цветовые схемы в `langton-arena-web/src/theme/` |

---

## Вопросы и обсуждения

- **Bug** → открой Issue с тегом `bug`
- **Feature request** → Issue с тегом `enhancement`
- **Вопросы** → Issue с тегом `question`
