---
name: "Browser Motion Timeline Keyframe Studio"
rounded: "none"
colors:
  obsidian_void: "#06070B"
  frosted_night_glass: "#0E111A"
  electric_cyan_beam: "#22D3EE"
  hyper_violet_plasma: "#8B5CF6"
  keyframe_amber_gold: "#F59E0B"
  signal_emerald: "#10B981"
  starlight_ink: "#F1F5F9"
  cool_slate_muted: "#94A3B8"
  glass_specular_border: "#1E2436"
typography:
  studio_wordmark_preset_titles_and_kinetic_canvas_typography: { family: "Space Grotesk", weights: [400, 500, 600, 700] }
  compact_ide_panel_controls_layer_names_and_inspector_labels: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  smpte_timecode_frame_counter_cubic_bezier_coordinates_and_keyframe_numbers: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Desktop uses a zero-waste full-viewport precision workstation layout (56px top bar, 260px left layer rail, flexible center canvas viewport with 20px matte framing, 324px right inspector + Bezier curve panel, and 256px bottom multi-track timeline deck, plus 28px bottom status bar). On mobile (390px), switches cleanly to a vertical touch workspace with 12px outer padding, zero horizontal overflow, and >=44px tap targets."
radius: "Crisp architectural dark-glass geometry: 12px outer workspace cards and export modal, 8px nested inspector modules and bezier viewport, 6px toolbar buttons and preset pills, and rotated 45deg 10px×10px sharp diamonds for timeline keyframes."
---

# Browser Motion Timeline Keyframe Studio — Design System

## Overview
Build a flagship zero-backend browser motion-graphics keyframe timeline and animation studio SaaS for [BRAND]. The application delivers a real working motion editor in pure client-side TypeScript and HTML5 Canvas: a live 60fps composition viewport with interactive transform gizmos (drag to move, scale, and rotate layers directly on stage), a full multi-track keyframe timeline scrubber with draggable Bezier keyframe diamonds across X, Y, Scale, Rotation, and Opacity tracks, an interactive SVG cubic-bezier easing curve editor with draggable control handles and velocity preview, a multi-type layer stack supporting glowing shapes, kinetic typography, radial glow orbs, stat counters, and gradient glass badges, four one-click preloaded professional starter motion presets (Logo Sting, SaaS Hero, Social Lower-Third, and Kinetic Stat), and genuine local 60fps MediaRecorder WebM video plus 2x PNG still and JSON project import/export.

- Audience: Motion designers, indie founders, developer marketers, social content creators, and front-end creative teams producing product launch clips, logo stingers, lower-thirds, and kinetic metric callouts directly in the browser.
- Tone: High-precision dark-glass creative IDE: tactile, crisp, futuristic, deeply technical yet instantly approachable, with luminous cyan and violet optical accents on deep obsidian glass and zero marketing filler.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Void** `#06070B` — Primary full-viewport studio shell background and canvas stage surround
- **Frosted Night Glass** `#0E111A` — Translucent IDE dock panels, layer stack, inspector cards, and timeline deck surfaces
- **Electric Cyan Beam** `#22D3EE` — Primary futuristic accent, active selection border, transform gizmos, playhead needle, and curve highlight
- **Hyper Violet Plasma** `#8B5CF6` — Secondary luminous accent, active keyframe bar gradients, Bezier tangent handles, and primary export CTA glow
- **Keyframe Amber Gold** `#F59E0B` — Selected keyframe diamonds, active curve P2 handle, and high-visibility warning/metric highlights
- **Signal Emerald** `#10B981` — Live 60fps engine lock indicator, auto-key active pill, and export completion confirmation
- **Starlight Ink** `#F1F5F9` — High-contrast primary UI labels, kinetic canvas headings, and numeric value readouts
- **Cool Slate Muted** `#94A3B8` — Secondary labels, timeline ruler numbers, and inactive icon strokes (WCAG AA contrast on dark glass)
- **Glass Specular Border** `#1E2436` — Crisp 1px structural dock dividers, timeline track lines, and subtle panel edges

## Typography
- **Studio wordmark, preset titles, and kinetic canvas typography** — Space Grotesk (OFL), weights 400/500/600/700. Self-host the font files.
- **Compact IDE panel controls, layer names, and inspector labels** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **SMPTE timecode, frame counter, cubic-bezier coordinates, and keyframe numbers** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Desktop uses a zero-waste full-viewport precision workstation layout (56px top bar, 260px left layer rail, flexible center canvas viewport with 20px matte framing, 324px right inspector + Bezier curve panel, and 256px bottom multi-track timeline deck, plus 28px bottom status bar). On mobile (390px), switches cleanly to a vertical touch workspace with 12px outer padding, zero horizontal overflow, and >=44px tap targets.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas motion graphics and precision vector SVG studio chrome: glowing geometric emblems, luminous radial mesh orbs, frosted glass UI mock cards, animated stat counters, kinetic split typography, on-canvas vector transform gizmos, and interactive SVG cubic-bezier easing curves. Zero external images, zero stock media, and zero fake phone or desktop hardware bezels.

## Shapes
- Border radius: Crisp architectural dark-glass geometry: 12px outer workspace cards and export modal, 8px nested inspector modules and bezier viewport, 6px toolbar buttons and preset pills, and rotated 45deg 10px×10px sharp diamonds for timeline keyframes. (token: `none`)

