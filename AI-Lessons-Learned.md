# AI & Agent Lessons Learned (AI Quota & Spend Dashboard)

This page records what we learned about working with AI and autonomous coding agents while building **AI Quota & Spend Dashboard** (`sumoward/ai-quota-dashboard`).

## How AI & Agents Interacted with Multi-Provider Billing & MV3

- **Adapter isolation tames inconsistent provider APIs:** Anthropic Admin, OpenAI Org Costs, OpenRouter/DeepSeek prepaid balances, Cursor session usage, and manual budgets all expose different schemas and auth headers. Putting each provider behind a typed TypeScript adapter kept agent edits scoped and prevented cross-provider regressions.
- **Demo mode doubles as a test and review harness:** Shipping deterministic demo data allowed both automated Vitest suites and visual UI reviews of the React Side Panel, compact Popup, and toolbar badge without exposing live API keys.
- **Pure forecasting logic is easy to verify:** Separating trailing 7-day burn-rate math, cycle-end projections, and alert thresholds into a pure core engine made edge cases (month rollovers, zero-spend days, prepaid exhaustion) straightforward to unit test.

## Verification Boundaries

- **Mocked provider responses vs. live org billing endpoints:** Unit tests verify adapter parsing against fixture payloads, while real provider rate limits, admin-key scopes, and Chrome `chrome.alarms` background wakeups require testing with real accounts in Chrome.

## Practical Takeaways

- **Always build a zero-credential demo mode for API-heavy extensions:** It lets agents, reviewers, and new users inspect every chart and alert state safely.
- **Separate provider adapters from core math:** Keep burn-rate and projection logic completely free of `fetch` or `chrome.*` calls.
- **Guard secrets by architecture:** Never log API keys or include them in exported diagnostics or demo fixtures.
