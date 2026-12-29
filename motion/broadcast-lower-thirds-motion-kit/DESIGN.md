---
name: "Broadcast Lower Thirds Motion Kit"
rounded: "md"
colors:
  broadcast_dark: "#0A0E15"
  panel_slate: "#131A26"
  crisp_white: "#F8FAFC"
  broadcast_emerald: "#10B981"
  cobalt_key: "#3B82F6"
typography:
  display: { family: "Plus Jakarta Sans", weights: [600, 700] }
  body: { family: "Inter", weights: [400, 500, 600] }
  mono: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Clean 3-pane broadcast workstation with generous monitor viewport and crisp 12px control spacing."
radius: "12px monitor bezel, 8px controls and nameplate corners."
---

# Broadcast Lower Thirds Motion Kit — Design System

## Overview
Build an interactive **14-Style Broadcast & Creator Lower-Thirds Motion Workbench** for '[STUDIO_NAME]' displaying live customizable nameplate '[SPEAKER_NAME]' / '[SPEAKER_ROLE]'. Features a 3-pane studio layout: left catalog of **14 deterministic lower-third templates** (`Editorial Accent Bar`, `Glass Floating Pill`, `Documentary Serif Slate`, `Tech Telemetry HUD`, `Split Two-Tone Ribbon`, `Minimalist Swiss Rule`, `Social Handle Callout`, `Live Chapter Index Card`, `Podcast Quote Overlay`, `Breaking Ticker Strip`, `Kinetic Bracket Frame`, `Warm Film Sub-Plate`, `Vertical Creator Tag`, `Dual-Speaker Interview Split`), centered **60fps Deterministic Canvas Monitor** with Backdrop switcher (`Studio Gradient / Dark Keynote / Warm Desk / Transparent Alpha Grid`), Safe-Zone Title Guides toggle (`Action/Title Safe`), `16:9 / 9:16` toggle, and scrubbable 4-second In → Hold → Out timeline; right inspector with Name/Role/Badge inputs, Position corner picker (`Bottom-Left / Bottom-Center / Bottom-Right`), Color swatch bar, **Export 60fps WebM**, **Export Transparent 2x PNG**, and **HTML+GSAP / Remotion TSX / AI Prompt** copy tabs.

- Audience: YouTube creators, documentary editors, livestreamers, and AI video pipeline builders.
- Tone: Broadcast graphics deck: crisp title-safe alignment, smooth In/Hold/Out easing curves, zero visual clutter.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Broadcast Dark** `#0A0E15` — Monitor frame and control panels
- **Panel Slate** `#131A26` — Inspector cards and preset tiles
- **Crisp White** `#F8FAFC` — Primary lower-third text
- **Broadcast Emerald** `#10B981` — Default accent stripe and live badge
- **Cobalt Key** `#3B82F6` — Secondary accent preset

## Typography
- **Display** — Plus Jakarta Sans (OFL), weights 600/700. Self-host the font files.
- **Body** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Mono** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Clean 3-pane broadcast workstation with generous monitor viewport and crisp 12px control spacing.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Procedural studio backdrop scenes + true transparent alpha checkerboard + crisp vector lower-third plates.

## Shapes
- Border radius: 12px monitor bezel, 8px controls and nameplate corners. (token: `md`)

## Components
- 14-Template Lower-Third Rail (260px left rail)
- Broadcast Monitor & Safe-Zone Scrubber (Fluid center stage)
- Live Copy, Export & GSAP/Remotion Panel (300px right inspector)

## Do's and Don'ts
- Don't: Never include external CDN URLs (jsdelivr, unpkg, cdnjs, fonts.googleapis) even inside copyable code strings.
- Don't: Never use real trademarked company/product names or calendar years.
- Don't: Never use unseeded Math.random() inside frame rendering; all motion blocks must be pure deterministic functions of time t.
- Don't: Never leak external CDN links inside exported snippets.

## Motion
- Asymmetric In (exponential ease-out), steady Hold, and crisp Exit choreography driven purely by normalized time `t`

## Imagery
Procedural studio backdrop scenes + true transparent alpha checkerboard + crisp vector lower-third plates.

## Tone
Broadcast graphics deck: crisp title-safe alignment, smooth In/Hold/Out easing curves, zero visual clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/broadcast-lower-thirds-motion-kit · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
