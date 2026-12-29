---
name: "Collaborative Live Cursor Presence Pill"
rounded: "full"
colors:
  warm_porcelain: "#F7F6F2"
  pure_paper: "#FFFFFF"
  linen_stone: "#ECEAE4"
  charcoal_ink: "#1C1B18"
  warm_slate: "#6B675E"
  coral_cursor: "#F43F5E"
  cobalt_focus: "#2563EB"
  emerald_live: "#10B981"
  amber_spark: "#D97706"
typography:
  document_header_spotlight_banner_and_block_titles: { family: "DM Sans", weights: [500, 600, 700] }
  cursor_tags_typing_bubbles_and_hover_cards: { family: "Inter", weights: [400, 500, 600] }
  live_coordinate_badge_ping_counter_and_code_drawer: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Centered studio stage (min-h-screen flex items-center justify-center p-4 sm:p-8); single cohesive component stack capped at max-w-[640px] w-full with 16px vertical gap between the floating presence island pill and the integrated live mini-canvas card."
radius: "Floating presence island pill 9999px, collaborator avatars 9999px, mini-canvas card 22px, inner schematic workspace blocks 14px, cursor name pills and typing bubbles 10px."
---

# Collaborative Live Cursor Presence Pill — Design System

## Overview
A standalone pure-stage multiplayer workspace presence island paired with a compact live mini-canvas card centered on a calm warm-porcelain studio stage. Displays active teammate avatars with live pulse rings, smooth spring-interpolated named cursors with live typing bubbles, interactive reaction pings, and one-click spotlight-follow mode.

- Audience: Product engineers, design-system teams, and indie makers building collaborative editors, whiteboards, or real-time dashboards.
- Tone: Calm editorial workspace craft: warm porcelain, crisp tactile elevation, joyful multi-hue cursor accents, and effortless clarity.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Porcelain** `#F7F6F2` — Flat uniform serene light studio canvas backdrop filling the viewport
- **Pure Paper** `#FFFFFF` — Floating presence island pill and compact mini-canvas card surface
- **Linen Stone** `#ECEAE4` — Crisp 1px structural borders, mini-canvas dot pattern, and subtle divider hairlines
- **Charcoal Ink** `#1C1B18` — Primary headlines, teammate names, and active pill controls
- **Warm Slate** `#6B675E` — Secondary role subtitles, status captions, and coordinate readouts
- **Coral Cursor** `#F43F5E` — Teammate 1 cursor, avatar ring, and live typing bubble accent
- **Cobalt Focus** `#2563EB` — Teammate 2 cursor, Spotlight Follow active badge, and selection outlines
- **Emerald Live** `#10B981` — Teammate 3 cursor and real-time online presence indicator dots
- **Amber Spark** `#D97706` — Teammate 4 cursor and interactive reaction ping highlight

## Typography
- **Document header, spotlight banner, and block titles** — DM Sans (OFL), weights 500/600/700. Self-host the font files.
- **Cursor tags, typing bubbles, and hover cards** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Live coordinate badge, ping counter, and code drawer** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Centered studio stage (min-h-screen flex items-center justify-center p-4 sm:p-8); single cohesive component stack capped at max-w-[640px] w-full with 16px vertical gap between the floating presence island pill and the integrated live mini-canvas card.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn vector craft: bespoke geometric SVG teammate portraits/monogram avatars with crisp tinted backgrounds (no remote photos), original sculpted SVG pointer cursor arrows, subtle dot-grid inside the mini-canvas card only, and Lucide icons (Crosshair, MessageSquare, Sparkles, Radio, Users, Play, Pause, Volume2, VolumeX, Code2, X).

## Shapes
- Border radius: Floating presence island pill 9999px, collaborator avatars 9999px, mini-canvas card 22px, inner schematic workspace blocks 14px, cursor name pills and typing bubbles 10px. (token: `full`)

## Components
- Pure Studio Stage Shell (Full-viewport flexbox stage (min-h-screen w-full bg-[#F7F6F2] flex items-center justify-center p-4 sm:p-8) holding strictly the centered multiplayer presence component and the detached corner chrome pill.)
- Floating Multiplayer Presence Island Pill (Horizontal flex pill (`inline-flex items-center gap-2.5 max-w-full flex-wrap justify-center`) centered gracefully above the mini-canvas card; collapses cleanly onto 390px mobile without overflowing.)
- Live Mini Workspace Canvas & Cursor Choreography (Three schematic workspace blocks arranged cleanly inside a responsive CSS grid/canvas (`grid-cols-1 sm:grid-cols-3` or cleanly proportioned absolute/grid hybrid with safe padding) so nothing collides or clips at either 1440px or 390px.)
- Corner Stage Chrome & TSX Code Drawer (Detached bottom-right floating pill (`h-9 rounded-full bg-white/90 backdrop-blur-md border border-[#E5E3DC] shadow-sm`) and closed-by-default right slide-over code drawer (`max-w-[520px] w-[calc(100vw-2rem)]`).)

## Do's and Don'ts
- Don't: Do not surround the presence pill and mini-canvas card with a full collaboration app sidebar, top menu bar, marketing copy, or footer.
- Don't: Do not omit the data-vf-stage-chrome attribute on the bottom-right floating corner pill wrapper or on the optional slide-over TSX code drawer.
- Don't: Do not reference any real design-tool brands, trademarked cursor assets, or real people names.
- Don't: Do not load remote avatars, remote fonts, CDN scripts, WebSockets, or external APIs.
- Don't: Do not include any calendar years or real-world dates anywhere in copy, comments, or metadata.
- Don't: Do not emit source maps in dist/ or cause horizontal overflow at 390x844 mobile viewport.
- Don't: Do not hide elements on load with clip-path or IntersectionObserver reveal gates.

## Motion
- Continuous requestAnimationFrame damped spring interpolation driving three live collaborator cursors along natural organic waypoint loops across the mini canvas at 60fps.
- Live animated typing bubble attached to the lead collaborator cursor cycling smoothly between three-dot typing cadence and concise constructive comments.
- Tactile avatar cluster hover spread (220ms cubic-bezier(0.22, 1, 0.36, 1)) lifting the hovered avatar 3px and revealing a crisp role/activity tooltip.
- Spotlight Follow camera-ring lock animating a soft color-matched halo and subtle canvas pan/focus ring around the followed collaborator's active target block.
- Expanding radial ripple ring + floating reaction bubble when the user clicks inside the mini canvas, degrading cleanly under prefers-reduced-motion to gentle static cursor markers.

## Imagery
100% code-drawn vector craft: bespoke geometric SVG teammate portraits/monogram avatars with crisp tinted backgrounds (no remote photos), original sculpted SVG pointer cursor arrows, subtle dot-grid inside the mini-canvas card only, and Lucide icons (Crosshair, MessageSquare, Sparkles, Radio, Users, Play, Pause, Volume2, VolumeX, Code2, X).

## Tone
Calm editorial workspace craft: warm porcelain, crisp tactile elevation, joyful multi-hue cursor accents, and effortless clarity.

---
— Prompt by VibeFather · https://vibefather.ai/t/collaborative-live-cursor-presence-pill · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
