---
name: "Zero Trust API Gateway Security SaaS"
rounded: "full"
colors:
  armor_obsidian: "#05070B"
  tactical_slate: "#0B0F17"
  bunker_recessed: "#121824"
  structural_grid: "#1D2736"
  active_reticle: "#2D3D54"
  defense_emerald: "#10E896"
  crimson_threat: "#FF3B5C"
  tactical_amber: "#F5A623"
  frost_white: "#F1F5F9"
  steel_gray: "#94A3B8"
typography:
  tactical_display_section_headings: { family: "Chakra Petch", weights: [500, 600, 700] }
  technical_body_interface_copy: { family: "Inter", weights: [400, 500, 600] }
  packet_traces_policy_dsl_telemetry: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "1440px max-width architectural container with 24px desktop horizontal padding (16px mobile), crisp 1px tactical hairline separators with subtle 8px L-shaped corner reticles on flagship consoles, 84px–108px vertical section cadence on desktop (56px mobile), and 16px–24px internal console padding."
radius: "Angular tactical precision: 2px–4px crisp corners and subtle 45-degree clipped chamfer accents on primary console containers and CTA buttons; pill badges reserved exclusively for compact HTTP verdict and status chips."
---

# Zero Trust API Gateway Security SaaS — Design System

## Overview
A flagship high-conversion cybersecurity SaaS landing page for [BRAND], an edge zero-trust API gateway and real-time bot mitigation shield. Features a tactical dark HUD aesthetic with Defense Emerald and Crimson Threat telemetry, an interactive above-the-fold live Threat-Inspection Console where visitors toggle rate-limit, WAF, bot-fingerprint, and JSON schema validation rules to block simulated attack waves on an HTML5 Canvas shield, an interactive 4-layer edge enforcement pipeline, a live Payload Fuzz & Attack Replay Sandbox, a tabbed Policy DSL & CLI workbench, volume-scaled enterprise tiers, and a slide-over deployment drawer.

- Audience: CISOs, application security architects, platform engineering leads, and fintech/SaaS CTOs hardening public and partner APIs against automated abuse and schema exploits.
- Tone: Authoritative, tactical, precise, zero-hype; reads like a systems security briefing paired with an interactive defense cockpit.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Armor Obsidian** `#05070B` — Primary full-page tactical canvas
- **Tactical Slate** `#0B0F17` — Elevated HUD console frames, bento tiles, and modals
- **Bunker Recessed** `#121824` — Live verdict feed wells, code editors, and toggle tracks
- **Structural Grid** `#1D2736` — 1px chamfered panel hairlines and reticle dividers
- **Active Reticle** `#2D3D54` — Hovered panel borders and active HUD corner brackets
- **Defense Emerald** `#10E896` — Primary CTA, verified request pulses, active shield barrier, and PASS verdicts
- **Crimson Threat** `#FF3B5C` — Simulated attack vectors, WAF block badges, and active threat spikes in the hero console
- **Tactical Amber** `#F5A623` — Rate-limit throttling warnings, behavioral challenges, and breached-rule alerts
- **Frost White** `#F1F5F9` — Display headings and crisp tabular numeric metrics
- **Steel Gray** `#94A3B8` — Technical body copy and secondary labels (WCAG AA contrast)

## Typography
- **Tactical Display & Section Headings** — Chakra Petch (OFL), weights 500/600/700. Self-host the font files.
- **Technical Body & Interface Copy** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Packet Traces, Policy DSL & Telemetry** — IBM Plex Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: 1440px max-width architectural container with 24px desktop horizontal padding (16px mobile), crisp 1px tactical hairline separators with subtle 8px L-shaped corner reticles on flagship consoles, 84px–108px vertical section cadence on desktop (56px mobile), and 16px–24px internal console padding.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-drawn visual craft: real-time HTML5 Canvas 2D packet shield & threat deflection visualizer, precision inline SVG zero-trust pipeline schematics, tactical corner reticle frames, SVG rule telemetry histograms, and crisp Lucide icons. Zero external image requests, zero vendor logos, zero stock photos.

