---
title: "Introducing Immigration Tracker — EB-2, EB-3, and Naturalization in one place"
date: 2026-12-03T16:00:00-05:00
description: "A small, self-hosted dashboard for tracking EB-2/EB-3 visa bulletin priority dates and USCIS N-400 processing timelines"
featured: true
draft: false
toc: true
categories:
  - Technology
tags:
  - nodejs
  - immigration
  - dashboard
  - self-hosted
  - tools
---

If you've ever tracked visa bulletin movement, you know the drill — open the monthly bulletin, compare Dates for Filing and Final Action Dates, check another country, then go look up USCIS processing times somewhere else. I wanted a simple, self-hosted view that put the pieces I care about in one place. That's what led me to build [Immigration Tracker](https://github.com/rahulkj/immigration-tracker), which is also live at [prioritypath.eventful.day](https://prioritypath.eventful.day).

Immigration Tracker is a small website that tracks **EB-2** and **EB-3** employment-based visa bulletin priority dates — both **Dates for Filing** and **Final Action Dates** — from **January 2020 to the present**, across all chargeability areas. It also includes a **Naturalization** tab with an N-400 eligibility calculator and USCIS case inquiry/processing data.

> This is an informational tracker, not legal advice, and it's not affiliated with the U.S. Department of State or USCIS. Always verify anything you rely on against the [official visa bulletin](https://travel.state.gov/content/travel/en/legal/visa-law0/visa-bulletin.html).

---

## What it tracks

The dashboard is split into two main areas:

### EB-2 and EB-3 visa bulletin

The visa bulletin view gives you two cumulative charts — one for EB-2 and one for EB-3. Each chart plots the 2020-to-present history on a continuous timeline, with two lines:

- **Dates for Filing**
- **Final Action**

A country picker switches the whole dashboard between chargeability areas like India, China, Mexico, Philippines, Rest of World, El Salvador/Guatemala/Honduras, and Vietnam. The selected country drives the summary cards, both charts, the history table, and the CSV export.

Since the timeline keeps growing every month, the chart header includes range controls: quick `1Y / 3Y / 5Y / All` buttons and a custom `from → to` year picker. The full history stays available in the month-by-month table and CSV download, even when you're looking at a narrower window.

### Naturalization

The Naturalization tab has two parts:

- **Eligibility calculator** — estimates the earliest date you can file Form N-400 based on your green card date, the 5-year or 3-year (marriage-based) rule, and optional trip information.
- **USCIS case inquiry dates** — shows receipt dates currently being processed and processing-time ranges for ~90 field offices, with an office picker, searchable table, date-history chart, and CSV export.

---

## Quick start

The app needs **Node.js 22.5+** because the N-400 reader uses the built-in `node:sqlite` module.

```bash
npm install
npm run seed       # build the bundled 2020→now visa bulletin dataset
npm run seed:n400  # build the bundled N-400 processing-date snapshots (optional)
npm start
```

Then open `http://localhost:3000`.

The seed commands are mainly for a fresh checkout or when you want to rebuild the bundled snapshots. The server serves the committed `data/bulletins.json` and `data/n400.json`, so the site can come up immediately even without network access.

---

## How the data stays current

The app refreshes data on startup, on a timer, and whenever you hit **Refresh data** in the UI.

For visa bulletin data, the scraper uses two sources:

1. **Primary source (always)** — downloads the CC0 [`visa_bulletin.csv`](https://raw.githubusercontent.com/armanckeser/visa-bulletin-data/main/data/visa_bulletin.csv) mirror from `armanckeser/visa-bulletin-data`. That repo is updated daily from official Department of State bulletins, including historical months retrieved through the Wayback Machine when needed.
2. **Official source (best effort)** — attempts a direct scrape of the official [travel.state.gov bulletin](https://travel.state.gov/content/travel/en/legal/visa-law0/visa-bulletin.html) for the newest month(s). If the official site returns a Cloudflare challenge or the layout changes, it logs the error and falls back to the mirror data.

For naturalization data, `lib/n400.js` downloads the latest daily SQLite release from [jzebedee/uscis](https://github.com/jzebedee/uscis), reads the N-400 rows with Node's built-in `node:sqlite`, and keeps ~14 monthly snapshots so case inquiry dates can be charted over time.

Refresh behavior can be tuned with environment variables:

| Variable | Default | Meaning |
|---|---|---|
| `PORT` | `3000` | HTTP port |
| `REFRESH_INTERVAL_HOURS` | `6` | How often stale data is auto-refreshed |
| `OFFICIAL_SCRAPE` | `true` | Set to `false` to skip direct travel.state.gov attempts |
| `FETCH_TIMEOUT_MS` | `12000` | Per-request timeout |

---

## API endpoints

The server also exposes a small API, which makes it easy to reuse the data elsewhere:

| Endpoint | Description |
|---|---|
| `GET /api/data` | Full dataset (`meta.countries` + monthly `bulletins`) |
| `GET /api/countries` | Available chargeability areas |
| `GET /api/n400` | N-400 offices and monthly processing-date snapshots |
| `GET /api/latest?country=IN` | Latest bulletin and previous one for a country |
| `GET /api/status` | Last refresh time, next refresh, source, record count |
| `POST /api/refresh` | Trigger a refresh now |
| `GET /healthz` | Health check |

---

## Build and deployment

The repo also includes the usual packaging bits I like having around for self-hosted apps. There's a `Dockerfile` based on `node:22-alpine`, GitHub Actions workflow for multi-arch builds, and CI/deployment scripts for pushing images and generating manifests. The container exposes port `3000` and health checks `/healthz`, so it's easy to run behind Traefik or in a homelab Kubernetes setup.

---

## Why I built it

I wanted something lightweight that I could run myself, with the data refreshed automatically and the history visible in one place. No hunting across multiple pages every month, no manual spreadsheet updates — just a clean dashboard for the dates I actually check.

If you're tracking EB-2/EB-3 movement or keeping an eye on naturalization timelines, give [Immigration Tracker](https://github.com/rahulkj/immigration-tracker) a look, or check out the live site at [prioritypath.eventful.day](https://prioritypath.eventful.day).

Enjoy!