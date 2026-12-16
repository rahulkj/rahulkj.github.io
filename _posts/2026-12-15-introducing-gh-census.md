---
title: "Introducing gh-census — a periodic census of any GitHub user or org"
date: 2026-12-15T09:00:00-06:00
description: "A single-binary CLI that censuses every repo of any GitHub user or org — views, clones, release downloads, and package pulls — with daily snapshot tracking and an HTML dashboard"
featured: true
draft: false
toc: true
categories:
  - Technology
tags:
  - golang
  - github
  - cli
  - analytics
  - tools
---

GitHub buries the numbers I actually care about one repo at a time. I can see stars and forks on a profile page, but *how many people cloned this? downloaded that release? pulled the container image?* — that means opening every repository, then its Insights tab, then doing the maths in my head. Across dozens of public and private repos, that maths never happens. The numbers just sit there, unasked.

That's the itch behind [gh-census](https://github.com/rahulkj/gh-census).

**gh-census** *(n.) — a periodic census of a GitHub user or organization.* It's a Go CLI that enumerates **every repo** owned by any user or org, pulls views, clones, release downloads, and package pulls for all of them, and builds one report — HTML dashboard, Markdown summary, CSVs, and full JSON. It's MIT licensed, stdlib-only, and ships as a single static binary.

---

## Quick start

