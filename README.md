# Naiad

> An AI-enhanced aquaponics journey — a freshwater **rainbow-trout** system in Colina, Chile, built **sim-first** as an integrated **digital twin**, processed on **AWS**, and documented openly (YouTube → TikTok → blog/book).

Naiad is a *high-level professional endeavor* anyone may follow — but it is **not dumbed down**. Accessibility comes from **integration, not simplification**: we reuse prebuilt tech (NVIDIA NIMs/Modulus, AWS managed services, pretrained models) so a follower can reach professional-grade results without first acquiring professional-grade expertise.

This repo is an **Obsidian vault at its root**. Open the folder as a vault. Docs are the primary artifact; code/sim/hardware are supporting folders (exclude them from the Obsidian index under *Settings → Files & Links → Excluded files*).

## Guiding principles
1. **Sim-first** — design and simulate the twin before building the physical rig.
2. **Reuse-first** — assemble, don't invent; integration is the democratizing lever.
3. **Open-core** — the math/ODE model and core run anywhere; the NVIDIA RTX/Omniverse stack is the aspirational "pro" layer.
4. **Pro path takes precedence** — where accessible vs professionally-enriching conflict, depth wins.
5. **Honesty** — real costs (running ledger), real failures (model-vs-reality), real regulatory limits.
6. **Fish safety is deterministic** — the AI is *advisory*; the control loop fails safe regardless.

See [[principles]] for the full statements, [[charter]] for scope, and [[objectives]] for the measurable targets the finale is scored against.

## Layout
| Folder | Holds |
|---|---|
| `00-meta/` | Charter, objectives, principles, decision log (ADRs), risk register, cost ledger — **the PM spine** |
| `chapters/` | One frontmatter-tagged note per chapter (01–15) |
| `knowledge/` | Study notes: aquaponics, physics, NVIDIA, AWS, certs |
| `dashboards/` | Dataview dashboards generated from chapter frontmatter |
| `templates/` | Chapter + ADR templates |
| `code/` | `infra/` (CDK-TS), `firmware/`, `models/` (ODE/ML), `app/` (mission control) |
| `sim/omniverse/` | USD scenes (keep large assets out — see below) |
| `hardware/` | `bom/`, `cad/` (STLs) |
| `media/` | **gitignored** — large video/footage lives in S3, not git |

## Conventions
- **Heavy binaries (video, large USD) → S3**, never git (CodeCommit size limits + cost). Keep a manifest/pointer in-repo.
- **Git workflow (solo):** `main` + short-lived per-chapter branches; **tag each chapter as it ships** (`ch05-greenhouse-build` … `v1.0` at the finale). Tags = episode milestones.
- **Origin:** GitHub — [`jaime-oviedo/naiad`](https://github.com/jaime-oviedo/naiad), public from day one (CodeCommit skipped for clean separation from work accounts).

## Obsidian setup
Open this folder as an Obsidian vault. Community plugins used (declared in `.obsidian/community-plugins.json`; the plugin **code** is gitignored — install via *Settings → Community plugins → Browse*):
- **Dataview** — powers the `dashboards/`
- **Templater** — chapter / ADR templates
- **obsidian-git** — frictionless vault commits
- **Kanban** — markdown-backed PM board
- **Excalidraw** — architecture / twin diagrams

Then add `code`, `sim`, `hardware`, `media` under *Settings → Files & Links → Excluded files* to keep the vault docs-focused.

## Status
See [[status-board]] for live progress (Dataview). Today the project is in **winter-2026 desk season** — design & sim chapters.
