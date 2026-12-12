# Setup and Build

> **Branch note:** The full extension codebase lives on the `main` branch (`master` currently holds only the initial `README.md`).

## Prerequisites

- **Node.js** & **npm**
- **Google Chrome** (with Manifest V3 Side Panel support)

## Install, Test & Build

```bash
git checkout main
npm install
npm test        # Vitest unit tests (adapters, alerts, config, pace)
npm run typecheck
npm run build   # tsc --noEmit && vite build -> dist/
```

### Additional Scripts

- `npm run dev` — Start Vite dev server
- `npm run test:watch` — Run Vitest in watch mode
- `npm run icons` — Regenerate extension PNG icons via `scripts/generate-icons.mjs`

## Load Unpacked in Chrome

1. Run `npm run build` to generate the production bundle in `dist/`.
2. Open `chrome://extensions` in Chrome and enable **Developer mode** (top right).
3. Click **Load unpacked** and select the `dist/` folder.
4. Click the **AI Quota** toolbar icon for the compact popup, or click **Side Panel** to open the full dashboard.
5. Open **Settings → Load Demo Data** to preview burn-rate charts and alerts immediately before configuring API keys.