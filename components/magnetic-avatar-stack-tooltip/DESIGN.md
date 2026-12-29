---
name: "Magnetic Avatar Stack Tooltip"
rounded: "full"
colors:
  pure_studio_white: "#FFFFFF"
  porcelain_ink: "#0F172A"
  studio_slate: "#64748B"
  cobalt_focus_accent: "#2563EB"
  emerald_presence_pulse: "#10B981"
  coral_geometric_portrait: "#EA580C"
  indigo_geometric_portrait: "#4F46E5"
  warm_alabaster_finish: "#F6F3EC"
  cool_mist_finish: "#EFF3F8"
  obsidian_studio_finish: "#090B0E"
typography:
  member_names_role_headings: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  tooltip_metadata_controls: { family: "Inter", weights: [400, 500, 600] }
  physics_readouts_tsx_code: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-bleed 100dvh single-stage composition with centered sculptural stage occupying ~60% focal dominance on 1440×900 desktop (generous 220px+ pure white breathing margins on all sides); avatar rings sized clamp(62px, 7.6vw, 108px) overlapping by -22% at rest and expanding smoothly by +18px to +36px on fan-out; 20px inset corner clearance for the bottom-right floating pill; 12px safe horizontal gutters on 390×844 mobile with zero overflow."
radius: "Full circular rings (9999px) for the 5 sculptural avatars and bottom-right floating pill; 22px sculptural radius for the tilted porcelain-glass profile tooltip card and floating Controls popover; 14px for Ping action capsules and inner swatch buttons; 16px left edge radius for the slide-over Code drawer."
---

# Magnetic Avatar Stack Tooltip — Design System

