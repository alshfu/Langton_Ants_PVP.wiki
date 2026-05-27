# Architecture

## 📐 System diagrams

### 1. Big picture — deployed vs designed

Сейчас в проде только frontend SPA на GitHub Pages. Бэкенд спроектирован, но запуск отложен до multiplayer-релиза.

```mermaid
flowchart TB
    User([👤 User Browser])

    subgraph deployed ["🟢 Deployed (production)"]
        direction LR
        SPA["React SPA<br/>(Vite build)<br/>GitHub Pages"]
        Presets[("public/presets/<br/>27 JSONs")]
        Replays[("public/replays/<br/>3 demo files")]
        LS[("localStorage<br/>user presets<br/>+ saved replays")]

        SPA -.fetch on load.-> Presets
        SPA -.fetch lazy.-> Replays
        SPA <-.read/write.-> LS
    end

    subgraph designed ["🚧 Designed (backend, not deployed)"]
        direction TB
        API["api-gateway<br/>Fastify REST :3000"]
        WS["ws-gateway<br/>WebSocket :3001"]
        MM["matchmaker"]
        GW["game-worker<br/>(N матчей/инстанс)"]
        AC["analytics-consumer"]

        PG[("PostgreSQL 16")]
        RD[("Redis 7")]
        CH[("ClickHouse")]
        RP[("Redpanda<br/>Kafka API")]
        S3[("MinIO / R2")]

        API <--> PG
        API <--> RD
        WS <--> RD
        MM <--> RD
        GW <--> RD
        GW --> RP
        GW --> S3
        AC --> RP
        AC --> CH
    end

    User <==WS / HTTP==> SPA
    SPA -."future"..-> API
    SPA -."future WS"..-> WS

    classDef live fill:#1d3320,stroke:#39d98a,color:#fff
    classDef designed fill:#2a2a3a,stroke:#666,color:#aaa,stroke-dasharray:5 5
    class SPA,Presets,Replays,LS live
    class API,WS,MM,GW,AC,PG,RD,CH,RP,S3 designed
```

---

### 2. Frontend — providers, screens, engine

```mermaid
flowchart TB
    main["main.tsx → render"] --> App["&lt;App /&gt;"]

    App --> TP["ThemeProvider<br/>(дизайн-токены)"]
    TP --> IP["I18nProvider<br/>(10 локалей)"]
    IP --> AP["AppStateProvider<br/>+ sandbox actions"]
    AP --> R["&lt;Router /&gt;"]

    R --> Menu["MenuScreen"]
    R --> Sandbox["SandboxScreen ⭐"]
    R --> Settings["SettingsScreen"]
    R --> Match["MatchScreen<br/>(placeholder)"]

    subgraph sand ["SandboxScreen orchestrator"]
        direction TB
        TopBar["Top-bar:<br/>Edit/Run toggle, REC chip,<br/>status chips, media controls"]
        Canvas["&lt;LangtonField /&gt;<br/>(forwardRef + rAF loop)"]
        TabStrip["&lt;TabStrip /&gt;<br/>11 sandbox tabs"]
        TabContent["Tab content area<br/>(Players/Ants/Stats/...)"]
        Transport["&lt;TransportBar /&gt;"]
        LSP["LiveStatsProvider<br/>(separate context)"]
    end

    Sandbox --> sand
    LSP -.live data.-> TabContent
    Canvas -.tick events.-> LSP
    Canvas <==imperative API==> Sandbox
```

---

### 3. Tick flow — что происходит за один кадр

```mermaid
sequenceDiagram
    participant rAF as requestAnimationFrame
    participant LF as LangtonField
    participant E as engine.stepLangton
    participant SS as SandboxScreen
    participant Heat as heatmapRef
    participant LSP as LiveStatsProvider

    rAF->>LF: tick(t)
    Note over LF: acc += dt;<br/>period = 1000/TPS

    loop пока acc ≥ period
        LF->>E: stepLangton(sim)
        Note over E: 1. Move (applyMove + topology)<br/>2. Resolve collisions (HP/damage)<br/>3. Births (deterministic scan)<br/>4. GC every 200 ticks
        E-->>LF: StepEvents<br/>{captures, deaths, births, ...}
        LF->>SS: onEvents(ev, tick)
        SS->>Heat: increment cell counters
        SS->>SS: counters.perPlayer++ (births, deaths, ...)
        LF->>SS: onTick(sim)
        opt every 5 ticks
            SS->>LSP: setLiveStats({tick, perPlayer, history, highlights, match})
        end
        opt every 50 ticks
            SS->>SS: SnapshotHistory.maybeCapture(sim)
        end
        Note over LF: acc -= period
    end

    LF->>LF: draw(canvas, sim, trail, palette, ...)
```

---

### 4. Replay record & playback lifecycle

