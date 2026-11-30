# Spec: G-Code Ecosystem Architecture

> How the nine repositories relate to each other, what data flows between
> them, and which layer each occupies.

---

## Status

Approved (v1.1.0 — 2026-11-30: sanctuary, specimen, panopticon join the
layer map; their per-project specs are in Phase 2)

---

## Scope

Defines the high-level architecture of the G-Code ecosystem: repository
roles, dependency topology, data flow, and the boundary between this
spec hub and the implementation repos.

Does **not** define individual project features — see the per-project
specs in Phase 2.

---

## Layered Architecture

```
Layer 4 — SKILL ORCHESTRATION
  skill-g-code          Claude Code skill router; global constraints
                        (bilingual, CLI-first, rational grounding)

Layer 3 — DOMAIN MODULES (peers, no inter-dependency)
  spiritual-g-code      Astrology, natal charts, transits, AI insights
  psychological-g-code  Chakra-Kabbalah correspondence, self-assessment
  physiological-g-code  DNA codon ↔ I Ching hexagram, analysis engine

Layer 3 — SIMULATION & EVIDENCE (2026 additions, same peer rule)
  sanctuary-g-code      Deterministic procedural worlds (seed+preset in,
                        reproducible environment out; WebGPU preview)
  specimen-g-code       Data preparation & assay pipeline (leakage-safe,
                        bit-reproducible specimens; upgrade diffs)

Layer 2 — DATA PIPELINE
  sync-g-code           Daily content generation via Gemini; artifact
                        archive for Obsidian_Library; cron-driven

Layer 1 — INFRASTRUCTURE
  program-g-code        CI/CD toolkit (lint, test, build, deploy, rollback)
  panopticon-g-code     Ecosystem monitoring & self-healing archive;
                        inner axis (self-reflection) + outer axis (health)

Layer 0 — SPECIFICATION
  spec-g-code           This repo — single source of truth
```

---

## Dependency Topology

| From | Depends on | Type |
|------|-----------|------|
| skill-g-code | All domain repos | Routing references (read-only) |
| sync-g-code | spiritual-g-code (brand context) | Conceptual, not code-level |
| specimen-g-code | sanctuary-g-code (world-group fixture format) | File-format contract, not code |
| panopticon-g-code | All family repos (health monitoring) | Read-only GitHub API |
| Domain repos | program-g-code (optional) | CI/CD pipeline adoption |
| All repos | spec-g-code | Spec compliance |
| spec-g-code | None | Standalone |

Key property: **domain modules are peers** (spiritual, psychological,
physiological, sanctuary, specimen). No domain module imports from
another. Inter-module awareness happens only through:

1. skill-g-code routing (`[Prefix]` tags)
2. spec-g-code contracts (shared API conventions, auth model)
3. file-format contracts (specimen reads sanctuary's population.toml;
   zero code-level dependency)

---

## Data Flow

### Daily Cycle (sync-g-code)

```
GitHub Actions (cron)
  → main.py calls Gemini
  → generates bilingual content (quote + guidance)
  → archives as artifact → Obsidian_Library ingests (pull model)
```

### Daily Monitoring Cycle (panopticon-g-code)

```
GitHub Actions (cron 01:23 UTC)
  → outer.monitor.checker --all --save   (14 repos' health)
  → outer.alerts.alerter --check         (opens issues on anomalies)
  → archive commits health data back     (self-healing: defeats the
                                          60-day scheduled-workflow
                                          deactivation policy)
```

### Skill Routing Cycle (skill-g-code)

```
User sends `[Spiritual] calculate natal chart`
  → Claude Code reads skill-g-code/SKILL.md
  → Routes to spiritual-g-code/SKILL.md
  → Agent inherits domain-specific constraints
  → Executes task using that module's tools/references
```

---

## Repository Roles

| Role | Repository | What it provides |
|------|-----------|-----------------|
| Spec hub | spec-g-code | Functional requirements, interface contracts |
| Skill router | skill-g-code | Claude Code routing, global constraints |
| Infrastructure | program-g-code | CI/CD scripts, pipeline templates |
| Infrastructure | panopticon-g-code | Ecosystem health monitoring, daily archive |
| Data pipeline | sync-g-code | Gemini content generation, artifact archive |
| Domain: spiritual | spiritual-g-code | Django dashboard, astrology engine |
| Domain: psychological | psychological-g-code | Chakra-Kabbalah data, assessment |
| Domain: physiological | physiological-g-code | DNA-I Ching platform, analysis |
| Domain: sanctuary | sanctuary-g-code | Procedural world generator (v0.4.0) |
| Domain: specimen | specimen-g-code | Data evidence pipeline (v0.6.0) |

---

## Constraints

1. **No cross-domain imports** — domain repos must not import each other's code
2. **File-format contracts over code dependencies** — specimen consumes
   sanctuary's output by reading its files, never by importing its code
3. **Spec-first** — breaking changes require a spec update before implementation
4. **Bilingual output** — every user-facing output in EN + 繁體中文 (see `bilingual-output.md`)
5. **CLI-first** — all tools must run headless in terminal/cron environments

---

## References

- [skill-g-code](https://github.com/Galen-Chu/skill-g-code) — master SKILL.md
- [program-g-code](https://github.com/Galen-Chu/program-g-code) — CI/CD toolkit
- [panopticon-g-code](https://github.com/Galen-Chu/panopticon-g-code) — ecosystem monitor
- [sync-g-code](https://github.com/Galen-Chu/sync-g-code) — daily navigator
- [spiritual-g-code](https://github.com/Galen-Chu/spiritual-g-code) — Django platform
- [psychological-g-code](https://github.com/Galen-Chu/psychological-g-code) — correspondence system
- [physiological-g-code](https://github.com/Galen-Chu/physiological-g-code) — genetics platform
- [sanctuary-g-code](https://github.com/Galen-Chu/sanctuary-g-code) — world generator
- [specimen-g-code](https://github.com/Galen-Chu/specimen-g-code) — data evidence pipeline
