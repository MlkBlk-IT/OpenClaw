> ⚠️ **Note:** The rest of this repository (code, comments, scripts, docs, commits, issues) is written in **French**. Only this README is in English.

<div align="center">

<p align="center"><img src="https://raw.githubusercontent.com/MlkBlk-IT/MlkBlk-IT/main/assets/mlkblk-banner-v5.svg" width="100%" alt="OpenClaw — Malik Belkacemi · MLKBLK-IT" /></p>

<img src="https://img.shields.io/badge/LAB-ea4335?style=for-the-badge&labelColor=0b1f4d" /> <img src="https://img.shields.io/badge/LM%20Studio-ea4335?style=for-the-badge&labelColor=0b1f4d" /> <img src="https://img.shields.io/badge/Agentic%20AI-4285f4?style=for-the-badge&labelColor=0b1f4d" /> <img src="https://img.shields.io/badge/Methodology%20%2B%20Docs-ea4335?style=for-the-badge&labelColor=0b1f4d" />

</div>

> **Part of the [MLKBLK-IT ecosystem](https://github.com/MlkBlk-IT)** — local-first AI infrastructure,
> CPU-only, documented honestly.
>
> **Stack:** [IcyLoom](https://github.com/MlkBlk-IT/icy-loom) (MCP tool gateway) ·
> [Osiris](https://github.com/MlkBlk-IT/osiris) (context engine) ·
> [KYRX](https://github.com/MlkBlk-IT/kyrx) (agent-fleet coordination) ·
> [IcyCache](https://github.com/MlkBlk-IT/icycache) (LLM gateway + cache) ·
> [Loom](https://github.com/MlkBlk-IT/mcp-loom-mcp) (portable context server)


> **This repository is a LAB.** It documents an architecture methodology and
> what a full reset costs. It is **not** a server, **not** an MCP server and
> **not** a product you install. There is nothing to run here.

## At a glance

| | |
|---|---|
| **What it is** | A **lab** — an architecture methodology, and what a full reset costs. |
| **What it is not** | Not a server, not an MCP server, not a product you install. **There is nothing to run here.** |
| **Focus** | LM Studio · local models · agentic AI · methodology + docs |

## What's new — 2026-12-02 — Unified visuals & portfolio sync

| Tag | Change | Evidence |
|---|---|---|
| 🎨 ecosystem | Unified profile-hosted MLKBLK banner v5 + MLKBLK-IT ecosystem cross-link | commits `4146683`, `9db189d` (2026-11-30) |
| 🔄 sync | Portfolio-wide timestamp & status synchronization across all MLKBLK-IT repos | 2026-12-02 |

## What's new — 2026-11-28 — Repository hygiene & unified visuals

| Tag | Change | Evidence |
|---|---|---|
| 🔐 security | Full-history secret scan | gitleaks 8.30.1 · all branches · 0 findings |
| 🧹 privacy | Git history sanitised: author identity → GitHub noreply; local network details redacted | verified on a fresh clone: 0 occurrences |
| 🛡️ hardening | GitHub secret scanning + push protection enabled | repository settings |
| 🎨 visuals | Unified MLKBLK banner v5 (same design system as the profile) | `docs/mlkblk-banner-v5.svg` |
| ⚠️ note | Commit SHAs changed with the history rewrite — re-clone, or `git fetch && git reset --hard origin/<branch>` | — |

## What it is

A **research lab** on hybrid local (LM Studio) + cloud AI architectures. The
subject is the architecture itself: how it is specified, how it is hardened, and
what happens when it is built without contracts.

Two complete iterations are documented:

- **V1 — the accumulation**: a 7-layer hybrid stack, 14 troubleshooting reports,
  15 stacked fallbacks, and a "works on my machine" sequence that became
  unmaintainable.
- **V2 — the reset**: clean slate, machine contracts written before code, strict
  MAIN (system) / LOCAL (LM Studio) separation, a 10-phase runbook and a
  hardening pass.

## Quickstart

There is nothing to install. Read it in this order:

1. [`Rapport_Consolide_OpenClaw.md`](Rapport_Consolide_OpenClaw.md) — the consolidated report (French).
2. [`V2/OpenClaw_AI_Machine_Language_Architecture_Contract.md`](V2/OpenClaw_AI_Machine_Language_Architecture_Contract.md) — the machine contract written before any code.
3. [`V2/OpenClaw_Hardening_Structurel.md`](V2/OpenClaw_Hardening_Structurel.md) — the structural hardening.
4. [`V2/OpenClaw_Reset_V2_Professional_Action_Plan.md`](V2/OpenClaw_Reset_V2_Professional_Action_Plan.md) — the runbook.

## Structure

```
├── V1/
│   └── Document Project/     # 14 reports (architecture, deployment, diagnostics)
├── V2/
│   ├── OpenClaw_AI_Machine_Language_Architecture_Contract.md
│   ├── OpenClaw_Reset_V2_Professional_Action_Plan.md
│   ├── OpenClaw_Hardening_Structurel.md
│   └── OpenClaw_V2_Session1_Journal_et_Plan.md
└── Rapport_Consolide_OpenClaw.md
```

## What this lab demonstrates

1. **Technical-debt awareness** — identifying and recording the failure rather than patching forever
2. **Methodology** — contracts before code, separation of concerns
3. **Rigorous documentation** — every decision traced, every failure analyzed

## Status

| Item | State |
|---|---|
| Nature | **LAB / research documentation** — no runnable product, no server |
| V1 | Closed — the technical debt is documented and kept as reference |
| V2 | Contract + hardening + runbook written; the implementation is a separate, later effort |
| MCP | **Not applicable** — this repository contains no MCP server |
| Language | French for the content, English for this README |

## Author

Malik — IT Support student (DEP), self-taught
Project: August 2026


## Ownership and license

[Project origin and evidence](PROJECT-ORIGIN.md) · [License](LICENSE)

---

<p align="center">Part of the <a href="https://github.com/MlkBlk-IT">MLKBLK-IT ecosystem</a> — local-first AI infrastructure.</p>

**⚡ Built on CPU. Proven on disk. ⚡**

</div>


---

<div align="center">

<sub>Original project and documentation by <strong>Malik Belkacemi · MLKBLK-IT</strong> · © 2026</sub>

</div>
