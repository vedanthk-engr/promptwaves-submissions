# Signal

## Participant

- **Name:** Koustav Singh
- **GitHub:** @koustavx08
- **Team:** pnpm_build
- **Teammates:** @casualGamer-dev, @ruyamB

## Project

- **Repository:** https://github.com/koustavx08/pnpm-signal
- **Demo / video:** https://youtu.be/eapXcQzd_2E
- **Live demo:** https://signal-bbzp.onrender.com/

### Problem

Retail investors in Indian equities (NSE) struggle to cut through market noise — unverified rumours, hidden prompt injections in financial documents, and conflicting opinions — to make informed decisions. Existing tools either trust everything the model says or provide raw data without AI-assisted synthesis. Signal addresses this by building an AI research desk that cites every claim to a verified source, rejects manipulation attempts, and commits to a probability forecast with uncertainty bounds — all within a paper-trading framework that enforces hard risk limits.

### Approach

Signal uses a **quarantine-first, multi-agent research pipeline** where language models only propose arguments; deterministic code decides what to trust, verifies every citation, and sets every portfolio weight.

**Architecture:**
1. **Inputs** — RSS feeds (Google News, RBI, SEBI, ET, Moneycontrol), manual feed box, Shock Lab fixtures, live prices via yfinance.
2. **Quarantine pipeline** — Every untrusted text passes through: injection scanner (hidden text, bidi overrides, instruction patterns) → Prompt Guard 2 (document + per-sentence scoring) → Evidence ledger (hash chain + Merkle root) → Sandboxed extractor (tool-less LLM: entity, event, quote) → Citation verifier (quote + number match) → Trust filter (source tier + corroboration). Flagged items are logged; unverified claims are held with reasons shown.
3. **Research desk** — Statistical prior (momentum + optional ML model if it beats 50%) → Debate cache (reuse if prior + facts unchanged) → Bull, Bear, Risk agents argue in two rounds (openings, then rebuttals) → Judge re-verifies citations, applies bounded nudge, outputs probability with uncertainty range.
4. **Portfolio (no LLM)** — Hard limits: 10% per stock, 25% per sector, 10% cash, max 12% worst-case stress loss; 5 stress scenarios + Monte Carlo VaR/CVaR.
5. **Always-on price watch** — Volatility-scaled move detector re-runs research on unusual moves; alerts cite verified evidence or state none exists; streams over SSE.
6. **Post-quantum signed bets** — ML-DSA-65 (CRYSTALS-Dilithium, FIPS 204) browser signing with passphrase-encrypted keys; server verifies and returns signed receipts.

**Tech stack:**
- **Backend:** Python 3.11+, FastAPI, Pydantic, SQLite
- **Native core:** Rust (`signal_native`): quote verification, injection scanning, Monte Carlo (8–40× faster than Python fallback); pure-Python fallbacks for all functions
- **LLMs:** NVIDIA NIM — `minimaxai/minimax-m3.1-flash` primary, `nvidia/nemotron-3-ultra-550b-a55b` and `moonshotai/kimi-k3.1-pro` fallbacks; optional injection classifier
- **ML:** scikit-learn regularised logistic regression (enabled only if it beats 50% in walk-forward test)
- **Frontend:** React 18, Vite, TypeScript, plain CSS
- **Market data:** yfinance (delayed, free tier)
- **Deployment:** Single Docker image; Render blueprint (`render.yaml`)

**Key differentiators:**
- Models propose, code decides — no LLM can override risk limits, citation checks, or trust decisions
- Every claim carries `{doc_id, quote}`; verifier checks quote existence and number match; clickable citations highlight source passages
- Three shock scenarios tested end-to-end: real shock (RBI rate hike accepted), fake fraud (held unverified), poisoned document (injection stripped, attack logged)
- Independent Rust verifier (`signal_verify`) audits ledger with no Python trust
- Hindi + plain-language templated explainers with browser TTS

### My contribution

I was responsible for the **deployment infrastructure and live demo setup**, ensuring the project could be judged in a real hosted environment:

1. **Render deployment** — Configured `render.yaml` blueprint for one-click deployment (Docker-based, reads `NVIDIA_API_KEY` and `SIGNAL_SIGNING_KEY` as secrets). Verified the full stack runs on Render's free tier, including the Rust native core compilation in the Docker build.

2. **Cross-repository sync** — Set up and maintained the mirror from the team repo (`ruyamB/pnpm-signal`) to my fork (`koustavx08/pnpm-signal`) so the submission link points to a repo under my GitHub account. Automated the sync to keep commits, branches, and tags in parity.

3. **Live demo URL** — Added the production Render URL (`https://signal-bbzp.onrender.com/`) to the README's Demo section so judges can interact with the dashboard immediately without local setup.

4. **Documentation polish** — Updated the README with the live link, verified all screenshots and the YouTube walkthrough link render correctly on GitHub, and ensured the deployment section has accurate Render-specific instructions.

My work ensured the project was **instantly evaluable** by judges — no environment setup, no local build, just open the link and test the research desk, shock scenarios, portfolio, and ledger in the browser.

### What I learned

- **Deployment is a feature** — A project that judges can't run in 30 seconds won't be evaluated fairly. Investing in a one-click deploy (Render blueprint + Docker) paid off immediately.
- **Mirroring repos cleanly** — Force-pushing to keep a fork in sync with an upstream team repo requires care (fetch → reset → force-push) to avoid divergent histories.
- **Docker + Rust in CI/CD** — Compiling the `signal_native` Rust crate inside the Docker build on Render's free tier works but needs the right base image and build order; the Python fallbacks are a safety net if the native build ever fails.
- **Live URLs in READMEs** — A single "Live demo" link at the top of the Demo section dramatically reduces friction for reviewers.
- **Team coordination** — Even when my contribution was infra-focused, staying in sync with the core team (ruyamB, casualGamer-dev) on what endpoints exist, what env vars are needed, and what the Dockerfile expects was essential to avoid deployment surprises.