Grab a binary from the [v1.0.0 release](https://github.com/rahulkj/gh-census/releases/tag/v1.0.0) (macOS, Linux, Windows; amd64 and arm64), or build it yourself:

```sh
go build -o gh-census .
export GITHUB_TOKEN=<your-token>   # scopes: repo, read:packages
./gh-census --owner <user>         # or --org <organization>
```

Short aliases cover the everyday flags (`-u` owner, `-o` output dir, `-w` workers, `-l` limit, `-a` archive-old, `-v` version, `-h` help), and the target can also come from `GH_ANALYSIS_OWNER`. The token comes from `GITHUB_TOKEN`/`GH_TOKEN`, or from `gh auth token` if `gh` happens to be installed. A progress bar tracks the fetch, repos are fetched in parallel (25 workers by default), and even a full run over my own account — 148 repos listed, 61 analysed — is only a few hundred API calls.

```sh
./gh-census --org <org> --limit 3        # smoke test
./gh-census --owner <user> --out reports # one folder per census
```

---

## What it counts

| Metric | Source | Window |
|---|---|---|
| Repo views + uniques | Traffic API (`/traffic/views`) | last 14 days |
| Git clones + uniques | Traffic API (`/traffic/clones`) | last 14 days |
| Stars, forks, watchers, issues | Repo listing | snapshot |
| Release downloads | Sum of every asset's `download_count` | lifetime |
| Release downloads, daily | Snapshot diffs (see below) | from first run |
| Package pulls/downloads | Packages API per-version counts | lifetime |

Listing adapts to the owner: your own account gets public + private via `/user/repos`, an org goes through `/orgs/{org}/repos` (private included if your token is a member), and anyone else's repos come from the public listing. Archived repos are excluded by default — `--include-archived` brings them back.

Traffic only comes back where GitHub grants it to your token. For an org you don't belong to, you still get metadata, releases, and packages — traffic simply isn't available there.

---

## The report

The HTML dashboard is self-contained — inline CSS/JS, inline SVG charts, no external assets — and follows your OS light/dark preference, with a manual toggle on top.

Repos are split into **Public** and **Private** sections, each further divided into *newer* (last push ≥ 2020, not archived), *archived*, and *older* tables, sorted by last push. Row colours do the triage at a glance, with the legend spelled out above the tables:

- **green — active**: pushed within 90 days
- **pale yellow — recent**: pushed within 365 days
- **red — archive candidate**: not archived, no push for >3 years
- **orange — stale**: no push for 1–3 years

Alongside the dashboard you get `repos.csv`, `traffic_daily.csv`, `releases.csv`, `packages.csv`, `REPORT.md`, and `insights.json` with the full payload — daily series, popular referrers and paths included. The CSVs are the part I actually pivot in a spreadsheet when the dashboard raises a question.

---

## A census of my own account, in practice

Adjectives are cheap; here is what my latest full run over `@rahulkj` produced — 61 non-archived repos analysed, 87 archived excluded, 148 listed in total:

- **936 clones in 14 days** across 35 repos, led by `firn` (291) and `coffer` (110) — the projects behind two of my recent posts. Repo views for the same account totalled 26. Clones include CI noise (more on that below), but views alone would have told me nothing was happening.
- **547 lifetime release downloads** across 13 repos, led by `subnet-discovery` (295) — a repo nowhere near the top by clones. Different question, different answer, same report.
- **74 lifetime pulls** for my one container package, `firn`.
- **Daily release downloads already accruing**: 21 across analysed repos on Dec 15, 17 on Dec 16 — small numbers, but a series GitHub will never reconstruct for you after the fact.
- **A short, believable housekeeping queue**: after one archive pass (details below), the next census found zero archive candidates left and exactly one stale repo — `sample-k8s-app`, idle for a year, yet still cloned 9 times in 14 days. Flagged for a human decision, not acted on.

That's the usefulness in one screen: what's being cloned now, what keeps downloading over its lifetime, and what has quietly died — without opening 61 Insights tabs.

---

## Release downloads per day

This one took a detour. GitHub's API only exposes **lifetime cumulative** `download_count` per release asset — there is no historical daily breakdown to fetch, no matter how politely you ask. (Views and clones are the opposite problem: precise, but only retained for 14 days.)

So gh-census tracks daily downloads the honest way: every run appends a snapshot of per-asset cumulative counts to `release_snapshots.jsonl`, and consecutive snapshots are diffed into `release_downloads_daily.csv` (per repo) and `release_asset_downloads_daily.csv` (per asset). The first run is a baseline; from the next run onwards you get exact daily deltas. Run it from cron or launchd daily and the series builds itself. Assets that appear mid-window count from their creation; counts that reset (a replaced asset) are treated as new downloads and flagged as anomalies in the JSON.

---

## Housekeeping: archiving the untouched

A census is also a good moment to ask which repos are actually dead. The archive flags above are advisory, but `--archive-old` acts on the red tier:

```sh
./gh-census --owner <user> --archive-old --dry-run   # preview: lists candidates, changes nothing
./gh-census --owner <user> --archive-old             # archive everything idle >3 years
```

Each repo gets a live pre-check, then `PATCH archived=true`, verified in the response. Failures are logged and kept in the report. Archiving is reversible through the same API, and stale (1–3y) repos are deliberately *not* touched — they're flagged for review, not action. I ran it over my own account on Dec 14: 49 candidates requested, 49 archived, 0 failures — every one a repo I hadn't thought about in years. The next census found no archive candidates left, which is exactly the state I wanted to stay in.

---

## Why Go, in the end

The first reason is distribution, and it's boring in the best way. gh-census is **standard library only** — `go.mod` declares no dependencies at all — so the binary that lands on a cron box is the same single static file I built on my laptop: roughly 6 MB, no runtime to install, no version to negotiate with.

Releases work the same way: push a `v*` tag (or run the *Release* workflow) and GitHub Actions cross-compiles six binaries — macOS, Linux, and Windows on amd64 and arm64 — plus a `checksums-sha256.txt`. That's what makes "run it daily from cron or launchd" a realistic suggestion rather than a chore: the same binary runs in a cron job, a container, or a laptop, and can pick its token up from `gh auth token` if `gh` happens to be installed.

---

## Where it fits (and where it doesn't)

gh-census isn't a replacement for GitHub's own Insights pages — it aggregates them. A few honest constraints:

- **Views/clones are 14 days only.** GitHub retains nothing older via API, and no tool can fetch what isn't there.
- **"Uniques" are per-repo.** The same visitor cloning three repos counts three times in cross-repo sums. Totals are labelled *sum of per-repo uniques* — they are not counts of distinct people.
- **Clones include automation.** CI systems, mirrors, and bots clone constantly; several of my dustiest repos still "clone" a few times a week. Treat small numbers as background noise, spikes as signal.
- **Container package stats are `null` in REST.** Per-version download counts simply aren't exposed for containers, so those totals come from the public package page instead (flagged as `packages_api+web_scrape` in the output) — while version/tag lists still come from the API.
- **Daily downloads start at your first run.** The baseline problem again — past days can't be reconstructed, only tracked going forward.
- **Keep `output/` private.** A census of your own account puts private repo names in every generated file. That's the point of the report — and also why it shouldn't be committed to a public repo.

Where it shines is the question I started with: *"across everything I own, what is actually being cloned, downloaded, and pulled — and what has quietly died?"* One command, one folder of reports, updated daily.

---

If that sounds useful, the repo is here: [gh-census](https://github.com/rahulkj/gh-census), and the [v1.0.0 release](https://github.com/rahulkj/gh-census/releases/tag/v1.0.0) has binaries for macOS, Linux, and Windows if you don't want to build it yourself.

Enjoy!
