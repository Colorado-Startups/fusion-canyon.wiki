<img src="https://raw.githubusercontent.com/Colorado-Startups/brand/v5.0.0/dist/crests/fusion-canyon-512.png" alt="Fusion Canyon crest: a phoenix" width="96">

# Fusion Canyon Wiki

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#FFF2E8","primaryTextColor":"#001970","primaryBorderColor":"#001970","lineColor":"#001970","textColor":"#001970"}}}%%
flowchart LR
  SRC["02_substance + 00_project_system/<br/>site_spec.md"] --> ASTRO["Astro 7 static site<br/>13-site GeoJSON map"]
  CS["coloradostartups.org<br/>daily sync-cs-data issue check"] -.-> SRC
  ASTRO --> CF["Cloudflare Workers Static Assets<br/>+ /mcp + /media/*"]
  CF --> FC["fusioncanyon.co<br/>HTTP/2 200"]
  FC --> NET["#3 of 6 Colorado Startups Places"]
```

[![Fusion Canyon map](https://coloradostartups.org/maps/fusion-canyon.svg)](https://coloradostartups.org/regions/fusion-canyon/)

## 📊 KPIs & Live Rank (`#3 of 6`)

| Metric | Value | Source |
|---|---|---|
| Live Domain | [`https://fusioncanyon.co`](https://fusioncanyon.co) (`HTTP/2 200`, `0` `noindex`) | Cloudflare Worker |
| Footprint & Loop | `81 sq mi` (`0.85x` SV, `16.7 mi` span, `6` roads: `US-287 · CO-14 · I-25 · CO-392 · CO-257 · US-34`) | `website#224` / `fusion-canyon#44` |
| Loop Cities | Fort Collins, Loveland, Windsor (Greeley/Evans excluded) | `data/cs-regions.json` |
| 4-Way Tally | `2` Startups · `1` Investor · `0` Events · `34` Resources (`37` score) | Live `/data/region.json` |
| MCP & Discovery | [`fusioncanyon.co/mcp`](https://fusioncanyon.co/mcp), `api-catalog`, `server-card.json`, `ai-catalog.json`, `llms.txt` | `site/src/worker.ts` |

## 🧭 Architecture & Anchors

| Component | Purpose |
|---|---|
| `00_project_system/site_spec.md` | Route contract (`/`, `/map/`, `/directory/`, `/fusion/`, `/sources/`, `/about/`, `/ai/`) |
| `02_substance/sources_2026-09-22.md` | Verified primary fusion & regional sources (`CSU ALEPH`, `Focused Energy`, `Marvel Fusion`) |
| `03_deliverables/map/` | 13-site GeoJSON corridor & byte-range video loops (`/media/*`) |
| `tools/voice_lint.py` + `sync-cs-data.yml` | Voice gate & daily sync check (`#42` merged) |

## 🔒 DNS & Security Posture

| Control | State |
|---|---|
| Cost | `$0` Free Cloudflare zone (`www` 301 -> apex, RUM off) |
| Mail lockdown | Null MX `0 .`, SPF `-all`, strict DMARC, Null DKIM `*._domainkey` live |
| Registrar / DNSSEC | `email_verified: true`; DNSSEC pending auto-DS window ([`#40`](https://github.com/Colorado-Startups/fusion-canyon/issues/40)) |

## 🎯 Project Board (`#8`)

| Priority | Status | Item | Scope |
|---|---|---|---|
| `P1` | `Next` | `Brand v5 second pass` | Final phoenix crest + `Brand v5.0.0` release pin |
| `P2` | `Next` | [`#40`](https://github.com/Colorado-Startups/fusion-canyon/issues/40), [`#34` to `#36`](https://github.com/Colorado-Startups/fusion-canyon/issues) | Auto-DNSSEC active check, Dependabot cooldown, action pins, voice-lint warnings |
| `P3` | `Ideas` | [`#8`, `#9`, `#23` to `#26`](https://github.com/Colorado-Startups/fusion-canyon/issues) | Comparison pop re-verify, map sites, doc backlog |
| `P0`/`P1` | `Done` | [`#41`](https://github.com/Colorado-Startups/fusion-canyon/issues/41) / [`#43`](https://github.com/Colorado-Startups/fusion-canyon/pull/43) / [`#44`](https://github.com/Colorado-Startups/fusion-canyon/pull/44) / [`#42`](https://github.com/Colorado-Startups/fusion-canyon/pull/42) | Live `fusioncanyon.co` Astro 7 + `/mcp` + `/media/*` + `cs-regions.json` sync |
| Board | Live | [`Project #8`](https://github.com/orgs/Colorado-Startups/projects/8) | Complete prioritized backlog |

## 🤝 Attribution & Region Games Sync

> Built jointly by Colorado Startups and Colorado Compute.

| Metric | State | Tracker |
| --- | --- | --- |
| Region Games Hub | `Fusion Canyon` ranked live #1 to #6 on `coloradostartups.org` (`website#234`, `ce462ef`) | [`Project #8`](https://github.com/orgs/Colorado-Startups/projects/8) |
| Co-Brand & Site | `fusioncanyon.co` synchronized with `/regions/fusion-canyon/` | [Issues](https://github.com/Colorado-Startups/fusion-canyon/issues) |
