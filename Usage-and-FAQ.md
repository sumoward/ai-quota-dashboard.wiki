# Usage and FAQ

## Supported Providers & Modes

- **Anthropic / Claude:** Official Admin API (`/v1/organizations/cost_report` & `/v1/organizations/usage_report/messages`) or manual budget pacing.
- **OpenAI:** Official Organization Costs & Usage API (`/v1/organization/costs` & `/v1/organization/usage/completions`) or manual budget pacing.
- **Google Gemini:** API key connectivity check plus optional custom billing proxy or manual budget/token pacing.
- **Cursor:** Opt-in local browser session usage capture (`cursor.com/api/usage`, requires granting optional host permission) or manual fast-request quota + on-demand spend pacing.
- **Custom / OpenAI-Compatible:** Built-in presets for **OpenRouter** (`/api/v1/credits`) and **DeepSeek** (`/user/balance`), generic JSON billing endpoints, or manual trackers.

## Alerts & Toolbar Badge

- The toolbar badge updates color (**green** / **amber** / **red**) to reflect budget status at a glance.
- Configurable warning (default **80%**) and critical (default **95%**) notifications fire via `chrome.notifications` with per-period deduplication so you aren't spammed on every poll.

## Permissions & Privacy

- **Install-time permissions:** `storage`, `alarms`, `notifications`, `sidePanel`, plus official API hosts (`api.anthropic.com`, `api.openai.com`, `generativelanguage.googleapis.com`, `openrouter.ai`, `api.deepseek.com`).
- **Optional host permissions:** `https://cursor.com/*` and `https://*/*` are only requested if you enable Cursor session capture or custom endpoints.
- **Local-first:** API keys remain in `chrome.storage.local` and JSON config exports strip secrets by default.