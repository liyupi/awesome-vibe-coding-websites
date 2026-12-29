---
name: "Floating Quick Action Island Toolbar"
rounded: "full"
colors:
  daylight_studio: "#F5F5F7"
  frosted_pearl: "#FFFFFF"
  mist_well: "#E8ECF3"
  deep_slate_ink: "#141821"
  cool_steel: "#5A6478"
  optical_cobalt: "#2563EB"
  glacier_cyan: "#0891B2"
  emerald_ready: "#059669"
  specular_rim: "#D6DCE8"
  midnight_glass_stage: "#0F1218"
typography:
  island_status_section_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  tool_labels_tooltips_controls: { family: "Inter", weights: [400, 500, 600] }
  shortcut_keycaps_metrics_code: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Uniform studio viewport padding 24px on desktop and 16px on mobile; centered floating island stack max-width 660px on desktop (morphing cleanly down to 264px compact status pill) and max-width 358px on 390px mobile with 10px gap between contextual tray and primary glass capsule."
radius: "9999px full capsule on the primary floating toolbar and compact status pill, 22px soft squircle on the docked contextual tray, 12px inner action chips, 6px monospace keyboard shortcut keycaps, and 16px corner code drawer."
---

# Floating Quick Action Island Toolbar — Design System

## Overview
A museum-grade standalone morphing floating quick-action island toolbar for [BRAND], centered on a pure uniform frosted-daylight studio stage (#F5F5F7). Opens directly in its signature expanded active state—combining a translucent frosted glass command capsule with an integrated contextual parameter tray, keyboard shortcut keycaps, spring-mounted tooltips, and magnetic press detents—and smoothly morphs into a compact glanceable status pill on toggle or keyboard shortcut. Includes a minimal bottom-right floating corner pill tagged with data-vf-stage-chrome for sound toggle, compact/expanded demo switcher, frosted theme preview, and a copyable React/Tailwind TSX drawer.

- Audience: Design engineers, canvas tool builders, and frontend developers adding tactile floating toolbars and morphing status islands to modern web applications.
- Tone: Crisp, luminous, tactile, and effortlessly fluid — optical daylight glass clarity paired with precision instrument detents.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Daylight Studio** `#F5F5F7` — Uniform zero-chrome studio backdrop surrounding the centered floating island
- **Frosted Pearl** `#FFFFFF` — Translucent glass island capsule and contextual tray surface (84%-92% opacity with backdrop blur and specular inner rim)
- **Mist Well** `#E8ECF3` — Hovered tool pill wash, recessed shortcut keycap surface, and subtle segment tracks
- **Deep Slate Ink** `#141821` — Primary tool labels, active icons, keycap characters, and high-contrast titles
- **Cool Steel** `#5A6478` — Secondary metadata, shortcut badges, inactive icon strokes, and zoom readouts
- **Optical Cobalt** `#2563EB` — Active selected tool indicator, primary action button fill, and crisp keyboard focus rings
- **Glacier Cyan** `#0891B2` — Live pulse dot, active snap-to-grid badge, and subtle ambient prism highlight beneath the glass
- **Emerald Ready** `#059669` — Inline action execution confirmation pill and synced telemetry dot
- **Specular Rim** `#D6DCE8` — 1px outer hairline border separating frosted surfaces from the daylight studio canvas
- **Midnight Glass Stage** `#0F1218` — Optional dark frosted preview surface toggled exclusively via the corner chrome pill

## Typography
- **Island Status & Section Titles** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Tool Labels, Tooltips & Controls** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Shortcut Keycaps, Metrics & Code** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Uniform studio viewport padding 24px on desktop and 16px on mobile; centered floating island stack max-width 660px on desktop (morphing cleanly down to 264px compact status pill) and max-width 358px on 390px mobile with 10px gap between contextual tray and primary glass capsule.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Pure code-drawn frosted daylight glass craft with subtle CSS multi-layer elevation shadows, top specular 1px white highlight edge, tiny ambient cobalt/cyan radial sheen strictly behind the pill (keeping the surrounding studio uniform #F5F5F7), and Lucide icons. Zero external image or video assets.

## Shapes
- Border radius: 9999px full capsule on the primary floating toolbar and compact status pill, 22px soft squircle on the docked contextual tray, 12px inner action chips, 6px monospace keyboard shortcut keycaps, and 16px corner code drawer. (token: `full`)

## Components
- Pure Daylight Studio Stage (min-h-screen w-full flex items-center justify-center bg-[#F5F5F7] px-4 py-8 transition-colors duration-300 (switches smoothly to #0F1218 when dark glass preview is toggled from corner chrome).)
- Contextual Quick-Action Sub-Tray (Expanded State) (Centered frosted glass tray (`w-full max-w-[600px] rounded-[22px] bg-white/86 backdrop-blur-xl border border-[#D6DCE8] px-4 py-3 shadow-[0_14px_36px_-14px_rgba(20,24,33,0.14)]`); wraps cleanly into two neat compact rows on 390px mobile with zero horizontal overflow.)
- Morphing Primary Floating Action Island Capsule (Desktop: single-row horizontal capsule (`max-w-[660px] rounded-full p-2 flex items-center gap-1.5 bg-white/88 backdrop-blur-2xl border border-[#D6DCE8] shadow-[0_2px_6px_rgba(20,24,33,0.05),0_20px_48px_-14px_rgba(20,24,33,0.16)]`). Mobile (<640px): compact rounded-[26px] two-tier capsule (`w-full max-w-[358px]`) placing the 5 tactile 44px icon buttons evenly across a 5-column strip above a slim status + [PRIMARY_ACTION] row so zero labels clip or scroll horizontally.)
- Minimal Corner Stage Chrome & Copyable TSX Drawer (Compact frosted pill (`rounded-full px-2 py-1.5 bg-white/90 backdrop-blur-md border border-[#D6DCE8] shadow-md flex items-center gap-1`); modal code drawer max-w-[640px] with one-click copy confirmation.)

## Do's and Don'ts
- Don't: Never place a top navbar, marketing heading, explanatory paragraph, sidebar, fake device frame, or page footer on the studio canvas — keep the backdrop pure uniform #F5F5F7.
- Don't: Never omit the `data-vf-stage-chrome` attribute on the outermost fixed wrapper of the bottom-right floating corner controls pill.
- Don't: Never mention real design tools, operating systems, hardware makers, or commercial software brand names anywhere in copy, shortcuts, or code.
- Don't: Never draw recognizable commercial hardware silhouettes (such as phone notches or specific desktop docks).
- Don't: Never include calendar dates, timestamps, or year strings anywhere in the UI or code.
- Don't: Never load external fonts, CDNs, analytics, or external audio/image URLs.
- Don't: Never cause horizontal overflow or clipped labels at 390x844 mobile viewport.
- Don't: Never emit source maps in dist/ (keep build.sourcemap: false) or include any backend API calls.

## Motion
- Compact-to-expanded island morph uses shared Framer Motion layout spring (stiffness: 420, damping: 32, mass: 0.85) so width, height, and border-radius interpolate as one physical liquid-glass body.
- Hovering any toolbar action spawns a spring-mounted floating tooltip 10px above the capsule (y: 6 -> 0, opacity: 0 -> 1, stiffness: 500, damping: 30) displaying the full command name and shortcut keycap.
- Every action button applies a tactile pointer-down press detent (scale: 0.94, 80ms) and glides an optical-cobalt active highlight pill via shared layoutId.
- Triggering any quick action or primary CTA morphs a crisp inline emerald feedback chip ('Aligned horizontally · 16px gap', 'Snapshot link copied') inside the contextual strip for 1800ms.
- Real keyboard shortcuts (V, C, A, I, S for tools; Space or Escape to morph between expanded and compact states) trigger identical tactile button detents and state updates.

## Imagery
Pure code-drawn frosted daylight glass craft with subtle CSS multi-layer elevation shadows, top specular 1px white highlight edge, tiny ambient cobalt/cyan radial sheen strictly behind the pill (keeping the surrounding studio uniform #F5F5F7), and Lucide icons. Zero external image or video assets.

## Tone
Crisp, luminous, tactile, and effortlessly fluid — optical daylight glass clarity paired with precision instrument detents.

---
— Prompt by VibeFather · https://vibefather.ai/t/floating-quick-action-island-toolbar · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
