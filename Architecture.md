# Architecture

AI Quota & Spend Dashboard separates provider adapters, pure forecasting/alert math, `chrome.storage.local` persistence, and React 19 UI surfaces across the Side Panel and toolbar popup.

## Data & Alert Flow

```mermaid
flowchart TD
    UI["React 19 UI (src/ui/sidepanel & popup)"] <-->|Config & cached snapshots| STORE["src/core/storage.ts (chrome.storage.local)"]
    BG["src/background/index.ts (MV3 Service Worker + chrome.alarms)"] --> ADAP["src/adapters/ (anthropic, openai, gemini, cursor, custom)"]
    ADAP -->|Normalized spend & balances| BG
    BG --> PACE["src/core/pace.ts (7-Day Burn Rate & Cycle Projection)"]
    BG --> ALERTS["src/core/alerts.ts (80% / 95% Threshold Deduplication)"]
    ALERTS --> NOTIF["chrome.notifications & Color-Coded Badge"]
    BG --> STORE
```

## Directory Breakdown (`main` branch)

| Path | Responsibility |
| --- | --- |
| `public/manifest.json` | MV3 manifest (`v1.0.0`, `storage`, `alarms`, `notifications`, `sidePanel`, provider host permissions, optional `cursor.com` / `https://*/*`) |
| `src/adapters/` (`anthropic.ts`, `openai.ts`, `gemini.ts`, `cursor.ts`, `custom.ts`, `types.ts`) | Provider fetchers for Anthropic Admin API, OpenAI Org Costs/Usage, Gemini key check/proxy, opt-in Cursor usage, and OpenRouter/DeepSeek/custom JSON |
| `src/core/` (`pace.ts`, `alerts.ts`, `config.ts`, `format.ts`, `storage.ts`) | Billing-cycle pacing, trailing 7-day burn rate, warning/critical alert deduplication, config import/export, and local storage |
| `src/background/index.ts` | MV3 service worker handling scheduled `chrome.alarms` polling, toolbar badge updates, and desktop notifications |
| `src/ui/` (`sidepanel/`, `popup/`, `components/`, `styles.css`) | React 19 Side Panel dashboard, compact toolbar popup, and shared UI components |
| `src/types/index.ts` | Shared TypeScript types for accounts, usage snapshots, and alert states |
| `tests/` (`adapters.test.ts`, `alerts.test.ts`, `config.test.ts`, `pace.test.ts`) | Vitest unit test suites |
| `scripts/generate-icons.mjs` | Icon asset generator for `16/32/48/128` PNGs |