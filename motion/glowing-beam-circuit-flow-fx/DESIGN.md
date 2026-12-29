---
name: "Glowing Beam Circuit Flow FX"
rounded: "full"
colors:
  deep_obsidian: "#05070C"
  electric_cyan: "#38BDF8"
  indigo_pulse: "#818CF8"
  emerald_surge: "#34D399"
  incandescent_core: "#FFFFFF"
  node_graphite: "#0D121E"
  circuit_trace_slate: "#1E293B"
typography:
  hub_monolith_title: { family: "Space Grotesk", weights: [600, 700] }
  node_labels_drawer_ui: { family: "Inter", weights: [400, 500, 600] }
  telemetry_code_mono: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Pure uniform 100vw x 100vh obsidian stage with zero outer marketing layout. On desktop (1440x900), the symmetrical circuit spans ~1120px wide by ~540px tall centered optically in the viewport: 4 stacked input capsules (210px x 54px, 44px vertical gap) on the left, 168px x 168px octagonal-cornered central AI core in the center, and 4 stacked output capsules (210px x 54px) on the right connected by gracefully sweeping S-curve cubic Bezier traces. On mobile (< 768px), adapts cleanly to a vertical top-to-center-to-bottom layout with 2x2 compact input pills above the central core and 2x2 output pills below. Floating corner chrome pill sits fixed 16px inset from bottom-right."
radius: "Node capsules use crisp 12px rounded corners with 1px inner sheen; central AI hub uses 24px architectural squircle corners with concentric circular orbital rings; floating bottom-right pill uses 9999px capsule radius and expanded drawer uses 16px radius."
---

# Glowing Beam Circuit Flow FX — Design System

## Overview
A pure-stage deep obsidian SaaS architecture motion block showing luminous light pulses streaming along precision cubic Bezier circuit traces from four input triggers into a central AI hub node and fanning out to four live destinations, featuring interactive click/hover burst triggers, deterministic 60fps window.__vfRenderAt(t) playback, offline 60fps WebM and 2x PNG export, and copyable Web, HyperFrames, and Remotion code.

- Audience: AI and SaaS founders, design engineers, developer-relations teams, and motion creators needing an iconic glowing circuit-flow visual for websites, decks, or product videos.
- Tone: Engineered, luminous, crisp, precision dark-mode SaaS infrastructure.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Deep Obsidian** `#05070C` — Pure uniform full-viewport studio stage background
- **Electric Cyan** `#38BDF8` — Primary luminous plasma beam glow, active port LEDs, and hub energy halo
- **Indigo Pulse** `#818CF8` — Secondary alternating beam hue and subtle radial core aura
- **Emerald Surge** `#34D399` — Tertiary accent pulse for confirmed output delivery flashes
- **Incandescent Core** `#FFFFFF` — Razor-sharp leading spark head of every energy beam and crisp active label ink
- **Node Graphite** `#0D121E` — Dark glass surface of input/output node capsules, central hub monolith, and corner chrome
- **Circuit Trace Slate** `#1E293B` — Crisp 1.5px dormant Bezier circuit tracks and node capsule borders

## Typography
- **Hub Monolith Title** — Space Grotesk (OFL), weights 600/700. Self-host the font files.
- **Node Labels & Drawer UI** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Telemetry & Code Mono** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Pure uniform 100vw x 100vh obsidian stage with zero outer marketing layout. On desktop (1440x900), the symmetrical circuit spans ~1120px wide by ~540px tall centered optically in the viewport: 4 stacked input capsules (210px x 54px, 44px vertical gap) on the left, 168px x 168px octagonal-cornered central AI core in the center, and 4 stacked output capsules (210px x 54px) on the right connected by gracefully sweeping S-curve cubic Bezier traces. On mobile (< 768px), adapts cleanly to a vertical top-to-center-to-bottom layout with 2x2 compact input pills above the central core and 2x2 output pills below. Floating corner chrome pill sits fixed 16px inset from bottom-right.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% crisp code-drawn Canvas 2D vector geometry: glassmorphic node cards, custom minimalist geometric node icons (signal wave, stacked layers, branch node, globe pulse, terminal bolt, chart wave, chip spark, shield check — zero real third-party logos), solder-pad connection ports, subtle central circuit PCB etching, and additive luminous Bezier beams. Zero external images.

