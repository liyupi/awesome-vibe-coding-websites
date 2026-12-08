---
name: "Postgres Migration Lock Analyzer"
colors:
  crisp_ledger_alabaster: "#F8FAFC"
  pure_console_white: "#FFFFFF"
  deep_slate_ink: "#0F172A"
  lock_danger_crimson: "#DC2626"
  safe_concurrent_emerald: "#059669"
  caution_amber: "#D97706"
typography:
  swiss_engineering_headings_badges_risk_explanations_labels: { family: "Inter", weights: [400, 500, 600, 700] }
  sql_statements_lock_modes_qps_blast_radius_ms_durations: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Crisp 12-column Swiss systems console fitting SQL editor + risk findings + lock timeline cleanly at 1440x900 desktop; tabbed vertical layout at 390x844 mobile."
radius: "Precision 6px containers and 4px lock-mode pills."
---

# Postgres Migration Lock Analyzer — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **Crisp Ledger Alabaster** `#F8FAFC` — Primary daylight Swiss workspace background
- **Pure Console White** `#FFFFFF` — SQL editor, lock matrix, timeline SVG, and safe rewrite panels
- **Deep Slate Ink** `#0F172A` — Primary monospace SQL ink, headings, and borders
- **Lock-Danger Crimson** `#DC2626` — ACCESS EXCLUSIVE lock hazards, blocked app traffic bars, and outage risk
- **Safe-Concurrent Emerald** `#059669` — SHARE UPDATE EXCLUSIVE safe operations and verified zero-downtime rewrites
- **Caution Amber** `#D97706` — SHARE lock warnings (writes blocked) and missing lock_timeout alerts

## Typography
- **Swiss engineering headings, badges, risk explanations & labels** — Inter (OFL), weights 400/500/600/700. Self-host the font files.
- **SQL statements, lock modes, QPS blast radius, ms durations** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Spacing & shape
- Spacing: Crisp 12-column Swiss systems console fitting SQL editor + risk findings + lock timeline cleanly at 1440x900 desktop; tabbed vertical layout at 390x844 mobile.
- Radius: Precision 6px containers and 4px lock-mode pills.

## Motion
- Interactive animated playhead sweeping across the Lock-Queue Contention Timeline SVG showing incoming SELECT/INSERT/UPDATE requests queuing behind a waiting ACCESS EXCLUSIVE DDL statement
- Instant diff transition between Unsafe SQL and Generated Expand-and-Contract Safe SQL

## Imagery
Pure Swiss technical vector graphics: Postgres Lock Compatibility Matrix, Interactive Lock-Queue Contention Timeline SVG, and Blast-Radius Gauges.

## Tone
Authoritative Swiss systems-engineering clarity — crisp alabaster canvas, surgical crimson/emerald risk semantics, monospace SQL precision, and zero dark-neon fluff.

---
— Prompt by VibeFather · https://vibefather.ai/t/postgres-migration-lock-analyzer · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
