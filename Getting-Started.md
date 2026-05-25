# Getting Started

## Требования

| Инструмент | Версия | Назначение |
|-----------|--------|-----------|
| Node.js | ≥ 20 | Фронт + бэкенд |
| pnpm | ≥ 9 | Пакетный менеджер бэкенда |
| npm | ≥ 10 | Пакетный менеджер фронта |
| Docker + Compose | ≥ 24 | Инфраструктура (БД, кэш) |

---

## 🖥 Запуск фронтенда

```bash
cd langton-arena-web
npm install
npm run dev
```

Открой **http://localhost:5173**

### Доступные команды

```bash
npm run dev        # Дев-сервер с hot reload
npm run build      # Production сборка
npm run typecheck  # Проверка типов без сборки
npm run lint       # ESLint
npm run test       # Vitest unit-тесты
```

---

## ⚙️ Запуск бэкенда

### 1. Инфраструктура (Docker)

```bash
cd langton-arena-backend
docker-compose -f infra/docker/docker-compose.dev.yml up -d
```

Поднимает 9 контейнеров:

| Контейнер | Порт | Описание |
|-----------|------|----------|
| PostgreSQL | 5432 | Основная БД |
| Redis | 6379 | Кэш, сессии, очереди |
| ClickHouse | 8123 | Аналитика |
| Redpanda | 9092 | Event streaming |
| MinIO | 9000 | Хранилище реплеев |
| Grafana | 3030 | Мониторинг |

### 2. Зависимости и миграции

```bash
pnpm install       # Установить все workspace-зависимости
pnpm migrate       # Применить SQL-миграции PostgreSQL
pnpm seed          # (опционально) Тестовые данные
```

### 3. Запуск сервисов

```bash
pnpm dev           # Все 5 сервисов с hot-reload
```

| Сервис | Порт |
|--------|------|
| api-gateway (REST) | 3000 |
| ws-gateway (WebSocket) | 3001 |

---

## 🔑 Переменные окружения

Скопируй и заполни:

```bash
cp langton-arena-backend/.env.example langton-arena-backend/.env
```

Обязательные переменные:

```env
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/langton
REDIS_URL=redis://localhost:6379
JWT_SECRET=your-secret-here
```

---

## ✅ Проверка что всё работает

```bash
# Фронт отвечает
curl http://localhost:5173

# REST API
curl http://localhost:3000/health

# WebSocket (нужен wscat)
wscat -c ws://localhost:3001
```
