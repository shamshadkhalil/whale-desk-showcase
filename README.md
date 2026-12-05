# Whale Desk

**A real-time market research desk that turns scattered crypto, commodity and stock market data into one clear dashboard, with alerts and plain-language analysis.**

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-WAL-003B57?logo=sqlite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-SPA-F7DF1E?logo=javascript&logoColor=black)
![WebSockets](https://img.shields.io/badge/WebSockets-live%20data-010101)
![Discord](https://img.shields.io/badge/Discord-alerts-5865F2?logo=discord&logoColor=white)
![pytest](https://img.shields.io/badge/tests-1300%2B%20passing-0A9EDC?logo=pytest&logoColor=white)
![Status](https://img.shields.io/badge/version-1.0.0-informational)

> **Showcase repository.** This repo is documentation only. The Whale Desk source code is private and proprietary. A live walkthrough or demo is available on request (see [Contact](#contact)).

---

## What problem does it solve?

Serious market watchers juggle a dozen tabs: exchange charts, wallet trackers, news sites, economic calendars, social feeds. Important moves are easy to miss, and raw numbers rarely explain *why* something matters.

Whale Desk pulls these sources into **one self-hosted dashboard**. It watches the market around the clock, keeps a history, raises alerts when something notable happens and explains it in plain language.

**It is a research tool only.** It never places a real order. The only trading it does is on simulated "paper" books used to test ideas.

## Key features

**Market and wallet tracking**
- Live positions, orders and activity for large on-chain wallets ("whales"), with the risk levels shown next to each position.
- Automatic discovery of new wallets worth following, and automatic removal of ones that stop being relevant.
- Comparison of what big wallets do versus what the retail crowd does, shown as heatmaps and level boards.

**Research desk**
- Live feeds for liquidations, funding, open interest, order-book depth and exchange premiums.
- Fear and Greed gauges, ETF and institutional flow data, on-chain flows and a cross-market overview.
- Coin research reports and a scanner for new and trending tokens.

**News desk**
- Headlines from RSS and official sources, filed per market (Crypto, Commodities, Stocks).
- Economic calendar with context for each event, plus prediction-market odds.

**AI analyst layer**
- Two AI analyst personas answer questions from the app's own live data.
- Daily summaries, idea generation and review of past calls so the desk can see what held up.
- Multiple AI providers with daily spending caps. With no key configured, the AI simply stays off.

**Platform**
- Three markets kept strictly separate: Crypto, Commodities and Stocks.
- Owner and guest accounts with secure login and optional password-reset email.
- Alerts to Discord and an in-app bell, with quiet hours and daily limits.
- Every background job can be paused or resumed live, without restarting.
- Mobile-friendly single-page app that keeps working through brief connection drops.
- Exchange API keys are stored encrypted and used read-only.

## Who is it for?

- Independent traders and analysts who want one place to research instead of many.
- Small teams or communities that want a shared, private market dashboard with guest access.
- Businesses that need a custom real-time data dashboard, a similar product built around their own data sources.

## Tech stack

| Layer | Technology |
| --- | --- |
| Backend | Python, FastAPI, asyncio workers, httpx, WebSockets |
| Storage | SQLite (WAL mode), scheduled backup and restore |
| Frontend | Vanilla JavaScript single-page app, Lightweight Charts |
| Security | bcrypt password hashing, Fernet-encrypted key storage, signed requests |
| Integrations | Public exchange and data APIs, Discord, SMTP mail, multiple AI providers |
| Quality | pytest suite of 1,300+ tests |

## Architecture at a glance

```mermaid
flowchart LR
    A[Public market, news<br/>and macro data sources] --> B[Async background workers]
    B --> C[(SQLite database)]
    C --> D[FastAPI backend]
    D --> E[Web dashboard<br/>desktop and mobile]
    D --> F[Alerts<br/>Discord and in-app]
    G[AI router<br/>multiple providers] <--> D
    G --> H[AI analyst summaries<br/>and research]
```

A longer overview is in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Screenshots

Screenshots live in the [`/screenshots`](screenshots) folder and will appear here.

| Page | Preview |
| --- | --- |
| Whales dashboard | _coming soon_ |
| Research desk | _coming soon_ |
| News desk | _coming soon_ |
| AI chat | _coming soon_ |
| Mobile view | _coming soon_ |

## Live demo

**Live demo: coming soon.**

## Important notes

- Whale Desk is for research and education. **It is not financial advice.**
- It is read-only: no real orders are ever sent.
- Source code is private. Walkthroughs and demos are available on request.

## Contact

Built by **Shamshad Khalil**.

- Email: [hello@shamshadkhalil.dev](mailto:hello@shamshadkhalil.dev)
- Website: [shamshadkhalil.dev](https://shamshadkhalil.dev)
- LinkedIn: [linkedin.com/in/shamshad-khalil-7446b1142](https://www.linkedin.com/in/shamshad-khalil-7446b1142/)
- GitHub: [@shamshadkhalil](https://github.com/shamshadkhalil)

## License

Copyright (c) 2026 Shamshad Khalil. All rights reserved. See [LICENSE](LICENSE).
