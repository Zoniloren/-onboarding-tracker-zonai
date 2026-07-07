# Onboarding Virtual Tracker — Zonai Co.
> **High velocity → high value · 14-day activation window**

A lightweight, browser-based tool for Customer Success Managers to track Apollo.io onboarding progress across all their client accounts — no backend, no login, works entirely in the browser.

---

## What it does

- **Client management** — add and manage multiple client accounts
- **Client Qualifier** — capture key meeting info and discovery signals before every session
- **14-day timeline** — visual day-by-day progress tracker with session markers
- **Feature activation checklist** — 14 Apollo features across Core, Advanced, and AI tiers
- **Smart activation strategy** — auto-generated talk tracks, quick wins, and risk flags based on client intel (industry, objectives, pain points)
- **Seat activation tracker** — monitor user adoption vs contracted seats
- **Session log** — up to 7 sessions per client with dates and notes
- **Monthly Excel export** — one-click download of all client data including qualifier answers
- **Dark / Light mode** — user preference saved automatically
- **Auto-save** — all data saved locally in the browser (localStorage)

---

## Client Qualifier

Each client has a dedicated **Client Qualifier** panel visible directly in the Clients tab. It captures:

| Field | Type |
|---|---|
| Meeting Date | Date picker |
| Customer Name | Text |
| Meeting Name | Text |
| Email(s) | Text |
| Seats | Text |
| Plan | Text |
| ARR | Text |

Plus **6 discovery questions** with Yes / No checkmarks:

| Tag | Question |
|---|---|
| Discovery | Can you walk me through your workflow today? |
| Challenges | What's your biggest challenge? |
| Goal | What are you hoping to achieve with Apollo? |
| Upsell | Who else on your team could use this? |
| Understanding | Does everything make sense? |
| Close | What should we do next? |

All qualifier data is auto-saved per client and exported to Excel.

---

## How to use

### Option A — GitHub Pages (recommended for teams)
1. Fork or clone this repo
2. Go to **Settings → Pages → Branch: main → Save**
3. Share the link: `https://your-username.github.io/onboarding-tracker-zonai/`

> ✅ Each CSM has their own fully independent data — localStorage is per browser. No one sees anyone else's clients or information. This is the ideal setup when each CSM manages their own book of business.

### Option B — Run locally
Just open `index.html` in any modern browser. No server needed.

---

## Data persistence

All data is saved automatically in the browser's `localStorage`. This means:

- ✅ Data persists when you close the browser or shut down your computer
- ✅ Data is available immediately when you reopen the app
- ✅ Each person's data is completely private and local to their own browser
- ⚠️ Data is tied to the browser — switching browsers or using Incognito will start fresh
- ⚠️ Clearing browser cache/data will erase saved information — always export Excel first

---

## Monthly workflow

1. Fill in client qualifier and discovery questions throughout the month
2. Track feature activation and seat adoption per client
3. Log sessions with dates and notes
4. At month end → go to **Monthly** tab → **Download Excel**
5. Type `RESET` to clear all data and start fresh for the new month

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
