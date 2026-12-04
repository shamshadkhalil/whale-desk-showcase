# Whale Desk: architecture overview

A high-level description of how Whale Desk is put together. It is intentionally brief: it explains the design, not the internals.

## 1. Design goals

- **One dashboard, many sources.** Bring market, wallet, news and macro data together in one place.
- **Read-only by design.** The system never sends a real order. Trading ideas are tested only on simulated paper books.
- **Self-hosted and private.** Runs on the owner's own machine or server, with user accounts and encrypted key storage.
- **Resilient.** Every data feed has a freshness check, and a feed that goes stale is restarted automatically.
- **Clean separation of markets.** Crypto, Commodities and Stocks never share a page or a query.

## 2. System overview

```mermaid
flowchart TB
    subgraph Sources
        S1[Exchange and wallet data]
        S2[News and official feeds]
        S3[Economic calendar and macro data]
    end
    subgraph Backend
        W[Async workers<br/>poll, stream, score]
        DB[(SQLite, WAL mode)]
        API[FastAPI service<br/>REST and live stream]
        AI[AI router<br/>provider failover and daily caps]
        AL[Alert engine<br/>quiet hours and limits]
    end
    subgraph Clients
        UI[Single-page web app<br/>desktop and mobile]
        DC[Discord]
    end
    S1 --> W
    S2 --> W
    S3 --> W
    W --> DB
    DB --> API
    API --> UI
    API <--> AI
    API --> AL
    AL --> DC
    AL --> UI
```

## 3. Main layers

| Layer | Responsibility |
| --- | --- |
| **Ingest** | Collects data from public exchange, wallet, news and macro APIs, using polling and live streams. |
| **Workers** | Background jobs that process, score and store data. They report health heartbeats and can be paused or resumed at runtime. |
| **Storage** | A single SQLite database in WAL mode, with nightly cleanup, retention rules, and scheduled backup and restore tooling. |
| **API** | A FastAPI service that serves data to the web app and pushes live updates over a WebSocket. |
| **AI layer** | Routes each task to one of several AI providers, with failover and daily caps. Answers are built from the app's own stored data. |
| **Alerts** | Decides what is worth notifying, applies quiet hours and daily limits, and delivers to Discord and the in-app bell. |
| **Frontend** | A vanilla JavaScript single-page app with self-hosted charts and an offline-safe service worker. |
| **Operations** | Health reporting, a watchdog, backups, and an example reverse-proxy setup for secure remote access. |

## 4. Modules at a glance

| Area | What it covers |
| --- | --- |
| Data clients | Exchange, wallet, on-chain, ETF and institutional data sources |
| Whale tracking | Wallet discovery, vetting and monitoring |
| Retail crowd | Sampling of the wider retail trader population for comparison |
| Research | Charts, market feeds, heatmaps, coin research and scanners |
| News and macro | Headline collection, event calendar, prediction-market odds |
| AI | Provider routing, analyst personas, summaries and review loops |
| Accounts | Owner and guest roles, login, password reset |
| Alerts | Rules, quiet hours, caps, Discord and in-app delivery |
| Operations | Health checks, backups, retention, scheduled jobs |

## 5. Security and privacy approach

- Passwords are hashed with bcrypt.
- Per-user exchange API keys are encrypted at rest and only ever used for read-only access.
- Secrets live in environment configuration, never in the code.
- Owner and guest roles are enforced on the server. Guests cannot reach owner-only features.
- Remote access is intended to sit behind a reverse proxy with the application login on top.

## 6. Quality

- A pytest suite of more than 1,300 tests covers the backend modules, API behaviour and background jobs.
- Each feature that depends on an external source degrades gracefully: if a source is unavailable, the app says so instead of inventing data.

## 7. Source code

The source code is private and proprietary. A walkthrough or live demo is available on request.
