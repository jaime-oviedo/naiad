# Principles

The non-negotiable stances that govern every decision in Naiad.

## 1. Sim-first
Design and simulate the twin **before** building the physical rig — the way a company uses Omniverse to design a factory before pouring concrete. The model starts as a *hypothesis* (literature values) and is *calibrated* by reality (sensors). The **model-vs-reality gap is the story**, not a failure to hide.

## 2. Reuse-first (assemble, don't invent)
Our differentiation is the **integration**, not reinventing primitives. Prefer prebuilt/managed tech that replaces deep expertise — NVIDIA NIMs, Modulus/PhysicsNeMo, TAO, Amazon Chronos, AWS managed services, Claude as copilot/RAG. **Reuse the implementation, not the understanding** — use the library, but explain the concept on camera.

## 3. Accessibility through integration, NOT simplification
Naiad is a high-level professional endeavor anyone may *attempt* to follow. We never under-engineer or dumb things down. Reuse is the **democratizing lever**: it lowers the barrier to entry without lowering the rigor.

## 4. Open-core, tiered
- **Open core (runs anywhere):** the ODE/physics model, open pretrained weights — forkable by anyone on a CPU/Pi.
- **Pro layer (aspirational):** NVIDIA RTX/Omniverse, NIMs, Jetson edge — for those with the hardware, and for the best visuals.
- Omniverse can be rented on an **AWS G-instance** (g5/A10G or g6/L4) — but it **must** have auto-shutdown to avoid runaway bills.

## 5. Pro path takes precedence
This is primarily a **Physical AI portfolio + cert-study vehicle**. Where "most accessible" conflicts with "most professionally enriching," **depth wins**; the accessible tier is a secondary on-ramp.

## 6. Honesty
Real **costs** (running ledger every chapter), real **failures** (the calibration gap), real **regulatory limits** (e.g. SERNAPESCA rules out tilapia). The internet won't warn followers about these; we will.

## 7. Fish safety is deterministic
The AI is **advisory only**. The control loop fails safe (aerator/heater/pump defaults) regardless of what any model says. AI never sits in the kill-loop — especially early.
