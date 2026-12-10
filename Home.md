<img src="https://raw.githubusercontent.com/Colorado-Startups/brand/v5.0.0-rc.2/dist/crests/fusion-canyon-512.png" alt="Fusion Canyon crest: a phoenix" width="96">

# Fusion Canyon Wiki

```mermaid
flowchart LR
  SRC["02_substance + 00_project_system/<br/>site_spec.md"] --> ASTRO["Astro 7 static site<br/>13-site GeoJSON map"]
  CS["coloradostartups.org<br/>sync-cs-data check"] -.-> SRC
  ASTRO --> CF["Cloudflare Workers Builds<br/>+ /mcp + /media/*"]
  CF --> FC["fusioncanyon.co (Wave 4C)"]
  FC --> NET["#3 of 6 Colorado Startups Places"]
```

[![Fusion Canyon map](https://coloradostartups.org/maps/fusion-canyon.svg)](https://coloradostartups.org/regions/fusion-canyon/)

## 📊 KPIs & Rank (`#3 of 6`)

| Metric | Value | Source |
|---|---|---|
| Target Domain | `https://fusioncanyon.co` (Wave 4C Astro 7 + Worker deploy) | `site_spec.md` |
| Place Loop Cities | Fort Collins, Loveland, Windsor (`113 sq mi`, `1.19x` SV) | Brand `v5.0.0-rc.2` |
| Corridor | Laser fusion in Larimer and Weld counties (13-site GeoJSON) | `03_deliverables/map/` |
| Baseline 4-Way Tally | `2` Startups · `1` Investor · `0` Events · `34` Resources (`37` total) | `coloradostartups.org` |
| Tagline | Build for fusion. | `site_spec.md` |

## 🧭 Architecture & Anchors

| Component | Purpose |
|---|---|
| `00_project_system/site_spec.md` | Route contract (`/`, `/map/`, `/directory/`, `/fusion/`, `/sources/`, `/about/`, `/ai/`) |
| `02_substance/sources_2026-09-22.md` | Verified primary fusion & regional sources |
| `03_deliverables/fusion_canyon_vision.html` | Vision deliverable |
| `03_deliverables/map/` | 13-site GeoJSON corridor |
| `tools/voice_lint.py` + `.github/workflows/sync-cs-data.yml` | Voice gate & daily sync check (`#42` merged) |

## 🔒 DNS and Security Posture

| Control | State |
|---|---|
| Cost | `$0` Free Cloudflare zone (`www` 301, RUM off) |
| Mail lockdown | Null MX, SPF `-all`, strict DMARC, Null DKIM `*._domainkey` live |
| Registrar | `email_verified: true` |

## 🎯 Issues & Project Board (`#8`)

| Priority | Item | State |
|---|---|---|
| `In Progress` | `#41` | Wave 4C: Astro 7 + `/mcp` + 3 `.well-known` files + issue-handoff `sync-cs-data.yml` on `fusioncanyon.co` |
| `Next/P2` | `#40` | Confirm automatic DNSSEC active transition; Null DKIM live |
| `Done` | `#42` | Added `sync-cs-data.yml` (`49ba4fe`) |
| Board | [`Project #8`](https://github.com/orgs/Colorado-Startups/projects/8) | Complete history & backlog |