## Shapes
- Border radius: Node capsules use crisp 12px rounded corners with 1px inner sheen; central AI hub uses 24px architectural squircle corners with concentric circular orbital rings; floating bottom-right pill uses 9999px capsule radius and expanded drawer uses 16px radius. (token: `full`)

## Components
- Pure Obsidian Stage & Interactive Bezier Circuit Canvas (Fixed 100vw x 100vh full-bleed interactive canvas container on #05070C (overflow hidden, cursor pointer over interactive node hitboxes, touch-action: none). Automatically switches between wide horizontal left-to-right routing on desktop (>= 768px) and balanced vertical top-to-bottom routing on mobile (390x844) with zero overlap or horizontal scroll.)
- Floating Corner Stage Chrome Pill & Drawer (Fixed bottom: 16px; right: 16px; z-index: 50; max-width: calc(100vw - 32px) with attribute data-vf-stage-chrome. Popover opens 10px above the pill with max-height min(74vh, 560px) and clean internal scrolling.)

## Do's and Don'ts
- Don't: No permanent navigation headers, sidebars, marketing hero copy, pricing grids, or footers around the circuit stage.
- Don't: Never omit data-vf-stage-chrome on the outermost bottom-right floating controls wrapper and popover drawer.
- Don't: Never show dead unlit static traces at t=0; multiple glowing inbound and outbound beams plus an expanding hub pulse must be visibly mid-flight on the very first frame.
- Don't: Never draw recognizable real-world third-party brand logos, trademarks, or social platform marks on any circuit node; use purely invented generic system names and abstract geometric icons.
- Don't: No external image URLs, CDN scripts, CDN fonts, third-party beam component kits, backend calls, or source maps in dist/.
- Don't: Never include real brand names, competitor names, or calendar years in copy, node names, or generated code snippets.
- Don't: Never open the Customize, Export, or Code drawer by default on initial load.

## Motion
- Deterministic 4.8s seamless loop exposed via window.__vfRenderAt(t): 8 curved Bezier traces (4 inbound, 4 outbound) each carry staggered phase-locked energy packets so at t=0 at least 3 inbound beams and 3 outbound beams are actively glowing mid-trace alongside an expanding central hub shockwave ring.
- Each energy beam renders in 3 additive passes along arc-length parameterized Bezier sub-segments: wide soft colored bloom (12px width, 0.25 alpha), crisp saturated neon comet trail (~20% trace length, smooth alpha ramp), and bright white hothead spark (3.5px core + 10px halo).
- Arrival choreography: whenever an inbound pulse reaches u=1.0 at the central hub, a concentric energy shockwave ring expands outward over 650ms (cubic ease-out) while subtle geometric rotor ticks around the hub accelerate momentarily; when an outbound pulse reaches its destination node, the node border and port LED flare bright for 420ms.
- Interactive hover & click: hovering any node softly elevates its trace luminance and shows subtle live directional flow ticks; clicking any input, hub, or output node fires an extra high-energy burst pulse along its circuit path(s) that propagates into the hub and fans outward.
- prefers-reduced-motion: pauses automatic loop at the vivid multi-beam t=0 showcase frame while keeping interactive node clicks, scrubbing, and exports fully operational.

## Imagery
100% crisp code-drawn Canvas 2D vector geometry: glassmorphic node cards, custom minimalist geometric node icons (signal wave, stacked layers, branch node, globe pulse, terminal bolt, chart wave, chip spark, shield check — zero real third-party logos), solder-pad connection ports, subtle central circuit PCB etching, and additive luminous Bezier beams. Zero external images.

## Tone
Engineered, luminous, crisp, precision dark-mode SaaS infrastructure.

---
— Prompt by VibeFather · https://vibefather.ai/t/glowing-beam-circuit-flow-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