## Overview
A pure-stage minimalist atomic UI component studio centered on one sculptural 5-member overlapping avatar stack for [BRAND] on a full-bleed 100dvh crisp studio white (#FFFFFF) canvas: spring-physics fan-out separation on hover or keyboard focus, magnetic pointer elevation, bespoke geometric SVG portraits with radial studio luster (zero external photos), a velocity-tilted porcelain-glass profile tooltip card with live pulse status and an interactive [PING_VERB] micro-action, plus one compact collapsed bottom-right floating pill opening unified Controls (4 finishes, live spring sliders, gesture-gated Web Audio SFX) and a 1-click Copy TSX drawer exporting the isolated standalone component.

- Audience: [AUDIENCE] seeking a drop-in, zero-photo-dependency multiplayer presence avatar stack with tactile spring physics and copyable React 19 + Tailwind CSS 4 source.
- Tone: Gallery-pure, tactile, porcelain-crisp, and physically weighted — like an architectural hardware object resting on sunlit studio paper.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Pure Studio White** `#FFFFFF` — Default full-bleed 100dvh pure studio canvas background and crisp avatar ring knockout cutout border
- **Porcelain Ink** `#0F172A` — Primary tooltip member name, active UI icons, and high-contrast typography on light finishes (>16:1 WCAG AAA)
- **Studio Slate** `#64748B` — Secondary role metadata, presence caption, and restrained slider labels (>4.6:1 contrast on #FFFFFF)
- **Cobalt Focus Accent** `#2563EB` — Primary interactive Ping button highlight, keyboard focus ring, and concentric ping ripple emission
- **Emerald Presence Pulse** `#10B981` — Live online status indicator dot and soft radial breathing ring on active team members
- **Coral Geometric Portrait** `#EA580C` — Warm terracotta-coral signature palette accent for member portrait vectors and secondary status accents
- **Indigo Geometric Portrait** `#4F46E5` — Deep electric indigo architectural vector tone anchoring contrast across the 5-member geometric portrait ensemble
- **Warm Alabaster Finish** `#F6F3EC` — Alternate warm archival paper studio finish paired with #1C1917 ink and #D97706 ochre-amber accent
- **Cool Mist Finish** `#EFF3F8` — Alternate daylight architectural mist finish paired with #0F172A ink and #0284C7 optical azure accent
- **Obsidian Studio Finish** `#090B0E` — Alternate dark studio inspection finish paired with #F8FAFC ink, #141821 frosted glass tooltip, and #38BDF8 sky accent

## Typography
- **Member Names & Role Headings** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Tooltip Metadata & Controls** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Physics Readouts & TSX Code** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh single-stage composition with centered sculptural stage occupying ~60% focal dominance on 1440×900 desktop (generous 220px+ pure white breathing margins on all sides); avatar rings sized clamp(62px, 7.6vw, 108px) overlapping by -22% at rest and expanding smoothly by +18px to +36px on fan-out; 20px inset corner clearance for the bottom-right floating pill; 12px safe horizontal gutters on 390×844 mobile with zero overflow.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% original code-drawn geometric SVG character portraits and CSS optical glass surfaces — zero real photographs, zero stock images, and zero external URLs. Each of the 5 team members receives a bespoke layered SVG portrait combining a luminous radial studio backdrop gradient, distinct Bauhaus-inspired sculptural head/shoulder geometry, stylized minimal eyewear or architectural collar forms, soft specular glass dome highlight arc, and micro-textured dot sheen so every avatar feels curated and cohesive on pure white.

## Shapes
- Border radius: Full circular rings (9999px) for the 5 sculptural avatars and bottom-right floating pill; 22px sculptural radius for the tilted porcelain-glass profile tooltip card and floating Controls popover; 14px for Ping action capsules and inner swatch buttons; 16px left edge radius for the slide-over Code drawer. (token: `full`)

## Components
- Pure Studio Canvas & Sculptural 5-Member Avatar Stack (Full-bleed 100dvh flex container centered horizontally and vertically with pure #FFFFFF background (switchable via root [data-finish]). The stack stage reserves vertical headroom (~180px) directly above the avatars so the tilted porcelain-glass tooltip never clips at the top edge on 1440×900 desktop or 390×844 mobile. Desktop avatar diameter is 104px (overlapping by -24px at rest, fanning cleanly up to +24px gap on hover); mobile 390px scales avatar diameter cleanly to 62px with -14px rest overlap and +6px fanned spacing so all 5 circles and the centered tooltip stay strictly inside the 390px viewport with 0px horizontal overflow.)
- Tilted Porcelain-Glass Profile Tooltip Card (Single persistent absolutely positioned tooltip container anchored above the avatar row (w-[296px] on desktop, w-[min(296px,calc(100vw-24px))] clamped inside viewport bounds on 390px mobile) with a precision diamond pointer caret tracking the active avatar center horizontally. Pointer bridge padding underneath allows moving smoothly from the avatar ring up onto the Ping button without prematurely dismissing the card.)
- Bottom-Right Collapsed Floating Pill (Fixed bottom-5 right-5 z-30 inline-flex h-[38px] items-center rounded-full border bg-white/75 backdrop-blur-xl shadow-[0_8px_28px_rgba(15,23,42,0.08)] adapting seamlessly to dark Obsidian finish when switched. Touch targets meet accessible hit comfort while keeping compact pill height <= 40px.)
- Floating Controls Glass Popover (Fixed bottom-[68px] right-5 z-40 w-[308px] max-w-[calc(100vw-24px)] rounded-[22px] p-4 border backdrop-blur-2xl shadow-[0_24px_60px_rgba(15,23,42,0.14)]. Escape key or clicking outside dismisses cleanly.)
- Copy TSX Slide-Over Code Drawer (Fixed right-0 top-0 bottom-0 z-50 w-full max-w-[540px] flex flex-col border-l backdrop-blur-2xl over a subtle translucent scrim; header bar holds filename ('MagneticAvatarStack.tsx'), Copy TSX button, and Close button, with vertically scrollable monospace code pane underneath.)

## Do's and Don'ts
- Don't: Do NOT render any full-width top navbar, studio header, permanent open multi-row control/preset panel, permanent open code bar, or footer anywhere on the stage.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage atomic component.
- Don't: Do NOT add duplicate theme or dark/light toggles — keep ONLY the single unified 4-finish switcher inside the collapsed Controls popover.
- Don't: Do NOT use any real human photographs, stock image sites, Gravatar/DiceBear/Unsplash/Pexels URLs, or external image links; draw every avatar exclusively as original inline geometric SVG art.
- Don't: Do NOT use real brand names, real human names, commercial hardware silhouettes, or any calendar dates or copyright years anywhere in copy or data.
- Don't: Do NOT load any external CDN stylesheets, scripts, analytics, or remote fonts; self-host every font via Fontsource and bundle locally with Vite base: './' and build.sourcemap: false.
- Don't: Do NOT use real external URLs on interactive elements; use buttons for interactive triggers and href='#' only if an anchor element is ever needed.
- Don't: Do NOT auto-play or initialize Web Audio before the first user pointer or keyboard gesture, and never import external .mp3 or .wav files.
- Don't: Do NOT leave keyboard shortcut keycaps or hover-only hints visible on touchscreens — hide .kbd-hint with @media (hover: none), (pointer: coarse).
- Don't: Do NOT allow any horizontal overflow at 390×844 mobile or 1440×900 desktop, and never hide the core avatar stack behind scroll or IntersectionObserver opacity-0 gating.
- Don't: Do NOT leak demo chrome (FloatingCornerPill, ControlsPopover, CodeDrawer) into the standalone MagneticAvatarStack component or exported Copy TSX code.
- Don't: Do NOT ship any backend code, API calls, source maps, or restricted third-party UI kit code.

## Motion
- Spring fan-out physics: damped Hooke's-law integrator (default stiffness 290, damping 24, mass 1) smoothly drives symmetric horizontal separation of all 5 avatars when any member is hovered, focused, or tapped, parting neighbors outward while keeping the stack optically centered.
- Magnetic elevation & cursor pull: hovered avatar elevates -14px along Y, scales to 1.12x, raises its z-index cleanly above siblings, and tracks fine pointer deltas within ±7px X / ±4px Y with smooth 0.16 lerp.
- Velocity-tilted porcelain-glass tooltip: a single persistent floating tooltip container glides horizontally to anchor above the active avatar with spring-interpolated X position and rotational tilt proportional to horizontal velocity (clamped -9deg to +9deg), cross-fading internal profile details in 140ms without flicker.
- Concentric Ping ripple & micro-confirmation: triggering the Ping micro-action emits a 620ms expanding 2px cobalt concentric ring pulse around the active avatar bezel, bounces the button with a 0.94→1.0 spring detent, increments the member's local ping count, and synthesizes a soft dual-harmonic Web Audio chime after user gesture.
- Reduced-motion & touch parity: under prefers-reduced-motion: reduce, spring overshoot and velocity tilt flatten into crisp 120ms opacity/border transitions; on coarse pointers, tapping any avatar locks its tilted tooltip open cleanly and tapping the stage background dismisses it.

## Imagery
100% original code-drawn geometric SVG character portraits and CSS optical glass surfaces — zero real photographs, zero stock images, and zero external URLs. Each of the 5 team members receives a bespoke layered SVG portrait combining a luminous radial studio backdrop gradient, distinct Bauhaus-inspired sculptural head/shoulder geometry, stylized minimal eyewear or architectural collar forms, soft specular glass dome highlight arc, and micro-textured dot sheen so every avatar feels curated and cohesive on pure white.

## Tone
Gallery-pure, tactile, porcelain-crisp, and physically weighted — like an architectural hardware object resting on sunlit studio paper.

---
— Prompt by VibeFather · https://vibefather.ai/t/magnetic-avatar-stack-tooltip · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
