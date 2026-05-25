# 🐜 Langton Arena — Wiki

> Многопользовательская PvP-игра на основе клеточного автомата Лэнгтона.  
> 2–10 игроков захватывают территорию на общей сетке в реальном времени.

---

## 📚 Содержание

| Страница | Описание |
|----------|----------|
| [[Getting Started]] | Установка, запуск, быстрый старт |
| [[Architecture]] | Обзор архитектуры системы |
| [[Backend Services]] | 5 микросервисов подробно |
| [[Frontend]] | React-клиент, экраны, стейт |
| [[Game Engine]] | Симуляция муравья, детерминизм, PRNG |
| [[WebSocket Protocol]] | Сообщения, MessagePack, схема |
| [[Database Schema]] | PostgreSQL, Redis, ClickHouse |
| [[Matchmaking]] | ELO/SR алгоритм, expanding window |
| [[Replay System]] | Формат реплеев, воспроизведение |
| [[Deployment]] | Docker Compose, Kubernetes |
| [[Contributing]] | Как участвовать в разработке |

---

## 🗂 Структура репозитория

```
Langton_Ants_PVP/
├── ux-prototype/          ← Vanilla JSX прототип v1 (референс)
├── langton-arena-web/     ← React клиент v2 (Vite + TypeScript) — актуальный фронт
└── langton-arena-backend/ ← Бэкенд monorepo (5 микросервисов)
```

## ⚡ Быстрый старт

```bash
# Фронт
cd langton-arena-web && npm install && npm run dev
# → http://localhost:5173

# Бэкенд
cd langton-arena-backend
docker-compose -f infra/docker/docker-compose.dev.yml up -d
pnpm install && pnpm migrate && pnpm dev
```

## 🛠 Стек

**Фронт:** React 18 · Vite · TypeScript · Canvas API · WebSocket  
**Бэкенд:** Node.js · TypeScript 5 · Fastify · pnpm workspaces  
**БД:** PostgreSQL 16 · Redis 7 · ClickHouse  
**Инфра:** Docker · Kubernetes · Prometheus · Grafana