## Components
- Top Glass Command, Starter Presets & Export Bar (Fixed 56px full-width translucent top header (`bg-[#0E111A]/85 backdrop-blur-xl border-b border-[#1E2436] px-4 flex items-center justify-between gap-3`). On 390px mobile, shows brand mark, compact preset selector trigger, quick Play/Pause button, and labeled `Export` button with zero wrapping collisions or overflow.)
- Left Layer Stack & Procedural Element Composer (Desktop left dock (`w-[260px] shrink-0 bg-[#0E111A]/75 border-r border-[#1E2436] flex flex-col overflow-hidden`) with scrollable layer rows; on mobile accessible via the `Layers` tab inside the unified bottom studio drawer.)
- Center Live 60fps Canvas Stage & Transform Gizmos (Flexible center stage (`flex-1 min-w-0 bg-[#06070B] relative flex flex-col items-center justify-center p-4`) with subtle radial technical dot matrix backdrop and crisp 1px glass bezel around the aspect-locked canvas. On 390px mobile, renders cleanly full-width (`w-full aspect-video`) right below the header with touch-friendly selection and playback overlay.)
- Right Precision Inspector & Interactive Cubic-Bezier Curve Editor (Desktop right dock (`w-[324px] shrink-0 bg-[#0E111A]/75 border-l border-[#1E2436] flex flex-col overflow-y-auto`); on mobile accessible cleanly via the `Curves & Props` tab without any clipped overflow.)
- Bottom Multi-Track Keyframe Timeline & Transport Scrubber (Desktop bottom dock (`h-[256px] shrink-0 bg-[#0E111A]/90 border-t border-[#1E2436] flex flex-col`) plus a slim 28px precision status strip at the very bottom showing active preset, layer count, WebM codec readiness, keyboard hint (`Space: Play · Drag ◆: Retime`), and optional `[CREDIT]` link. On mobile (`< 1024px`), renders cleanly inside the active `Timeline` tab with horizontal touch scrubbing and large finger-friendly playhead and diamond hit areas.)
- Local 60fps WebM Video & JSON Export Modal (Centered translucent modal overlay (`max-w-[540px] w-[92vw] bg-[#0E111A]/95 backdrop-blur-2xl border border-[#2B3550] rounded-xl p-6 shadow-2xl`) with accessible Escape-key close and clear status indicators.)

## Do's and Don'ts
- Don't: Do NOT mention or imitate any real-world motion graphics, video editing, or design software trademarks, logos, or branded workspace chrome.
- Don't: Do NOT display any calendar years, copyright years, version release dates, or dated labels anywhere in the studio UI, starter presets, or exported project defaults.
- Don't: Do NOT open onto an empty or blank canvas; the default Logo Sting starter preset must be preloaded with rich multi-layer glowing motion graphics visible immediately on first paint.
- Don't: Do NOT fake WebM export with a dummy toast; implement genuine browser-local canvas.captureStream(60) + MediaRecorder WebM recording with progressive VP9/VP8 codec fallback, plus real 2x PNG and JSON file downloads.
- Don't: Do NOT rely on WebGL, external CDNs, remote fonts, remote images, or any backend/cloud APIs; everything must run 100% locally offline as static files in dist/ with base: './' and build.sourcemap: false.
- Don't: Do NOT leave unlabeled mystery icon buttons or cause horizontal overflow on 390px mobile viewports; provide a clean touch-friendly tabbed mobile studio layout with >=44px tap targets.
- Don't: Do NOT mention VibeFather anywhere inside the built app except the optional [CREDIT] link in the slim bottom status strip, and never mention any competitor names.
- Don't: Do NOT hardcode preset compositions or UI strings across components; centralize all starter presets, easing curves, layer templates, and brand copy in src/content.ts.

## Motion
- True 60fps requestAnimationFrame playback loop driving deterministic keyframe interpolation across all layers, smoothly advancing the glowing cyan timeline playhead needle and live timecode readout.
- Direct-manipulation canvas transform gizmo dragging (translate X/Y, uniform corner scaling, top lollipop rotation) with 60fps visual feedback and optional Auto-Key diamond insertion.
- Interactive cubic-bezier SVG curve manipulation where dragging P1/P2 handles updates the active segment easing in real time while a luminous animated preview dot traces the easing speed curve.
- Smooth timeline keyframe diamond dragging with frame snapping, magnetic highlight ring on hover/selection, and subtle spring-eased glass panel transitions; full prefers-reduced-motion support pauses auto-loop cleanly on the expressive hero frame.

## Imagery
100% procedural high-DPI HTML5 Canvas motion graphics and precision vector SVG studio chrome: glowing geometric emblems, luminous radial mesh orbs, frosted glass UI mock cards, animated stat counters, kinetic split typography, on-canvas vector transform gizmos, and interactive SVG cubic-bezier easing curves. Zero external images, zero stock media, and zero fake phone or desktop hardware bezels.

## Tone
High-precision dark-glass creative IDE: tactile, crisp, futuristic, deeply technical yet instantly approachable, with luminous cyan and violet optical accents on deep obsidian glass and zero marketing filler.

---
— Prompt by VibeFather · https://vibefather.ai/t/browser-motion-timeline-keyframe-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
