# ⚡ Fusion Canyon Wiki

```mermaid
flowchart LR
  SRC["02_substance sources"] --> VIS["Vision page"]
  SRC --> MAP["13-site GeoJSON corridor map"]
  VIS --> GP["GitHub Pages"]
  MAP --> GP
  GP --> FC["fusioncanyon.co"]
  classDef source fill:#F5F3FF,stroke:#7C3AED,color:#4C1D95
  classDef build fill:#EFF6FF,stroke:#2563EB,color:#1E3A8A
  classDef live fill:#ECFDF5,stroke:#059669,color:#065F46
  class SRC source
  class VIS,MAP,GP build
  class FC live
```

## 📊 KPIs

| Fact | State |
| --- | --- |
| Geography | Fort Collins, Loveland, Windsor |
| Corridor | Laser fusion in Larimer and Weld counties |
| Tagline | Build for fusion. |
| Domain | `https://fusioncanyon.co` |

## 🧭 Architecture and Anchors

| Component | Purpose |
| --- | --- |
| `00_project_system/site_spec.md` | Site in build |
| `02_substance/sources_2026-09-22.md` | Sources |
| `03_deliverables/fusion_canyon_vision.html` | Vision deliverable |
| `03_deliverables/map/` | 13-site GeoJSON corridor |
| `tools/voice_lint.py` | Voice gate |
| `quality/` | Quality surface |

## 🔒 DNS and Security Posture

| Control | State |
| --- | --- |
| Cost | `$0` Free Cloudflare zone |
| Mail lockdown | Null MX, SPF `-all`, strict DMARC |
| Null DKIM | `*._domainkey` live |
| Redirect | `www` 301 |
| Registrar | `email_verified: true` |
| DNSSEC | `pending`; automatic DS transition |

## 🎯 Priority-Ordered Issues and Project Board

| Priority | Item | State |
| --- | --- | --- |
| `Next/P2` | `#40` | Confirm automatic DNSSEC active transition; Null DKIM already live |
| Site milestones | `3.1` to `5.6` | Site scaffold and map milestones |
| Project | `#8` | https://github.com/orgs/Colorado-Startups/projects/8 |

## 🔗 Quick Links

| Destination | Link |
| --- | --- |
| Repository | https://github.com/Colorado-Startups/fusion-canyon |
| Live domain | https://fusioncanyon.co |
