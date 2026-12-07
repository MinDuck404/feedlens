<div align="center">

**English** · [Tiếng Việt](README.vi.md) · [简体中文](README.zh-CN.md)

# FeedLens

**Read less, know more.**

FeedLens browses your social feeds, groups, and search results with your own logged-in session.
Then AI sorts the posts, summarizes each topic, and picks out the jobs that fit your CV, laid out like a newspaper you can actually read.

[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/downloads/)
[![React + Vite](https://img.shields.io/badge/react-vite-61DAFB?logo=react&logoColor=black)](frontend/)
[![AI: Claude · ChatGPT · Gemini](https://img.shields.io/badge/AI-Claude%20·%20ChatGPT%20·%20Gemini-AE3824)](#choosing-an-ai)
[![License: MIT](https://img.shields.io/badge/license-MIT-16120E)](LICENSE)

[Quick start](#quick-start) · [Features](#features) · [How it works](#how-it-works) · [Choosing an AI](#choosing-an-ai) · [Self-hosting](#self-hosting-in-the-cloud) · [Caveats](#caveats)

<img src="docs/screenshots/en/hero-digest-light.png" alt="The digest page of a run, laid out like a printed newspaper" width="900">

</div>

## Why FeedLens

[Roadmap](ROADMAP.md) · [Contributing](CONTRIBUTING.md) · [Testing guide](docs/TESTING.md)

Job groups, community groups, and news feeds post hundreds of items a day, and most of them are ads, memes, and reposts. FeedLens reads them for you and hands back a short digest: what is worth reading, which jobs match you, and a link to the original when you need it. It runs on your machine, in your browser, with your account.

## Features

| | |
|---|---|
| **4 platforms** | Facebook, LinkedIn, X (Twitter), Reddit: feeds, groups, or search results |
| **Newspaper-style digest** | Posts are grouped by type (jobs, tech, news, marketplace…), each with its own summary, plus an overall front page |
| **Your topics** | Define up to 12 custom topics; AI assigns a topic only when the post is genuinely relevant; a dedicated "Your topics" section sits atop the digest (even for topics with 0 posts); re-apply topics to past runs at any time |
| **Ask & search** | Full-text search across saved posts with structured filters (category, topic, date, jobs: remote/salary/location/score, GitHub links); Ask AI answers with verified citations [#id] pointing to real posts, or states when no matches are found |
| **Trends** | Post volume by category or topic over 7/30/90 days, viewed daily or weekly, compared to the prior period; click any point to open Ask & search for those posts |
| **Job matching from your CV** | Upload a PDF once; AI scores every job 0–100 on role, level, work mode (remote/hybrid/onsite), location, and salary. It also surfaces related roles (e.g. junior dev → IT helpdesk) and lists the skills you are missing |
| **Nothing lost when AI fails** | Scraped posts are saved before analysis; fix your key and press "Re-analyze" without scraping again |
| **Duplicate grouping** | Similar posts shared across groups in one run appear as one "Posted in N groups" card with links to the originals; grouping happens before AI analysis, so extra copies do not use classification quota |
| **Bring your own AI** | Claude, ChatGPT, Gemini, or an offline keyword classifier when you have no key |
| **Runs locally** | Sessions live in a dedicated browser profile and data in SQLite; AI requests go to the provider you choose |
| **3 languages** | UI and summaries in English, Tiếng Việt, or 中文 (follows your browser by default) |
| **Light / dark** | Cream paper by day, dark wood by night; follows your OS or toggle it in the sidebar |

<table>
  <tr>
    <td width="62%"><img src="docs/screenshots/en/posts-dark.png" alt="Post list in dark mode"></td>
    <td width="38%"><img src="docs/screenshots/en/mobile-dark.png" alt="Mobile layout"></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/en/jobs-light.png" alt="Jobs tab with match scores"></td>
    <td><img src="docs/screenshots/en/composer-light.png" alt="New run drawer"></td>
  </tr>
</table>

## Quick start

For new sessions, the default order is **Google Chrome → Microsoft Edge → Playwright Chromium** (if the full browser is installed). Google/Apple sign-in may be blocked in Playwright Chromium. If Python is missing, the start script installs [uv](https://docs.astral.sh/uv/), which brings its own Python.

1. Download `FeedLens-<version>.zip` from [Releases](https://github.com/MinDuck404/feedlens/releases/latest) and unzip it. It already contains the built UI, so Node.js is not needed.
   (Using `git clone` or **Code → Download ZIP** instead? Then you also need [Node.js LTS](https://nodejs.org) to build the UI on first run.)
2. **Windows:** double-click `start.bat`. **macOS/Linux:** run `./start.sh`.
   The first run takes a few minutes to set up Python and the dependencies. Your browser opens http://127.0.0.1:8765.
3. Click **Sign in** next to Facebook (on mobile, open the ☰ menu). A browser window opens; sign in as usual, including two-step verification. It closes automatically when a new session is detected. If it stays open, finish verification and click **Done, signed in** beside the account in the sidebar.
4. **Settings** (gear) → **API keys**: add a Gemini, ChatGPT, or Claude key. Without a key the app falls back to keyword matching.
5. Looking for work? **Job profile** tab: upload your CV, review the summary, pick your criteria and the roles you are open to.
6. (Optional) **Topics** tab: create up to 12 personal tracking topics with custom keywords and colors.
7. Click **New run**, choose your feed or groups, then **Start**.

Close the terminal window (or press Ctrl+C) to stop the app.

> Want to see the UI with sample data before signing in anywhere? `cd backend && .venv\Scripts\feedlens demo`.

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/diagrams/how-it-works-dark.svg">
  <img src="docs/diagrams/how-it-works.svg" alt="Your browser scrapes posts, raw posts are saved to SQLite, AI classifies and summarizes them, and the result becomes a digest">
</picture>

- **Scraping:** a browser window with FeedLens's own profile scrolls like a reader. *Fast* mode pauses about 1 second; *Careful* scrolls slower.
- **Many groups:** save a list of groups and tick the ones to scan. "Posts" is **per group**; a run caps at `FEEDLENS_MAX_POSTS` (default 500). Broken groups are skipped.
- **Verification / checkpoints:** if a platform asks you to sign in again, the bot pauses and waits up to 10 minutes for you to finish in the browser window.
- **AI:** batch size and parallelism adapt to the analysis and model/key limits. Every provider uses the same JSON schema, so results look the same.
- **When AI fails mid-run:** raw posts are already in the database. The run shows the reason, lets you read and download the raw posts (.json/.md), and offers **Re-analyze** with another key or model.

### Job matching from your CV

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/diagrams/cv-matching-dark.svg">
  <img src="docs/diagrams/cv-matching.svg" alt="The CV PDF is parsed locally, AI builds a Markdown profile, and the profile is used to score each job post">
</picture>

- PDF text is extracted on your machine (`pypdf`). AI turns it into a Markdown profile and strips phone numbers, emails, and home addresses. **The PDF itself is never stored.**
- You set the criteria (remote/hybrid/onsite, locations, minimum salary, level) and switch on each related role you want to try.
- Every job gets a **Primary role / Related role / Stretch role** label, a reason, missing skills, and a warning when it breaks your criteria. The server caps scores: one broken criterion caps at 65, two at 30; related roles cap at 80, or 40 if you have not opted in.
- The profile is sent once per batch, not once per post.

### Asking AI about your archive

- **Understands the question as a filter:** AI translates your natural language question into structured filters (date range, platform, category, topics, job constraints).
- **Searches locally first:** The backend queries your local database (using SQLite full-text search FTS5) to find at most 40 candidate posts.
- **Grounded synthesis with citations:** If matching posts exist, AI writes a concise answer citing sources with `[#id]` pointing only to verified post IDs. Any fabricated IDs are automatically stripped.
- **Zero matches early exit:** When no posts match the query, the system immediately returns a "no posts found" message without making an unnecessary second AI call.
- **Lean payload:** Only the question and truncated excerpts of matching posts are sent to the AI; your whole database is never transferred.

## Choosing an AI

| Provider | Get a key at | Force a model (local) |
|---|---|---|
| Claude | console.anthropic.com | `ANTHROPIC_MODEL` |
| ChatGPT | platform.openai.com | `OPENAI_MODEL` |
| Gemini | aistudio.google.com | `GEMINI_MODEL` |

- The model list in "New run" comes straight from the provider's API with your key (cached 10 minutes, with a refresh button).
- "Default" picks `gemini-3.5-flash-lite` / `gpt-5-mini` / `claude-opus-5-5` when your key has it, otherwise the newest fast model. On 429/5xx the app retries 3 times (3s, 6s, 12s), then moves to the next model.
- OpenAI-compatible servers (OpenRouter, LM Studio…): set `OPENAI_BASE_URL` (local only).
- Adding a provider: subclass `AIProvider` with `complete_json()` and `list_models()`, then register it in `backend/feedlens/ai/registry.py`.

## Caveats

> [!WARNING]
> Automated browsing **violates the terms** of Facebook, LinkedIn, and X, and accounts can get checkpointed. Keep it personal and small-scale, and consider a secondary account.

- FeedLens is **read-only**: it never posts, comments, or messages. Your password never passes through the app.
- The bot runs in a visible browser window by default. Headless mode is often blocked (Reddit blocks headless browsers when signed out). FeedLens does not try to evade anti-bot systems.
- Saved sessions stay with the browser that created them. If you uninstall that browser, reinstall it or remove the saved session and sign in again.
- Duplicate grouping is conservative: short posts or substantive edits may stay separate. It only groups within a run; re-analyze older saved runs to apply grouping.
- Post text is sent to the AI provider you choose. `backend/data/` holds session cookies: **never share or commit it**.
- Social sites change their markup often. If a platform returns 0 posts, check `backend/feedlens/scrapers/<platform>/selectors.py` and `backend/feedlens/scrapers/<platform>/js/*.js`. See [scraper repair locations](backend/feedlens/scrapers/README.md).

## FAQ

**Can I use it without an AI key?**
Yes. Posts are sorted by an offline keyword classifier. You get no AI summaries, and job scores only count matched keywords.

**How long does a run take?**
It depends on the number of posts and the speed setting. *Fast* mode pauses about 1 second per scroll, plus AI processing time for each batch.

**A platform returns 0 posts?**
Usually the site changed its markup. Check that platform's selectors in `backend/feedlens/scrapers/<platform>/selectors.py` and JS in `backend/feedlens/scrapers/<platform>/js/*.js`, or open an issue. See [scraper repair locations](backend/feedlens/scrapers/README.md).

**Where is my data?**
In `backend/data/`: browser sessions in `profiles/`; posts, results, your CV profile, and encrypted API keys in `feedlens.db`; the encryption key in `secret.key`. This folder is git-ignored. Do not send it to anyone. Delete it to wipe everything.

**Is my CV stored?**
The PDF is not. Only the Markdown profile you approved, with contact details removed. Delete it any time from the Job profile tab.

**What if the AI fails halfway?**
Your scraped posts are kept. Fix the key or switch models in Settings, open the run, and press **Re-analyze**.

**Does Ask AI send my entire database to the AI?**
No. It sends your question and short excerpts of up to 40 locally matched posts. AI may first turn the question into search filters; if no posts match, the answer-generation call is skipped.

## For developers

<details>
<summary><b>Manual setup and CLI</b></summary>

Requirements: Python ≥ 3.10, Node ≥ 20, and Chrome, Edge, or a full Playwright Chromium installation (with the sign-in limitation above).

Commands below use PowerShell from the repository root. See [development setup](CONTRIBUTING.md#development-setup) for macOS/Linux path changes.

```powershell
uv venv backend/.venv
uv pip install --python backend/.venv/Scripts/python -e "./backend[dev]"
if (-not (Test-Path backend/.env)) { Copy-Item backend/.env.example backend/.env }
cd frontend
npm ci
npm run build
cd ..
```

Put AI keys in `backend/.env` or enter them in the web UI. Run the backend (it also serves the built UI at http://127.0.0.1:8765):

```bash
cd backend && .venv\Scripts\feedlens serve --open
```

While working on the UI, also run the Vite dev server (http://localhost:5173, proxies `/api` to the backend):

```bash
cd frontend && npm run dev
```

Scrape from the command line, e.g. two job groups with ChatGPT:

```bash
cd backend && .venv\Scripts\feedlens run facebook --type group --source https://www.facebook.com/groups/aaa --source bbb -n 60 --jobs -k python -k remote --ai openai
```

Tests:

```powershell
backend/.venv/Scripts/python -m pytest -q backend/tests
cd frontend
node --test tests/*.test.cjs
```

</details>

<details>
<summary><b>Project layout</b></summary>

```text
backend/feedlens/      Python backend domains.
  api.py              Creates the FastAPI app and serves the built UI.
  cli.py              Provides the feedlens command-line entry point.
  demo.py             Creates synthetic demo runs.
  core/               Owns settings, authentication, encryption, messages, and request models.
  db/                 Owns tables, Database composition, and domain queries in repos/.
  routes/             Handles auth, preferences, platforms, keys, runs, agents, profiles, search, topics, and trends.
  ai/                 Owns credentials, model discovery, quotas, and adapters in providers/.
  analysis/           Classifies and summarizes posts, matches topics, and groups duplicates.
  jobs/               Owns CV profiles, adjacent-role data, and job scoring.
  runs/               Validates sources, runs collection and analysis, handles agents, and exports results.
  browser/            Owns isolated browser profiles, interactive sign-in, and cookie parsing.
  scrapers/           Owns facebook/, linkedin/, x/, and reddit/ with selectors.py and js/ resources.
backend/tests/        Verifies backend behavior with fake providers and synthetic fixtures.
frontend/src/         React, TypeScript, Vite, and Tailwind UI.
  App.tsx             Coordinates the workspace and routes.
  api/                Owns the HTTP client and shared payload types.
  lib/                Contains pure helpers for sources, search, trends, topics, and categories.
  components/ui/      Provides shared accessible controls and overlays.
  features/           Groups home, auth, composer, run, sidebar, settings, history, trends, and ask screens.
  i18n/               Owns the reactive locale provider and dictionaries in locales/{vi,en,zh}/.
frontend/tests/       Checks helpers, UI flows, and locale key/placeholder parity.
docker-compose.yml    Configures optional Postgres.
```

See [ARCHITECTURE.md](ARCHITECTURE.md) for the screen/API map and where to look when something breaks.

</details>

<details>
<summary><b>Database: SQLite or Postgres</b></summary>

SQLite at `backend/data/feedlens.db` by default. For Postgres:

```bash
docker compose up -d
cd backend && uv pip install -e ".[postgres]"
```

Then set `DATABASE_URL=postgresql+psycopg://feedlens:feedlens@localhost:5432/feedlens` in `backend/.env`. Tables are created on startup.

</details>

## Self-hosting in the cloud

There is no public instance; FeedLens is designed to run on your own machine. This section is for anyone who wants to host a multi-user instance.

<details>
<summary><b>Architecture and deployment</b></summary>

| Part | Runs on | Config |
|---|---|---|
| Frontend | GitHub Pages | `.github/workflows/pages.yml` (re-enable it in the Actions tab), repo variable `VITE_API_URL` |
| Backend | Render (free tier, sleeps after 15 idle minutes) | `render.yaml` (Blueprint) |
| Database | Neon Postgres (free) | `DATABASE_URL` on Render |

For Railway, `backend/railway.json`, `frontend/railway.json`, and both Dockerfiles are ready.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/diagrams/cloud-architecture-dark.svg">
  <img src="docs/diagrams/cloud-architecture.svg" alt="An agent on the user's machine takes jobs from the FastAPI backend with an fla_ token; the backend stores data in Postgres; the frontend is on GitHub Pages">
</picture>

With the agent, scraping **runs on the user's machine**, using their browser and saved session. The server holds no social cookies unless you enable Server (cookie) mode below.

Flow:

1. Sign up on the web app.
2. **Settings → API keys:** paste a key. The server validates it by listing models, encrypts it (Fernet, key derived from `FEEDLENS_SECRET`), and stores it. The UI only shows the last 4 characters.
3. **Settings → Agent:** create an `fla_…` token (shown once; only its hash is stored) and run the agent:

   ```bash
   cd backend && .venv\Scripts\feedlens agent --server https://your-api.example.com --token fla_xxx
   ```

4. First time only, sign the agent in to the social site: `.venv\Scripts\feedlens login facebook`.
5. Click **New run → Start**. The agent polls every 2 seconds, scrapes in your browser, and uploads posts; the server analyzes them with your key.

Each account only sees its own runs, posts, and keys. The "New run" form and group list are saved to the account (`/api/preferences`). `feedlens push` (scrape once and upload, no queue) uses the same token.

Backend environment variables:

| Variable | Value |
|---|---|
| `FEEDLENS_MODE` | `cloud` |
| `DATABASE_URL` | Postgres connection string (Neon: `postgresql://…?sslmode=require`) |
| `FEEDLENS_SECRET` | random string ≥ 32 chars; signs sessions and encrypts API keys. **Never change it** once users exist |
| `FEEDLENS_ALLOW_SIGNUP` | `true` or `false` |
| `FEEDLENS_CORS` | frontend origin, e.g. `https://you.github.io` |

In cloud mode the server **ignores** API keys from the environment, so other users cannot spend the host's quota. Without `FEEDLENS_SECRET` the backend locks the whole API. 10 wrong passwords in 15 minutes (per IP or per email) triggers a temporary block. The frontend only needs `VITE_API_URL` at build time.

</details>

<details>
<summary><b>Server (cookie) mode: scrape without an agent</b></summary>

The server opens a headless Chromium with the login cookies you saved.

> [!CAUTION]
> Cookies are used from a datacenter IP, unlike the machine you normally use. Facebook/LinkedIn may ask for verification, sign you out, or **lock the account**. Use a secondary account. Cookies are as powerful as a password.

1. On your machine: `feedlens login facebook`, then upload the cookies:

   ```bash
   cd backend && .venv\Scripts\feedlens cookies push facebook
   ```

   This reads cookies from FeedLens's own browser profile (not your everyday browser profile). Alternatively: **Settings → Server scraping → Paste cookies** (Cookie-Editor JSON, `cookies.txt`, or `c_user=…; xs=…`).
2. **Settings → Check:** the server tries to open the home page with the cookies (about 10–30 seconds).
3. **New run → Run with: Server (cookie) → Start.**

- Cookies are encrypted at rest and never returned to the UI; only the last 4 digits of the account ID are shown.
- The server blocks images/video/fonts and runs **one** browser at a time (other runs queue).
- If the platform asks for sign-in or verification, the run stops and the cookie is marked **Expired**. Sign in again locally and upload fresh cookies.
- Disable this mode with `FEEDLENS_SERVER_SCRAPE=false`. The Docker image ships headless Chromium, and `/api/health` reports `"browser": true`.

</details>

## Roadmap

- [ ] Scheduled morning runs + Telegram/email alerts for jobs scoring ≥ 80
- [x] Upload a CV (PDF) for more accurate job matching
- [x] Ask questions over collected data ("any remote React jobs over 30M VND this week?")
- [x] Topic trend charts over time
- [ ] Ollama (fully local AI), Threads, TopCV/ITviec
- [ ] Desktop package (Tauri) so no terminal is needed

## License

[MIT](LICENSE)
