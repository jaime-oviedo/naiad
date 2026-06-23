# Decision Log (ADR index)

Architecture/Decision Records for Naiad. New ADRs go in `00-meta/adr/` using [[adr-template]]. Significant decisions made during planning are logged below; promote any to a full ADR when they need depth.

| # | Decision | Date | Rationale (short) |
|---|----------|------|-------------------|
| D1 | **Project name = Naiad** | 2026-06-23 | Greek freshwater nymph; short, ownable, not aquaponics-narrow; spans repo/vault/channel. |
| D2 | **Sim-first sequencing** | 2026-06-23 | Demonstrates the Omniverse design-then-build method; lets software run with zero biological risk. |
| D3 | **Tiered hardware** — Pi 5 edge (open) + cloud/workstation AI; Jetson optional later | 2026-06-23 | Reproducibility for followers; sensor I/O needs are trivial; keep AI heavy-lift off the edge. |
| D4 | **Omniverse via AWS G-instance** (g5/g6) with **mandatory auto-shutdown** | 2026-06-23 | No GPU capex; pay-per-use; avoid runaway bills. |
| D5 | **Species = rainbow trout** (tilapia rejected) | 2026-06-23 | SERNAPESCA excludes tilapia (exotic) + climate-unsuitable. Trout: legal, Chilean-iconic, cold-adapted. Summer cooling becomes the dominant challenge. |
| D6 | **Greenhouse required, twinned from the start** | 2026-06-23 | Buffers frost/heat; thermal twin is rich Physical-AI content; couples with rig twin. |
| D7 | **Monorepo, Obsidian vault at root** | 2026-06-23 | Docs-first project; one window reaches everything via `[[wikilinks]]`. |
| D8 | **Frontmatter → Dataview dashboards** | 2026-06-23 | PM tracker / cert map / cost ledger auto-generated, not hand-maintained. |
| D9 | **Heavy media → S3, not git** | 2026-06-23 | CodeCommit size limits + cost. |
| D10 | **CodeCommit private origin → mirror to public GitHub for release** | 2026-06-23 | CodeCommit has no community surface; v1.0 needs public PRs/discoverability. |
| D11 | **Weekends-only, no deadline; ~12–18 mo seasonal arc** | 2026-06-23 | Hobby pace aligned with the trout two-season story (must live a full year). |
| D12 | **Pro path takes precedence over wide audience** | 2026-06-23 | Project is primarily a Physical-AI portfolio + cert-study vehicle. |

## Open decisions
- **OD1 — CodeCommit account:** host Naiad's origin in the existing Osweng `infra-core` account, or a separate personal AWS account? (Separation vs. CodeCommit being closed to new customers.) → see chat; pending.
- **OD2 — Summer cooling strategy:** evaporative vs. groundwater vs. night-purge (vs. combination). → [[06-greenhouse-build]].
- **OD3 — DO probe model:** which optical probe. → [[09-sensors-cloud-backbone]].
