# Monash Exchange Tracker: Public Demo

[![Live Demo](https://img.shields.io/badge/Live_Demo-waldo0926.github.io-2563eb?style=for-the-badge)](https://waldo0926.github.io/monash-abroad-tracker-demo/)
[![Type](https://img.shields.io/badge/Type-Portfolio_Demo-7c3aed?style=for-the-badge)](#)
[![Data](https://img.shields.io/badge/Data-Synthetic_Only-475569?style=for-the-badge)](#privacy-boundary)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)

**English** · [简体中文](README.zh-CN.md)

[**Public demo**](https://waldo0926.github.io/monash-abroad-tracker-demo/) · [Architecture](ARCHITECTURE.md) · [Synthetic current dataset](./data/current.json) · [Synthetic comparison baseline](./data/comparison.json) · [Synthetic change feed](./data/changes.json)

A portfolio-safe public demonstration of my **Monash semester-exchange tracking system**.

The private production system collects program-search data, normalises fields, detects field-level changes, preserves historical snapshots, compares application rounds, builds reports, and publishes an access-controlled viewer. This repository demonstrates the interactive filtering, sorting, and round-comparison workflow using **100% fictional data**, without exposing production records or scraper internals.

> **Synthetic-data notice:** every institution, country, URL, date, score, availability status, previous-round baseline, and place count here is fictional and exists solely to drive the UI demo.

![The demo viewer: filters on the left, the change summary against the previous round, and the program table with change chips and QS ranks. All data is fictional](docs/demo-desktop-en.png)

## What this demo shows

- **Search & multi-facet filtering:** English / 简体中文 switching, university/country search, OR-within-facet / AND-across-facet filters, live dynamic facet counts, removable filter chips, clickable summary tiles (Total / Green / Yellow / Red / Closed), and table sorting.
- **Runtime round comparison:** compares `data/current.json` against `data/comparison.json` in the browser to compute availability, place, cut-off, opening/closing, and new-program change chips, backed by a collapsible 10-tile change summary and a day-by-day feed supporting `#changes` deep links across [`signin.html`](./signin.html) and [`index.html`](./index.html).
- **QS rankings & metadata:** sortable synthetic QS column falling back from 2027 to 2026 tables and best subject rank for specialist schools (hover/tap for full subjects), keeping "Not listed" distinct from poor ranks, plus search/detail consistency warnings and cut-offs/anticipated places.
- **Responsive UX & sign-in preview:** mobile sidebar drawer, inline change values on phone cards, light/dark toggle, comfortable/compact density switch, and a static bilingual preview of the production sign-in page ([`signin.html`](./signin.html)) with no credential verification.

The public page intentionally presents itself as a **static portfolio demo**, not a live Monash data feed.

## How the comparison demo works

`data/current.json` stores a synthetic current round and `data/comparison.json` stores a separate synthetic previous-round baseline. Change badges and before/after values are calculated in the browser at runtime rather than hard-coded in HTML, mirroring production comparison semantics (fewer places or higher comparable cut-offs flag as adverse; lower cut-offs, more places, or reopened intake flag as favourable).

## Tech stack

| Part | Built with |
| --- | --- |
| Crawler and pipeline | Python 3, `requests`, BeautifulSoup with `lxml`, Playwright (headless Chromium only on HTTP 403 refusal) |
| Reports and rankings | `openpyxl` for Excel comparison workbooks and QS ranking builds |
| Tests | pytest against trimmed HTML fixtures and a stub fetcher |
| Scheduling | systemd timers on an always-on home Debian machine pushing refreshed datasets |
| Viewer | Dependency-free HTML, CSS, and JavaScript deployed via GitHub Actions and GitHub Pages |
| Sign-in | Standard-library Python service issuing HMAC-signed cookies verified by Nginx `auth_request` |

## Production system highlights

Running daily in private production since August 2026, key engineering choices behind the system include:

- **Polite collection & guards:** discovers all ~164 programs dynamically, honours `robots.txt` (`Crawl-delay: 30`), carries forward old values on isolated detail 5xx/timeouts, aborts cleanly if the listing fails or discovered count drops >20%, and keeps raw page strings beside normalised values.
- **Pure comparison & verified QS matching:** freezes closed rounds (`baseline` + original JSON/CSV/Excel + SHA-256) so diffs recompute purely from `(baseline, current)` without row drift, and resolves QS aliases manually (catching mismatches such as HKU vs. HKMU) while failing builds on any unresolved partner.
- **Ops hardening & scheduling:** avoids GitHub runner 403 blocks via a 19:00 Debian timer + 2-hourly retry guard, validates every dataset schema and JSON/CSV parity offline before publishing (covering `[skip ci]` runs too), enforces zero-write `--dry-run`, surfaces >30 h staleness warnings, and fixed real bugs (git conflict markers, backfill race conditions, `set -o pipefail` + `grep -q` SIGPIPE, macOS Desktop TCC).
- **Access control & offline testing:** protects the live viewer behind a custom bilingual sign-in page using loopback Basic Auth verification, stateless per-user-fingerprint HMAC cookies (instant invalidation on password/account change, 6 attempts/min IP limit), and full stub-fetcher pipeline tests. See **[ARCHITECTURE.md](ARCHITECTURE.md#8-private-reporting-and-viewer)** and **[signin.html](./signin.html)**.

## Public demo vs. private production system

| Component | Private production system | This public demo |
| --- | --- | --- |
| Scraper / crawler | Daily scheduled collection on self-hosted Debian box (`robots.txt` respected) | Not published |
| Normalisation & tracking | Full production pipeline, append-only history, frozen round baselines, Excel reports | Synthetic schema, 12 synthetic records, runtime browser diff |
| Viewer & deployment | Auth-gated live viewer with custom sign-in page | Public GitHub Pages demo + static sign-in preview |

See **[ARCHITECTURE.md](ARCHITECTURE.md)** for the full sanitised system design.

## Privacy boundary

This public repository intentionally excludes real Monash program records, historical change logs/snapshots, frozen baselines, Excel reports, credentials, access-control files, and production crawler source code. The real production tracker and its datasets remain strictly isolated in a separate private repository and deployment.

## Repository structure

```text
.
├── index.html              # Search, facets, comparison chips, bilingual UI
├── signin.html             # Preview of the production sign-in page (no authentication)
├── ARCHITECTURE.md         # Sanitised production-system architecture
├── ARCHITECTURE.zh-CN.md   # Chinese architecture overview
├── CHANGELOG.md            # Demo release history
├── LICENSE                 # MIT License
├── README.md
├── README.zh-CN.md
└── data/
    ├── current.json        # Synthetic current dataset
    ├── comparison.json     # Synthetic previous-round baseline
    └── changes.json        # Synthetic day-by-day change feed
```

## Run locally

Because the page loads JSON with `fetch()`, serve the directory over a local HTTP server instead of opening `index.html` directly:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000/`.

## Disclaimer

This is an independent portfolio project and is **not an official Monash University service**. All records in this demo are synthetic and must not be used for exchange planning, eligibility decisions, or application advice.

## License

Released under the [MIT License](LICENSE).
