# Deployment

---

## 🌐 Frontend — GitHub Pages (действующий деплой)

**URL:** https://alshfu.github.io/Langton_Ants_PVP/  
**Ветка:** `gh-pages`  
**Репозиторий:** https://github.com/alshfu/Langton_Ants_PVP (public)

Фронтенд `langton-arena-web` собран Vite и задеплоен на GitHub Pages.
Бэкенд пока не задеплоен — приложение работает в **Sandbox-режиме** (без сервера).

### Как сделать новый деплой вручную

```bash
cd langton-arena-web

# 1. Сборка с правильным base path
GITHUB_ACTIONS=true npm run build

# 2. Переключиться на gh-pages ветку
git checkout gh-pages

# 3. Скопировать сборку
cp -r dist/. .

# 4. Закоммитить и запушить
git add index.html favicon.svg assets/ presets/ .nojekyll
git commit -m "deploy: <описание>"
git push origin gh-pages

# 5. Вернуться на main
git checkout main
```

Обычно GitHub Pages публикует обновление за **1–2 минуты**.

### GitHub Actions (автоматический деплой)

Workflow `.github/workflows/deploy.yml` настроен, но пока не работает из-за billing-лока аккаунта. Как только лок снят — каждый `push` в `main` будет автоматически:
1. Запускать тесты (46 шт.)
2. Собирать `vite build`
3. Деплоить через `actions/deploy-pages`

### vite.config.ts — base path

```ts
// Base path переключается автоматически:
base: process.env.GITHUB_ACTIONS ? '/Langton_Ants_PVP/' : '/',
```

- Локально (`npm run dev`) → `base: '/'` — всё работает как раньше
- На GitHub Pages → `base: '/Langton_Ants_PVP/'` — ассеты и пресеты грузятся по правильному пути

---

## Локальная разработка (Docker Compose)

```bash
# Поднять инфраструктуру
docker-compose -f langton-arena-backend/infra/docker/docker-compose.dev.yml up -d

# Порты
# PostgreSQL  → 5432
# Redis       → 6379
# ClickHouse  → 8123
# Redpanda    → 9092
# MinIO       → 9000 (UI: 9001)
# Grafana     → 3030

# Установить зависимости и мигрировать
cd langton-arena-backend
pnpm install
pnpm migrate
pnpm seed    # (опционально)

# Запустить все сервисы
pnpm dev
```

---

## Production (Kubernetes)

Манифесты: `langton-arena-backend/infra/k8s/`

```bash
# Деплой всех сервисов
kubectl apply -f infra/k8s/

# Или через скрипт
./scripts/deploy.sh production
```

### Манифесты

| Файл | Описание |
|------|----------|
| `api-gateway.yaml` | Deployment (3 реплики) + Service |
| `ws-gateway.yaml` | Deployment + Service (sticky sessions) |
| `game-worker.yaml` | Deployment (HPA: 2–10 реплик) |
| `matchmaker.yaml` | Deployment (1 реплика/регион) |
| `ingress.yaml` | Nginx Ingress: `/api` → api-gateway, `/ws` → ws-gateway |

### HPA (auto-scaling)

```yaml
# game-worker: масштабируется по CPU
minReplicas: 2
maxReplicas: 10
targetCPUUtilizationPercentage: 70
```

---

## CI/CD (GitHub Actions)

```
push → main
  → lint + typecheck
  → unit tests
  → build Docker images
  → push to registry
  → deploy to staging
  → smoke tests
  → (manual approval)
  → deploy to production
```

---

## Скрипты

```bash
./scripts/dev.sh       # Запустить все сервисы с hot-reload
./scripts/build.sh     # Собрать все Docker-образы
./scripts/deploy.sh    # Деплой в Kubernetes
./scripts/migrate.sh   # Применить SQL-миграции
./scripts/seed.sh      # Загрузить тестовые данные
```

---

## Мониторинг

| Инструмент | URL (dev) | Назначение |
|-----------|-----------|-----------|
| Grafana | http://localhost:3030 | Дашборды метрик |
| Prometheus | http://localhost:9090 | Сбор метрик |
| MinIO UI | http://localhost:9001 | Просмотр реплеев |

### Ключевые метрики (Prometheus)

```
langton_active_matches        # Активных матчей прямо сейчас
langton_matchmaking_queue     # Игроков в очереди
langton_tick_duration_ms      # Время одного тика симуляции
langton_ws_connections        # WebSocket соединений
http_request_duration_seconds # Latency REST API
```

---

## Оценка стоимости

| Аудитория | Стоимость/мес |
|-----------|--------------|
| 100 DAU | ~$200 |
| 1 000 DAU | ~$465 |
| 5 000 DAU | ~$1 200 |
| 50 000 DAU | ~$8 000 |
