<img src="https://raw.githubusercontent.com/Colorado-Startups/brand/v5.0.0/dist/crests/fusion-canyon-512.png" alt="Fusion Canyon crest: a phoenix" width="96">

# Fusion Canyon Wiki

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#FFF2E8","primaryTextColor":"#001970","primaryBorderColor":"#001970","lineColor":"#001970","textColor":"#001970"}}}%%
flowchart LR
  SRC["02_substance/sources_2026-09-22.md<br/>00_project_system/site_spec.md<br/>data/cs-regions.json"] --> ASTRO["Astro 7 static site (`f9d0c0a`)<br/>7 routes + 13-site GeoJSON map"]
  CS["coloradostartups.org<br/>daily sync-cs-data check"] -.-> SRC
  ASTRO --> CF["Cloudflare Workers Static Assets<br/>+ /mcp + /media/*"]
  CF --> FC["fusioncanyon.co<br/>HTTP/2 200"]
  FC --> NET["#3 of 6 Colorado Startups Places"]
```

[![Fusion Canyon 98 sq mi loop map](https://coloradostartups.org/maps/fusion-canyon.svg)](https://fusioncanyon.co/map/)

## 📊 KPIs & Live Rank (`#3 of 6`)

| Metric | Value | Source |
|---|---|---|
| Live Domain | [`https://fusioncanyon.co`](https://fusioncanyon.co) (`HTTP/2 200`, `7` routes, `0` `noindex`) | Cloudflare Worker |
| Tagline | `"Build for fusion."` (Alpenglow `#FF9B5A` / `#9A4901` on Navy `#001970`) | [`site_spec.md`](https://github.com/Colorado-Startups/fusion-canyon/blob/main/00_project_system/site_spec.md) |
| Footprint & Loop | `98 sq mi` (`1.03x` SV, `24.9 mi` span, `8` roads: `US-287 · CO-14 · I-25 · CO-392 · CO-257 · US-34 Bus · US-85 · US-34`) | [`website#254`](https://github.com/Colorado-Startups/website/pull/254) / [`#46`](https://github.com/Colorado-Startups/fusion-canyon/pull/46) |
| Core & Nearby Cities | Core: `Fort Collins`, `Loveland`, `Windsor`, `Greeley` · Nearby: `Timnath`, `Wellington`, `Berthoud`, `Johnstown`, `Evans`, `Estes Park` | [`data/cs-regions.json`](https://github.com/Colorado-Startups/fusion-canyon/blob/main/data/cs-regions.json) |
| 2020 Census Population | `387,699` core (`460,937` with `6` nearby towns) | [`sources_2026-09-22.md`](https://github.com/Colorado-Startups/fusion-canyon/blob/main/02_substance/sources_2026-09-22.md) |
| 4-Way Tally | `3` Startups · `1` Investor · `0` Events · `34` Resources (`38` score) | Live `/data/region.json` |
| MCP & Discovery | [`fusioncanyon.co/mcp`](https://fusioncanyon.co/mcp) (`11` tools), `api-catalog`, `server-card.json`, `ai-catalog.json`, `llms.txt` | `site/src/worker.ts` |

## 🧭 Architecture & Anchors

| Component | Purpose |
|---|---|
| `00_project_system/site_spec.md` | Route contract (`/`, `/map/`, `/directory/`, `/fusion/`, `/sources/`, `/about/`, `/ai/`), palette, honesty rules |
| `02_substance/sources_2026-09-22.md` | Verified primary sources (`CSU ALEPH`, `ATLAS`, `DOE RISE`, `Marvel Fusion`, `PRPA Rawhide`; `0` lint warnings) |
| `03_deliverables/map/` | `13`-site GeoJSON corridor & byte-range video loops (`/media/*`) |
| `00_project_system/tasks.md` | Live tracking links & shipped milestone history ([`#47`](https://github.com/Colorado-Startups/fusion-canyon/pull/47)) |

## 🔒 DNS & Security Posture

| Control | State |
|---|---|
| Cost | `$0` Free Cloudflare zone (`www` 301 -> apex, RUM off) |
| Mail lockdown | Null MX `0 .`, SPF `-all`, strict DMARC, Null DKIM `*._domainkey` live |
| DNSSEC | **Active** (`DS` keytag `2371`, `ad` validated `RRSIG` verified 2026-12-11, [`#40`](https://github.com/Colorado-Startups/fusion-canyon/issues/40) closed) |

## 🎯 Project Board `#8` (Features & Improvements, Ordered `P1` to `P3`)

| Order | Priority | Column | Item | Scope |
| ---: | :---: | --- | --- | --- |
| `1` | `P1` | `Next` | Draft Card | Brand v5 second pass: phoenix crest, then final pin |
| `2` | `P1` | `Next` | Draft Card | Sync `fusioncanyon.co` local events, startups, and `/mcp` feed with Region Games |
| `3` | `P2` | `Next` | Draft Card | `8.2` Empty the Quality queue |
| `4` | `P2` | `Next` | Draft Card | `2.2` Add the reader token, labels and issue types |
| `5` | `P2` | `Next` | Draft Card | `2.3` Record the baseline and fix the quick misses |
| `6` | `P2` | `Next` | Draft Card | Claude settings: deny credential paths, add the Claudius files |
| `7` | `P2` | `Next` | Draft Card | AI security review on every pull request |
| `8` | `P2` | `Next` | Draft Card | Pull requests: link the issue, lead with a table, stay small |
| `9` | `P3` | `Ideas` | Draft Card | Upgrade `sync-cs-data.yml` to open an automated sync PR when `regions.json` changes |
| `10` | `P3` | `Ideas` | Draft Card | Pin Marvel Fusion Fort Collins street address on `/map/` once publicly listed |
| `11` | `P3` | `Ideas` | Draft Card | Add Greeley innovation sites (UNC, Weld County startups) to `/map/` and `/directory/` |
| `12` | `Done` | `Done` | [`#47`](https://github.com/Colorado-Startups/fusion-canyon/pull/47), [`#46`](https://github.com/Colorado-Startups/fusion-canyon/pull/46), [`#43`](https://github.com/Colorado-Startups/fusion-canyon/pull/43), [`#42`](https://github.com/Colorado-Startups/fusion-canyon/pull/42) | Visual docs cleanup, `98 sq mi` Greeley expansion, `fusioncanyon.co` launch, `sync-cs-data` |

## 🐛 GitHub Issues (Bugs, Errors & Quick Fixes, Ordered `P2` to `P3`)

| Order | Priority | State | Issue | Action |
| ---: | :---: | --- | --- | --- |
| `1` | `P2` | `Open` | [`#34`](https://github.com/Colorado-Startups/fusion-canyon/issues/34) | Dependabot: add the `14`-day cooldown |
| `2` | `P2` | `Open` | [`#35`](https://github.com/Colorado-Startups/fusion-canyon/issues/35) | Bring action and pack pins to latest allowed |
| `3` | `P3` | `Open` | [`#24`](https://github.com/Colorado-Startups/fusion-canyon/issues/24) | Map: switch `03_deliverables/map/index.html` hillshade `#000000` to navy light-only |
| `4` | `P3` | `Open` | [`#9`](https://github.com/Colorado-Startups/fusion-canyon/issues/9) | Add corridor sites (Fort Collins, Loveland, Windsor, Greeley) to GeoJSON |
| `5` | `P3` | `Open` | [`#8`](https://github.com/Colorado-Startups/fusion-canyon/issues/8) | Re-verify Silicon Valley and Photon Mountain comparison populations |
| `6` | `Done` | `Closed` | [`#45`](https://github.com/Colorado-Startups/fusion-canyon/issues/45), [`#40`](https://github.com/Colorado-Startups/fusion-canyon/issues/40), [`#36`](https://github.com/Colorado-Startups/fusion-canyon/issues/36), [`#26`](https://github.com/Colorado-Startups/fusion-canyon/issues/26), [`#25`](https://github.com/Colorado-Startups/fusion-canyon/issues/25), [`#23`](https://github.com/Colorado-Startups/fusion-canyon/issues/23) | Closed synced `cs-regions.json`, verified DNSSEC active, fixed 16 lint warnings, Phoenix spec, Greeley inclusion, retired dark draft |

## 🤝 Attribution & Region Games Sync

> Built jointly by Colorado Startups and Colorado Compute.

| Metric | State | Tracker |
| --- | --- | --- |
| Region Games Hub | `Fusion Canyon` ranked `#3 of 6` live on [`coloradostartups.org`](https://coloradostartups.org/regions/fusion-canyon/) | [`Project #8`](https://github.com/orgs/Colorado-Startups/projects/8) |
| Connector Seat | [`Fusion Canyon Connector`](https://coloradostartups.org/get-involved/fusion-canyon-connector/) (`4` core cities synced) | [Issues](https://github.com/Colorado-Startups/fusion-canyon/issues) |
