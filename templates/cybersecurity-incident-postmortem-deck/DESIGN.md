---
name: "Cybersecurity Incident Postmortem Deck"
colors:
  sec_obsidian: "#090B10"
  panel_slate: "#111620"
  grid_border: "#1F2937"
  text_bright: "#F8FAFC"
  sev_crimson: "#EF4444"
  warn_amber: "#F59E0B"
  safe_emerald: "#10B981"
typography:
  slide_titles_cover_display_severity_headers: { family: "Space Grotesk", weights: [600, 700] }
  executive_prose_blameless_analysis_speaker_notes: { family: "Inter", weights: [400, 500, 600] }
  slide_indices_01_10_t_xxm_stamps_http_codes_slas: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Crisp centered 16:9 presentation stage fitting 1440x900 desktop cleanly with zero vertical clipping, fluid vertical slide stack on 390x844 mobile, and @media print landscape one-slide-per-page PDF export."
radius: "4px precision terminal corners on topology blocks and log tables, 8px on floating presenter HUD."
---

# Cybersecurity Incident Postmortem Deck — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **sec-obsidian** `#090B10` — Deep forensic dark slide canvas
- **panel-slate** `#111620` — Elevated telemetry cards, topology chamber & HUD
- **grid-border** `#1F2937` — 1px precision terminal grid lines
- **text-bright** `#F8FAFC` — Primary display headlines & exact timestamps
- **sev-crimson** `#EF4444` — Degraded node highlight & error-rate spike trace
- **warn-amber** `#F59E0B` — Detection threshold, containment marker & progress hairline
- **safe-emerald** `#10B981` — Verified healthy services, zero-exfil badge & completed fixes

## Typography
- **Slide titles, cover display & severity headers** — Space Grotesk (OFL), weights 600/700. Self-host the font files.
- **Executive prose, blameless analysis & speaker notes** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Slide indices (01 / 10), T+XXm stamps, HTTP codes & SLAs** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Spacing & shape
- Spacing: Crisp centered 16:9 presentation stage fitting 1440x900 desktop cleanly with zero vertical clipping, fluid vertical slide stack on 390x844 mobile, and @media print landscape one-slide-per-page PDF export.
- Radius: 4px precision terminal corners on topology blocks and log tables, 8px on floating presenter HUD.

## Motion
- Crisp 260ms slide transitions respecting prefers-reduced-motion
- Smooth SVG node-status color & link-flow highlights when scrubbing incident phases T+00m -> T+47m on Slide 04

## Imagery
100% crisp code-drawn security engineering diagrams: interactive SVG microservice blast-radius graph, live error-rate / MTTD-MTTR SVG recovery curve, clean cryptographic token validation flow, and structured remediation matrix. Zero external photos.

## Tone
Blameless, crisp, forensic, transparent, and calm—exact timestamps (`T+00m`), zero hand-waving, and disciplined visual hierarchy.

---
— Prompt by VibeFather · https://vibefather.ai/t/cybersecurity-incident-postmortem-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
