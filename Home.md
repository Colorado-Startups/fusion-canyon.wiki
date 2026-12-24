<img src="https://raw.githubusercontent.com/Colorado-Startups/brand/v5.10.0/dist/crests/fusion-canyon-512.png" alt="Fusion Canyon crest: a phoenix" width="88">

# Fusion Canyon Wiki

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#FFF2E8","primaryTextColor":"#001970","primaryBorderColor":"#001970","lineColor":"#001970","textColor":"#001970"}}}%%
flowchart LR
  SRC["02_substance/ + site_spec.md<br/>data/cs-regions.json"] --> ASTRO["Astro 7 (`5e09e23`)<br/>7 routes · 13-site GeoJSON"]
  CS["coloradostartups.org<br/>daily sync-cs-data"] -.-> SRC
  ASTRO --> CF["Cloudflare Workers<br/>/mcp (11 tools) · /media/*"]
  CF --> FC["fusioncanyon.co (HTTP 200)<br/>#4 of 6 Regions · 98 sq mi"]
```

[![Fusion Canyon 98 sq mi loop map](https://coloradostartups.org/maps/fusion-canyon.svg)](https://fusioncanyon.co/map/)

## 📊 KPIs & Architecture

| Metric / Component | State | Link / Source |
|---|---|---|
| Live site & cost | [`fusioncanyon.co`](https://fusioncanyon.co) (`HTTP 200`, `7` routes, `$0` Free Cloudflare Worker) | [`site_spec.md`](https://github.com/Colorado-Startups/fusion-canyon/blob/main/00_project_system/site_spec.md) |
| Footprint & loop | `98 sq mi` (`1.03x` SV, `24.9 mi` span, `8` roads: `US-287 · CO-14 · I-25 · CO-392 · CO-257 · US-34 Bus · US-85 · US-34`) | [`website#254`](https://github.com/Colorado-Startups/website/pull/254) · [`#46`](https://github.com/Colorado-Startups/fusion-canyon/pull/46) |
| Cities & Census | Core: `Fort Collins`, `Loveland`, `Windsor`, `Greeley` (`387,699`) · `+6` nearby (`460,937`) | [`sources_2026-09-22.md`](https://github.com/Colorado-Startups/fusion-canyon/blob/main/02_substance/sources_2026-09-22.md) |
| Region Games (`#4 of 6`, `2026-12-14`) | `3` Startups · `1` Investor · `0` Events · `34` Resources (`38` score) · `2` Sponsors · `2` Mentors | [`cs-regions.json`](https://coloradostartups.org/data/cs-regions.json) via shared `region/` |
| Brand & Attribution | `"Build for fusion."` · `Brand v5.10.0` (Decision 147 Hero Agents) · Alpenglow (`#FF9B5A`/`#9A4901`) on Navy (`#001970`) · Joint Colorado Startups & Colorado Compute | [Connector](https://coloradostartups.org/get-involved/fusion-canyon-connector/) |
| Sources & Gates | `CSU ALEPH`, `ATLAS`, `DOE RISE`, `Marvel Fusion`, `PRPA Rawhide` · `voice_lint.py` (`0 FAIL, 0 WARN`) | [`#47`](https://github.com/Colorado-Startups/fusion-canyon/pull/47) |
| DNS & Security | DNSSEC **Active** (`DS 2371`, `ad` `RRSIG`, [`#40`](https://github.com/Colorado-Startups/fusion-canyon/issues/40) closed) · Null MX, SPF `-all`, DMARC `reject`, Null DKIM | Cloudflare Free zone |
| AI & MCP | [`/mcp`](https://fusioncanyon.co/mcp) (`11` tools), `api-catalog`, `server-card.json`, `ai-catalog.json`, `llms.txt` | [`site/src/worker.ts`](https://github.com/Colorado-Startups/fusion-canyon/blob/main/site/src/worker.ts) |

## 🧭 Work Routing

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#FFF2E8","primaryTextColor":"#001970","primaryBorderColor":"#001970","lineColor":"#001970","textColor":"#001970"}}}%%
flowchart LR
  F["Features & Improvements"] --> B["Project #8<br/>4 Next · 3 Ideas · 53 Done"]
  E["Bugs, Errors & Quick Fixes"] --> I["GitHub Issues<br/>6 Open (P1 to P3) · Closed"]
```

## 🎯 [Project Board #8](https://github.com/orgs/Colorado-Startups/projects/8) (Features & Improvements, Ordered)

| # | Priority | Lane | Card | Target |
| ---: | :---: | --- | --- | --- |
| `1` | `P1` | `Next` | Brand `v5.4.0` final asset pin | Upgrade `site/public/{art,media}/` from `v5.0.0-rc.3` |
| `2` | `P1` | `Next` | Sync events, startups & `/mcp` with Region Games | Live `#3 of 6` / `38` score parity across both hubs |
| `3` | `P2` | `Next` | Quality dashboard to `100%` | Consolidated reader token, baseline & remaining tab goals |
| `4` | `P2` | `Next` | Repo Tekton / Claude settings | Add repo `.claude/settings.json` credential deny rules |
| `5` | `P3` | `Ideas` | Automate `sync-cs-data.yml` PRs | Open automated sync PR on upstream `regions.json` diff |
| `6` | `P3` | `Ideas` | Greeley innovation sites | Add sourced UNC & Weld County sites to `/map/` + `/directory/` |
| `7` | `P3` | `Ideas` | Pin Marvel Fusion Fort Collins | Add street pin once publicly listed |
| `Done` | `Shipped` | `Done` | [`#59`](https://github.com/Colorado-Startups/fusion-canyon/pull/59), [`#49`](https://github.com/Colorado-Startups/fusion-canyon/pull/49), [`#47`](https://github.com/Colorado-Startups/fusion-canyon/pull/47), [`#46`](https://github.com/Colorado-Startups/fusion-canyon/pull/46), [`#43`](https://github.com/Colorado-Startups/fusion-canyon/pull/43), [`#42`](https://github.com/Colorado-Startups/fusion-canyon/pull/42) | Hero Agents rename (`brand@v5.10.0`, Decision 147, `fusion-canyon-site` redeployed from `website@94fa1658`, `2026-12-24`), `6`-region sync, visual docs cleanup, `98 sq mi` Greeley loop, Astro 7 launch, `sync-cs-data` |

## 🐛 [GitHub Issues](https://github.com/Colorado-Startups/fusion-canyon/issues) (Bugs, Errors & Quick Fixes, Ordered)

| # | Priority | Type | Issue | Fix |
| ---: | :---: | :---: | --- | --- |
| `1` | `P1` | `Bug` | [`#48`](https://github.com/Colorado-Startups/fusion-canyon/issues/48) | Resolve `3` moderate `css-what` Dependabot alerts (`#2`, `#3`, `#4`) |
| `2` | `P2` | `Task` | [`#34`](https://github.com/Colorado-Startups/fusion-canyon/issues/34) | Add `cooldown: default-days: 14` to `.github/dependabot.yml` |
| `3` | `P2` | `Task` | [`#35`](https://github.com/Colorado-Startups/fusion-canyon/issues/35) | Bump action & pack pins (`PR #31`, `quality/config.json`) to latest allowed |
| `4` | `P3` | `Bug` | [`#24`](https://github.com/Colorado-Startups/fusion-canyon/issues/24) | Replace `#000000` hillshade with light-only Navy `#001970` in `map/index.html` |
| `5` | `P3` | `Task` | [`#9`](https://github.com/Colorado-Startups/fusion-canyon/issues/9) | Add sourced corridor sites (Fort Collins, Loveland, Windsor, Greeley) to GeoJSON |
| `6` | `P3` | `Task` | [`#8`](https://github.com/Colorado-Startups/fusion-canyon/issues/8) | Re-verify Silicon Valley (`1,541,801`) & Photon Mountain (`969K`) 2020 Census baselines |
| `Done` | `Closed` | `History` | [Closed issues](https://github.com/Colorado-Startups/fusion-canyon/issues?q=is%3Aissue+is%3Aclosed) | `#45` sync, `#40` DNSSEC active, `#36` voice lint, `#26` Phoenix spec, `#25` Greeley, `#23` dark draft |
