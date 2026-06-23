# Risk Register

*PM artifact, owned across the project; the centerpiece of [[10-automation-failsafes]]. L = Likelihood, I = Impact (1–5).*

| # | Risk | L | I | Mitigation | Status |
|---|------|---|---|------------|--------|
| R1 | **Summer heat kills trout** (water >21–24 °C) | 4 | 5 | Greenhouse cooling (shade/vent/evap), thermal-mass heat-sink, night-purge; predictive early-warning; DO monitoring | Open — primary design driver |
| R2 | **DO crash** (warm water + high trout demand) | 4 | 5 | Optical DO probe (non-negotiable), redundant aeration, fail-safe aerator on power loss | Open |
| R3 | **Winter nitrification stall** (<10 °C) → ammonia creep | 3 | 4 | Keep water ≥~10 °C and/or reduce winter feeding; monitor NH₃/NO₂ | Open |
| R4 | **Regulatory** — species/keeping non-compliance | 2 | 5 | Tilapia already excluded (SERNAPESCA); verify small-scale trout permits before stocking | Mitigating |
| R5 | **Project stalls** (no deadline + hobby) | 3 | 3 | Per-chapter definition-of-done; tag-per-chapter heartbeat; light non-binding rhythm | Open |
| R6 | **Scope creep** (solar, multi-tank, etc.) | 4 | 2 | Hard out-of-scope list in [[charter]]; defer to season 2 | Mitigating |
| R7 | **AWS GPU bill runaway** (G-instance left on) | 3 | 3 | Mandatory auto-shutdown + budget alarm | Mitigating |
| R8 | **3D-print toxicity** (PLA/uncured resin in water) | 2 | 4 | PETG for wet parts; never uncured resin near fish water; raise in print chapter | Mitigating |
| R9 | **Cycling failure** (system won't establish bacteria) | 2 | 4 | Cycle in warming spring water; seed media; patient monitoring | Open |
| R10 | **Power outage** harms fish (no aeration/circulation) | 3 | 5 | Battery/UPS on aerator, fail-safe defaults, alerting | Open |
| R11 | **Sensor drift** (pH/DO) → bad twin calibration | 3 | 3 | Scheduled calibration; cross-check with manual test kits / CV strip reader | Open |
