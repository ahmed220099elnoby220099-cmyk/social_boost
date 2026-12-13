# SOCIAL BOOST

A complete, mobile-first, full-stack social media account management web application for **Instagram** and **TikTok** built with a playful cartoon / scrapbook / retro-brutalist design system and Progressive Web App (PWA) support.

## Key Features

- **10 Complete Views**: Welcome / Platform Selection, Account Connection, Main Dashboard, Target Account Search, Account Preview, Request Details, Request History, User Settings, Account Management, and Admin Dashboard.
- **Official OAuth 2.0 & Security**:
  - Zero social media password storage.
  - OAuth 2.0 authorization URL generation with state + PKCE (`S256`) and explicit user consent.
  - AES-256-GCM encryption for stored access & refresh tokens (`TOKEN_ENCRYPTION_KEY`).
  - HTTP-only `SameSite=Lax` sessions, timing-safe `X-CSRF-Token` validation, sliding-window rate limiting, and audit logging.
  - Local **Sandbox Test Mode** (`ALLOW_SANDBOX_MODE=true`) for testing connections, token expiration, reauthorization, and insights sync without live Meta/TikTok developer keys.
- **Strict 7-Minute Server-Enforced Cooldown**:
  - Persisted in SQLite (`cooldowns` table) and validated atomically on the server.
  - Prevents page refresh bypass and simultaneous in-flight requests.
- **Honest Official API Enforcement**:
  - Neither Instagram Graph API nor TikTok Open API allows third-party apps to programmatically add or boost followers or likes. `Followers` and `Likes` requests are validated, logged, and return honest `Failed` results explaining the official API restriction rather than simulating fake success.
  - Official read-only `Official Insights Sync` / `Official Stats Sync` operations are supported and trigger the 7-minute cooldown upon completion.
- **PWA Support**: `manifest.json`, PNG app icons, service worker (`sw.js`), and offline fallback (`offline.html`).

## Project Structure

- `public/` — `index.html`, `manifest.json`, `sw.js`, `offline.html`, `icons/`
- `src/css/` — `style.css`, `responsive.css`, `animations.css`
- `src/js/` — `api.js`, `app.js`, `auth.js`, `dashboard.js`, `account-search.js`, `requests.js`, `cooldown.js`, `admin.js`
- `server/` — `server.js`, `config.js`, `db.js`, `db_worker.py`, `middleware/`, `services/`, `routes/`
- `database/` — `schema.sql`
- `tests/` — `run_tests.js`

## Running Locally

1. Copy `.env.example` to `.env` and set your secrets / optional OAuth credentials.
2. Start the server (Node.js 18+ and Python 3.11+ with built-in `sqlite3`):
   ```bash
   npm start
   ```
3. Open `http://localhost:3000`.
4. Run the automated integration test suite:
   ```bash
   npm test
   ```
   Default seeded admin username for testing the Admin Dashboard: `boost_admin`.
