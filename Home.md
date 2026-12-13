# AI Quota & Spend Dashboard — Wiki

Welcome to the documentation Wiki for **AI Quota & Spend Dashboard**, a Manifest V3 Chrome extension (built with **React 19, TypeScript, and Vite**) that tracks token limits, spend, burn pace, and prepaid balances across **Anthropic / Claude**, **OpenAI**, **Google Gemini**, **Cursor**, and **custom OpenAI-compatible** providers in a unified Side Panel and compact popup.

Part of Brian Ward's open learning lab at **[sumoward.github.io](https://sumoward.github.io)** — local-first observability for multi-provider AI workflows.

> **Branch note:** The full extension implementation currently lives on the `main` branch of this repository (while `master` holds the initial README).

## Quick Navigation

- **[Setup and Build](Setup-and-Build)** — Prerequisites, `main` branch checkout, Vite build, Vitest suite, and loading unpacked in Chrome
- **[Architecture](Architecture)** — Adapters, core forecasting/alerts engine, MV3 background worker, React Side Panel/Popup, and Mermaid diagram
- **[Usage and FAQ](Usage-and-FAQ)** — Supported provider APIs, demo mode, threshold alerts, permissions, and privacy model

- **[AI & Agent Lessons Learned](AI-Lessons-Learned)** — Normalizing heterogeneous AI billing APIs, MV3 Side Panel + Popup state, and deterministic forecasting tests

## What Was Explored Here

- Tracking real spend, trailing 7-day burn rate, and cycle-end projections across multiple AI subscriptions and pay-as-you-go APIs
- Unifying official organization cost APIs (Anthropic Admin, OpenAI Org Costs), prepaid balance endpoints (OpenRouter, DeepSeek), opt-in Cursor session usage, and manual budget trackers
- Building a dual-surface Chrome MV3 UI (**Side Panel** + **compact Popup** + color-coded toolbar badge) with `chrome.alarms` background polling
