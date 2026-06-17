# Onboarding Virtual Tracker — Zonai Co.

> **High velocity → high value · 14-day activation window**

A lightweight, browser-based tool for Customer Success Managers to track Apollo.io onboarding progress across all their client accounts — no backend, no login, works entirely in the browser.

---

## What it does

- **Client management** — add and manage multiple client accounts
- **14-day timeline** — visual day-by-day progress tracker with session markers
- **Feature activation checklist** — 14 Apollo features across Core, Advanced, and AI tiers
- **Smart activation strategy** — auto-generated talk tracks, quick wins, and risk flags based on client intel (industry, objectives, pain points)
- **Seat activation tracker** — monitor user adoption vs contracted seats
- **Session log** — up to 7 sessions per client with dates and notes
- **Monthly Excel export** — one-click download of all client data
- **Dark / Light mode** — user preference saved automatically
- **Auto-save** — all data saved locally in the browser (localStorage)

---

## How to use

### Option A — GitHub Pages (recommended for teams)

1. Fork or clone this repo
2. Go to **Settings → Pages → Branch: main → Save**
3. Share the link: `https://your-username.github.io/onboarding-tracker-zonai/`

> ⚠️ Each person has their own data — localStorage is per browser. This is ideal when each CSM manages their own book of business.

### Option B — Run locally

Just open `index.html` in any modern browser. No server needed.

---

## Tech stack

- Pure HTML + CSS + JavaScript — zero dependencies to install
- [SheetJS (xlsx)](https://sheetjs.com/) via CDN — for Excel export
- localStorage — for data persistence

---

## Features tracked

| Feature | Tier |
|---|---|
| Enrichment activation | Core |
| Dialer configuration | Core |
| Email configuration | Core |
| Sequence configuration | Core |
| Workflow configuration | Core |
| Record actioned | Core |
| List building | Core |
| Chrome extension set up | Core |
| Power up activation | Advanced |
| Score in filter section | Advanced |
| Signals in filter section | Advanced |
| LinkedIn prospecting + integration | Advanced |
| AI sequence creation | AI |
| AI filters creation | AI |

---

## Made by

**Oscar Lorenzoni** · Powered by **Zonai Co.**