```mermaid
flowchart LR
    subgraph rec ["🔴 Recording (run mode)"]
        Run[User clicks ▶ Run] --> Snap[snapshot startConfig]
        Snap --> RecOn{recording<br/>enabled?}

        Deploy[User clicks Deploy<br/>on canvas] --> Validate[canDeploy?]
        Validate -- ok --> Place[place ant on field]
        Place --> RecOn
        RecOn -- yes --> Push[replayDeploysRef.push]
        Push --> Count[setRecordedCount]
        Count --> Chip["🔴 REC · N chip"]
        RecOn -- no --> Skip[no timeline write]
    end

    Save["💾 Save click"] --> Build["build Replay:<br/>version, metadata,<br/>config, deployTimeline"]
    Build --> Store[("localStorage<br/>FIFO eviction<br/>at 30 entries")]

    Store --> Play["▶ Play in ReplaysTab"]
    Play --> Load[loadReplay by id]
    Load --> Reset[loadPreset config + reset sim]
    Reset --> PlayMode[startPlayback mode]

    subgraph pb ["🎬 Playback mode"]
        PlayMode --> TickPB[engine tick]
        TickPB --> Lookup{tick ∈<br/>byTick map?}
        Lookup -- yes --> Apply[apply DeployAction:<br/>ant from bag → field]
        Lookup -- no --> NoOp[continue]
        Apply --> LoopCheck
        NoOp --> LoopCheck
        LoopCheck{loop && tick<br/>≥ duration+30?}
        LoopCheck -- yes --> Reset
        LoopCheck -- no --> TickPB
    end

    Store -.encode lz-string.-> URL[("?r=encoded URL<br/>share link")]
    URL -.decode on app load.-> Store
```

---

### 5. Symmetric playback determinism guarantee

```mermaid
flowchart LR
    A["seed + SandboxConfig"] --> M[makeLangtonState]
    M --> S0[SimState t=0]

    S0 --> Tick[stepLangton]
    Tick --> S1[SimState t=1]
    S1 --> Tick
    Tick --> Sn[SimState t=n]

    A2["same seed + same config<br/>+ same deploy timeline"] --> M2[makeLangtonState]
    M2 --> R0[SimState t=0]
    R0 --> Tick2[stepLangton]
    Tick2 --> R1[SimState t=1]
    R1 --> Tick2
    Tick2 --> Rn[SimState t=n]

    Sn -.bit-identical.-> Rn

    Note["Гарантии:<br/>· mulberry32 только при init<br/>· no Math.random в tick loop<br/>· integer math only<br/>· stable owner sort by id<br/>· deterministic neighbor scan (CW from N)"]
```

---

## Ключевые принципы

### 1. Server-Authoritative (для будущего multiplayer)
Сервер — единственный источник истины. Клиент только рендерит. Читинг исключён на уровне архитектуры.

### 2. Детерминированная симуляция
```
seed + inputs → всегда одинаковый результат
```
- Используется seeded PRNG (mulberry32), никогда `Math.random()` в tick-цикле
- Нет операций с плавающей точкой в игровой логике
- Реплеи хранятся как лог входов (~2–8 КБ), не как снапшоты состояния (МБ)
- Покрыто 138 тестами, в том числе **bit-identical playback** через 1000 тиков

### 3. Shared Game Engine (запланировано)
Один и тот же TypeScript-код должен работать и на бэкенде (авторитет), и на фронтенде (предсказание клиента):

```
langton-arena-backend/core/   ← canonical source (TODO)
langton-arena-web/src/core/   ← frontend copy (sync manually until workspace setup)
```

Сейчас фронт — единственная актуальная реализация. Backend `core/` — design-only.

### 4. Client-Side Prediction (для будущего multiplayer)
Клиент предсказывает результат хода не дожидаясь сервера (скрывает 100 мс задержки). При расхождении — плавная интерполяция.

### 5. Event Sourcing
Каждое действие → событие в логе. Текущее состояние = свёртка всех событий. Полный аудит и возможность реплея.

Frontend сейчас уже это использует: ring buffer 500 событий в `eventsRef.current`, `Replay.deployTimeline` — append-only лог инпутов.

---

## Технологический стек

### Frontend (deployed)
| Слой | Технология | Причина |
|------|-----------|---------|
| Framework | React 18 + Vite + TypeScript strict | Быстрая HMR, type safety |
| Renderer | Canvas 2D + requestAnimationFrame | < 5MB GPU, нет GLSL boilerplate |
| State | React Context (split: AppState + LiveStats) | Без Redux — single project, no DI overhead |
| Tests | vitest (138/138) | Быстрее Jest, native TS |
| E2E | Playwright (175/0/0) | Multi-browser, video record support |
| Compression | lz-string | URL share = ~2–8 KB payload |
| Deploy | GitHub Pages | Бесплатно, CDN, instant rollback |

### Backend (designed)
| Слой | Технология | Причина выбора |
|------|-----------|----------------|
| REST API | Fastify | 2–3× быстрее Express |
| WebSocket | `ws` library | Нативный, без overhead Socket.io |
| Сериализация | MessagePack | −40% трафика vs JSON |
| Auth | JWT RS256 | Без секрета на клиенте |
| Пароли | Argon2id | Лучший современный KDF |
| БД | PostgreSQL 16 | ACID, JSON, logical replication |
| Кэш/очереди | Redis 7 | SORTED SET для SR-очереди |
| Аналитика | ClickHouse | Миллисекунды на 1M+ событий |
| Стриминг | Redpanda | Kafka API без JVM |
| Хранилище | MinIO/R2 | S3-совместимый |
| Мониторинг | Prometheus + Grafana | Стандарт индустрии |

---

## Масштабирование (план для бэкенда)

| Сервис | Стратегия |
|--------|-----------|
| api-gateway | Stateless → горизонтальное масштабирование |
| ws-gateway | Sticky sessions (consistent hashing по user_id) |
| game-worker | ~50 матчей/процесс, горизонтальное масштабирование |
| matchmaker | 1 инстанс/регион (v1), multi-region в v1.5 |
| analytics | Kafka consumer group |

---

## Связанные

- [[Frontend]] — детали клиента
- [[Game-Engine]] — детерминированный движок
- [[Replay-System]] — формат, playback, share
- [[Backend-Services]] — описание 5 микросервисов
- [[E2E-Audit]] — quality gate (Playwright)
