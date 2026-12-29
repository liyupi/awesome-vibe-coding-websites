---
name: "AI Agent Workflow Node Flow Motion"
rounded: "full"
colors:
  photonic_void: "#060913"
  telemetry_obsidian: "#0D1322"
  waveguide_slate: "#1D2942"
  plasma_cyan: "#00F0FF"
  signal_violet: "#A855F7"
  kinetic_amber: "#FF9F1C"
  verified_mint: "#10F29A"
  optical_white: "#F0F6FF"
  telemetry_mist: "#8294B5"
typography:
  brand_wordmark_node_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  studio_controls_descriptions: { family: "Inter", weights: [400, 500, 600, 700] }
  node_telemetry_step_indices_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "Crisp optical telemetry workstation: 56px top instrument bar, expansive centered stage canvas well with 16px surround padding (12px on mobile), 64px docked playhead console beneath, and a 376px right-hand 4-node editor and code drawer."
radius: "Precision architectural hardware geometry: 16px chamfered floating workflow node modules inside the canvas, 12px stage framing and inspector containers, 8px node selector tabs and action pills, and 999px fiber port sockets and status beacons."
---

# AI Agent Workflow Node Flow Motion — Design System

## Overview
A standalone atomic 60fps AI motion studio for [BRAND] focused on an animated glowing data-beam pipeline for [PIPELINE_TITLE] flowing across four customizable AI agent workflow nodes ([NODE_1_LABEL], [NODE_2_LABEL], [NODE_3_LABEL], and [NODE_4_LABEL]) with comet-tail packet streams and radial pulse bursts. Users customize node labels, telemetry tags, glyphs, accent colors, pipeline topology, dark/light optical themes, and beam physics, scrub the deterministic 60fps timeline, export real offline 60fps WebM video or 2x transparent PNG overlays, and copy clean HTML+GSAP, Remotion TSX, or React Motion code.

- Audience: AI founders, developer-tools teams, DevRel engineers, and technical video producers creating launch films, documentation loops, keynote visuals, and explainer reels.
- Tone: High-craft photonic telemetry clarity, optical-fiber energy precision, sculptural architectural UI geometry, zero marketing clutter.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Photonic Void** `#060913` — Primary dark studio surround and deep optical stage canvas background
- **Telemetry Obsidian** `#0D1322` — Sticky top bar, docked playhead transport strip, right inspector deck, and floating node chassis base
- **Waveguide Slate** `#1D2942` — Crisp 1px optical borders, inactive conduit traces, and coordinate grid hairlines
- **Plasma Cyan** `#00F0FF` — Primary optical waveguide core, Node 1 ingress ignition ring, comet packet heads, and active playhead indicator
- **Signal Violet** `#A855F7` — Node 2 reasoning aura bloom, spline chromatic blend, and radial spark energy trail
- **Kinetic Amber** `#FF9F1C` — Node 3 tool-execution surge halo, high-velocity spark bursts, and latency readout highlights
- **Verified Mint** `#10F29A` — Node 4 action-commit shockwave ripple, end-to-end completion sweep, and primary Export WebM CTA
- **Optical White** `#F0F6FF` — High-contrast node titles, hot beam filament core, and primary interface typography
- **Telemetry Mist** `#8294B5` — Node telemetry subtitles, step counters, secondary labels, and shortcut legends

## Typography
- **Brand Wordmark & Node Titles** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Studio Controls & Descriptions** — Inter (OFL), weights 400/500/600/700. Self-host the font files.
- **Node Telemetry, Step Indices & Code Drawer** — JetBrains Mono (OFL), weights 400/500/600/700. Self-host the font files.

## Layout
- Spacing system: Crisp optical telemetry workstation: 56px top instrument bar, expansive centered stage canvas well with 16px surround padding (12px on mobile), 64px docked playhead console beneath, and a 376px right-hand 4-node editor and code drawer.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural Canvas 2D photonic architecture: layered chamfered optical glass node modules, glowing multi-pass cubic Bezier waveguides, tapered comet-tail data packets, concentric shockwave rings, deterministic radial diamond spark bursts, custom procedural node vector glyphs, subtle coordinate dot-matrix, and CSS alpha checkerboard — zero stock images or third-party logos.

## Shapes
- Border radius: Precision architectural hardware geometry: 16px chamfered floating workflow node modules inside the canvas, 12px stage framing and inspector containers, 8px node selector tabs and action pills, and 999px fiber port sockets and status beacons. (token: `full`)

