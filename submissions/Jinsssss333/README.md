# Signal Ledger

## Participant

- **Name:** Jins Jose
- **GitHub:** @Jinsssss333
- **Team:** Solo
- **Teammates:** None

## Project

- **Repository:** https://github.com/Jinsssss333/signal-ledger
- **Demo / video:** Not available (hosted frontend at https://signal-ledger-umber.vercel.app/ returned an API 404 on December 11; full workflow runs locally)

### Problem

Retail investors in India often face stock tips, repeated headlines, and opaque AI summaries that mix market prices with unverified claims. Built for the PromptWaves "Signal in the noise" challenge, Signal Ledger is an educational, paper-only research desk that links every conclusion to dated market data and primary disclosures. Reviewers can inspect forecast uncertainty and test how new feed items change—or fail to change—a thesis.

### Approach

A Next.js desk connects to a Python/FastAPI backend where deterministic Python owns all probabilities and portfolio math, while analysts can only cite supported claims and bounded interpretations. The default workflow needs no API keys, paid models, or brokerage accounts, and restricts production runs to four real NSE stocks (`RELIANCE`, `TCS`, `INFY`, `HDFCBANK`) with `NIFTY 50` comparison when at least 181 common completed sessions align.

- **Market data & evidence:** Adjusted history comes from Yahoo Finance (`yfinance`) and delayed quotes/unadjusted closes from NSE MCP (`nsepython`), with timestamps, disk caching, price-basis notes, and partial sessions excluded from forecasts. Research passages come from curated Q2 FY27 company filings and an RBI policy release in `backend/desk/market_sources.json`, filtered by completed-close cutoffs; live NSE announcements (`nse`) and RBI RSS feeds (`feedparser`) remain in Audit for discovery only.
- **Forecasting & analysts:** The engine estimates 20-session `NIFTY 50` outperformance (or absolute gain without alignment) from smoothed historical frequencies, alongside momentum and past-window challengers, walk-forward Brier scores, and reliability bins—without claiming proven accuracy or profitability. Fundamentals, quantitative, and news-skeptic roles run rule-based cross-examination and judge synthesis by default; an optional loopback Chat Completions mode (`DESK_AGENT_MODE=local`) supports a seven-call debate, though its runtime execution has not been verified.
- **Shock test, portfolio & audit:** Reviewers can replay the dated RBI release, submit an unsupported rumour, or inject instruction-like text. Only exact headline-and-body matches against eligible primary records update the thesis in a linked child run using frozen parent prices; duplicates share one source, rumours stay unverified, detected instructions are quarantined, and news applies no fitted numerical adjustment to price forecasts. Paper portfolios enforce position caps, an 80% initial equity budget with residual cash, next-close fills, 10 bps per-side costs, 5% drawdown halving, and hypothetical stress tests (including a rate-hike preset). SQLite preserves immutable runs, parent lineage, and forecast commitments with JSON export.

**Current limitation:** On December 11, the hosted Vercel frontend opened but its research API returned 404 ("Research unavailable"), and a local saved-demo fallback remained uncommitted during auditing; the complete workflow currently runs locally.

### Tech stack

Python 3.11+, FastAPI, Uvicorn, Pydantic, SQLite, Next.js, React, TypeScript, Node.js 20.9+, `yfinance`, NSE MCP (`nsepython`), `nse`, `feedparser`

## My contribution

I entered solo and own the project scope, repository, Devfolio submission, and documented limitations for Signal Ledger. I treated Gemini's planning material as unverified reference input and directed OpenAI Codex (including parallel coding and review agents) for implementation and code review. I guided the workflow around auditable sources, deterministic calculations, and free local execution, audited the live deployment and shock-verification behavior against the challenge criteria, and verified all claims against the repository.

## What I learned

Enforcing restricted data flow, typed schemas, and deterministic math mattered far more than keyword checks for keeping hostile or unverified text out of forecasts. Pre-submission auditing also showed that a working local stack still falls short for judges if the hosted frontend hits a 404 API route. Next, I would deploy the FastAPI backend with caching and rate limits, commit the local saved-demo fallback cleanly, and verify the local-model debate path at runtime.