## Shapes
- Border radius: Angular tactical precision: 2px–4px crisp corners and subtle 45-degree clipped chamfer accents on primary console containers and CTA buttons; pill badges reserved exclusively for compact HTTP verdict and status chips. (token: `full`)

## Components
- Sticky Tactical HUD Navigation Bar (Fixed 68px translucent Armor Obsidian header (rgba(5,7,11,0.88) + backdrop-blur-md) with 1px #1D2736 bottom border across max-w-[1440px] container.)
- Hero & Interactive Live Threat-Inspection Console (12-column tactical split above the fold at 1440x900 (5 cols left headline/CTAs/KPIs, 7 cols right interactive Threat-Inspection Console) over a subtle dark coordinate grid with restrained Emerald and Crimson telemetry ambience. Stacks cleanly to single-column with zero horizontal overflow at 390x844.)
- Four-Layer Zero-Trust Enforcement Pipeline (Full-width precision schematic module inside #0B0F17 frame: 4 clickable stage tabs across top (wrapping cleanly to 2x2 grid on mobile), split below into 7-column animated SVG pipeline architecture diagram and 5-column active stage telemetry & latency breakdown panel.)
- Interactive Payload Fuzz & Attack Replay Sandbox (12-column interactive lab split (5 cols preset selector + request payload editor, 7 cols live 4-gate evaluation trace + verdict inspector) with bounded scrollable monospace code wells preventing mobile overflow.)
- Tactical Defense Capability Bento Grid (12-column precision hairline bento grid (3-column symmetrical or 7/5 + 4/4/4 asymmetric layout on desktop, 1-column stack on mobile) framed in #0B0F17 with #1D2736 borders.)
- Declarative Policy DSL & CLI Deployment Workbench (12-column developer split (4 cols workflow callouts, 8 cols tabbed code console + collapsible dry-run output well) with IBM Plex Mono syntax highlighting.)

## Do's and Don'ts
- Don't: Never mention any real cybersecurity, WAF, CDN, or API gateway vendor names, trademarks, or real customer companies; strictly use the fictional [BRAND] and fictional client names.
- Don't: Never display calendar dates, years, copyright years, or dated CVE/changelog timestamps anywhere on the frontend UI.
- Don't: Never make external network requests: no Google Fonts, no external CDNs, no stock photo URLs, and no backend API calls.
- Don't: Never mention VibeFather (except optional [CREDIT]) or any third-party template marketplace or competitor anywhere in copy, comments, or metadata.
- Don't: Never generate source maps (build.sourcemap: false) or ship files outside dist/.
- Don't: Never hide sections with clip-path or opacity:0 gated solely on IntersectionObserver; keep all sections visible by default and honor prefers-reduced-motion.
- Don't: Never allow horizontal overflow at 1440x900 desktop or 390x844 mobile; keep code blocks, verdict tables, and interactive HUD controls strictly bounded.

## Motion
- Hero HTML5 Canvas streams live legitimate Emerald (#10E896) and malicious Crimson (#FF3B5C) packets toward a hexagonal zero-trust perimeter barrier at 60fps, deflecting blocked packets with crisp radial sparks and immediately letting packets through when the visitor toggles off the corresponding protection rule.
- 4-layer enforcement pipeline and Attack Replay Sandbox execute a smooth 260ms sequential stage highlight sweep showing exact microsecond inspection cost per gate before locking onto the HTTP verdict.
- Pricing traffic volume slider and policy tabs update tabular figures and comparison indicators with 200ms ease-out transitions.
- Every element renders visible by default without clip-path reveal traps, and prefers-reduced-motion holds a crisp static shield state while keeping all interactive toggles and attack replays fully functional.

## Imagery
100% pure code-drawn visual craft: real-time HTML5 Canvas 2D packet shield & threat deflection visualizer, precision inline SVG zero-trust pipeline schematics, tactical corner reticle frames, SVG rule telemetry histograms, and crisp Lucide icons. Zero external image requests, zero vendor logos, zero stock photos.

## Tone
Authoritative, tactical, precise, zero-hype; reads like a systems security briefing paired with an interactive defense cockpit.

---
— Prompt by VibeFather · https://vibefather.ai/t/zero-trust-api-gateway-security-saas · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
