<div align="center">
  <img src="./assets/banner.svg" alt="Sigil Product OS Banner" width="100%" />
</div>

# Sigil Product OS

> **Liquid AI Product Delivery Methodology** for AI Product Managers, AI Delivery Leads, and one-person product teams — designed to wrap and feed **`hola-ai`** (XP + TDD) without overlapping it.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)

## Why Sigil Product OS?

AI coding assistants solved *typing speed*, not **product judgment**. Most AI-built projects fail because they jump straight into unstructured *vibe coding* without validating demand, bounding scope, or defining what "done in production" means.

**Sigil Product OS** separates **Product & Delivery Governance** from **Engineering Execution**:
- **Sigil Product OS** governs the *why, who, appetite, risk, demo, and outcome*.
- **`hola-ai`** (`backlog` → `story` → `pair`) governs the *how* of writing tested, maintainable code with human control.

---

## The 5 Liquid Pulses

```mermaid
flowchart LR
  P1["Pulso 1: Signal & Sell<br/>Pain, market & validation"] --> P2["Pulso 2: Shape & Bet<br/>Fixed appetite, PRD & Pre-Mortem"]
  P2 --> P3["Pulso 3: Build (hola-ai)<br/>backlog → story (G/W/T) → TDD pair"]
  P3 --> P4["Pulso 4: Ship & Demo<br/>Live verification & value demo"]
  P4 --> P5["Pulso 5: Measure & Loop<br/>Scale, Iterate or Cut"]
  P5 -.-> P2
```

### Two Speed Lanes
- **Lane A — Demo / Experiment (4 hours – 3 days):** Lightweight 5-line Signal Brief, 1-page Bet Pitch, `hola-ai` vertical slices, and live verification.
- **Lane B — Product / B2B Client (1 – 3 weeks per bet):** Full discovery, business model, outcome roadmap, pre-mortem & red-team risk check, `hola-ai` delivery, and measured impact.

---

## Repository Structure

```text
sigil-product-os/
├── SKILL.md                   # Ready-to-use Agent Skill (Claude Code, Antigravity, Codex, Cursor)
├── templates/
│   ├── SIGNAL-BRIEF.md        # Pulse 1 lightweight validation template
│   └── BET-PITCH.md           # Pulse 2 fixed-appetite bet + Pre-Mortem template
└── LICENSE
```

---

## Ecosystem Credits (Zero Overlap)

Sigil Product OS orchestrates — and gives full credit to — open methodologies in the agentic ecosystem:
- **Engineering Discipline (Pulse 3):** [`nschurmann/hola-ai`](https://github.com/nschurmann/hola-ai) (`backlog`, `story`, `pair`).
- **Product Management Skills (Pulses 1–2):** [`phuryn/pm-skills`](https://github.com/phuryn/pm-skills) (`create-prd`, `pre-mortem`, `outcome-roadmap`, `prioritization-frameworks`, `strategy-red-team`, `business-model`, `competitor-analysis`).
- **PM Ideation Layer (Pulses 1–2):** [`bmad-code-org/BMAD-METHOD`](https://github.com/bmad-code-org/BMAD-METHOD) (`bmad-agent-pm`, `bmad-brainstorming` — excluding `bmad-build` to avoid overlapping `hola-ai`).

---

## Author

Created by **Felipe Londoño Humar** — AI Product Manager & AI Product Delivery Lead ([LinkedIn](https://www.linkedin.com/in/felipe-londo%C3%B1o-humar/) · [Sigil Labs](https://www.sigillabs.agency)).