## Components
- Top Optical Instrument Bar (Sticky 56px bar on #0D1322 with 1px #1D2942 bottom hairline. Clean single row on 1440px desktop; stacks neatly into a compact two-row bar (brand + theme/export actions above, scrollable aspect pills beneath) on 390px mobile with zero horizontal overflow.)
- Centered 60fps Cinema Stage (Primary center-left canvas well (~68% width on 1440px desktop, full width on 390px mobile) on #060913 with subtle radial glow and dot-matrix guides, zero node clipping across all aspect ratios. Clicking the canvas toggles playback.)
- Playhead Transport & Phase Timeline (Docked directly underneath the Cinema Stage on #0D1322 with 1px #1D2942 border and >= 44px touch targets on 390px mobile.)
- 4-Node Pipeline & Physics Parameter Deck (376px scrollable right inspector on desktop (>= 1024px) styled on #0D1322 with compact structured fieldsets; stacks smoothly below the transport console on 390px mobile.)
- Multi-Engine Copyable Code Drawer (Deep #060913 monospace code well in JetBrains Mono with segmented engine selector pills along the top, smooth horizontal scroll, and sticky Copy button.)
- Offline WebM/PNG Exporter & Studio Footer (Non-blocking floating bottom-left toast positioned cleanly above the 36px #060913 footer separated by a 1px #1D2942 hairline.)

## Do's and Don'ts
- Don't: No backend, remote agent execution APIs, telemetry scripts, or external asset requests.
- Don't: Never include external CDN URLs (no cdn.jsdelivr.net, unpkg.com, cdnjs.cloudflare.com, or fonts.googleapis.com) anywhere in index.html, TypeScript source, or copyable HTML+GSAP / Remotion / React Motion snippet strings.
- Don't: Never use href='./' or bare directory links anywhere; use href='#' for in-page actions and explicit filenames for file links.
- Don't: No source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Don't: Never reference real AI labs, model vendors, or workflow automation platforms (no OpenAI, Anthropic, Claude, GPT, Gemini, LangChain, n8n, Zapier, Make, Slack, GitHub, Linear, Stripe), commercial OS window chrome, or real calendar years/dates anywhere.
- Don't: Never mention VibeFather inside the studio UI, rendered canvas pipeline, or copyable code snippets (except the optional [CREDIT] footer link), and never reference competitors or restricted marketing phrases.
- Don't: Never autoplay Web Audio on load; synthesize ascending harmonic node pings and optical sweeps strictly via the Web Audio API only after explicit user unmute, with zero external audio files.
- Don't: Never hide sections with clip-path: inset(...) plus IntersectionObserver; the cinema stage must render immediately visible on initial load.
- Don't: Zero horizontal overflow and zero console errors at both 1440×900 desktop and 390×844 mobile.

## Motion
- Deterministic normalized clock t in [0, 1] across configurable duration (default 4.8s at 60fps = 288 frames) with clean continuous looping.
- Phase 1 — Node 1 Signal Ignition (t 0.00 to 0.16): [NODE_1_LABEL] powers up with an expanding Plasma Cyan rim flare, crisp scale pop (1.00 to 1.045 to 1.00), and output socket glow before launching staggered comet-tail data packets into Bezier Beam 1→2.
- Phase 2 — Beam 1→2 Transit & Node 2 Reasoning Burst (t 0.14 to 0.40): Luminous multi-layer comet packets glide along exact cubic Bezier curve length from Node 1 to Node 2, illuminating the optical waveguide core with additive glow; upon input socket impact, [NODE_2_LABEL] unleashes a Signal Violet radial pulse burst (expanding concentric shockwave ring, 16 seeded diamond sparks, and live circular progress ring fill).
- Phase 3 — Beam 2→3 Transit & Node 3 Tool Execution Surge (t 0.38 to 0.64): High-velocity cyan-to-amber packets stream across Bezier Beam 2→3, igniting [NODE_3_LABEL] with a Kinetic Amber impact burst, energized dual-arc telemetry gauge, and animated tool execution readout.
- Phase 4 — Beam 3→4 Transit & Node 4 Verified Commit Shockwave (t 0.62 to 0.88): Final packets strike [NODE_4_LABEL], releasing an expansive Verified Mint shockwave ring and spark bloom followed by an end-to-end synchronized completion pulse gliding back across all four active nodes while lighting up the top stage status badge ('4/4 NODES · VERIFIED').
- Phase 5 — Smooth Loop Attenuation (t 0.88 to 1.00): Active waveguide halos and packet embers gently settle back toward standby energy for an invisible 60fps WebM loop boundary.
- Prefers-reduced-motion: pauses automatically at hero showcase frame t = 0.76 on load so all four luminous nodes, energized cubic Bezier waveguides, mid-flight comet packets, and an active radial pulse burst are crisply displayed immediately without forced motion.

## Imagery
100% procedural Canvas 2D photonic architecture: layered chamfered optical glass node modules, glowing multi-pass cubic Bezier waveguides, tapered comet-tail data packets, concentric shockwave rings, deterministic radial diamond spark bursts, custom procedural node vector glyphs, subtle coordinate dot-matrix, and CSS alpha checkerboard — zero stock images or third-party logos.

## Tone
High-craft photonic telemetry clarity, optical-fiber energy precision, sculptural architectural UI geometry, zero marketing clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/ai-agent-workflow-node-flow-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
