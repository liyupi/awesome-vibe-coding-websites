---
name: "Live Concert Seat Ticket Mini-App"
rounded: "none"
colors:
  stage_void: "#06080E"
  obsidian_shell: "#0B0F1A"
  acoustic_slate: "#12192A"
  truss_border: "#24304B"
  electric_indigo: "#6366F1"
  vip_sovereign_gold: "#F5B942"
  acoustic_cyan: "#22D3EE"
  pulse_coral: "#F43F5E"
  stage_white: "#F8FAFC"
  soundboard_muted: "#94A3B8"
typography:
  display: { family: "Space Grotesk", weights: [500, 600, 700] }
  body: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  mono: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Tight native-mobile rhythm inside the app (16px horizontal gutter, 12px card gaps, 44px minimum touch targets on every button, tab, and pill); balanced 32px desktop studio stage gap separating the framed mobile viewport from the companion scenario rail."
radius: "36px outer studio viewport corners on desktop (0px edge-to-edge on mobile <=640px), 20px for ticket pass cards and bottom sheets, 14px for interactive sub-cards, 9999px for tier filter pills and countdown badges."
---

# Live Concert Seat Ticket Mini-App — Design System

## Overview
An interactive mobile-first live concert arena seat picker, stage sightline simulator, timed checkout drawer, and dynamic holographic e-ticket wallet mini-app for [BRAND], featuring [SHOW_TITLE] by [ARTIST_NAME] at [VENUE_NAME]. Runs edge-to-edge on mobile phones and inside a sleek framed studio showcase stage with live scenario controls on desktop.

- Audience: Live music fans booking arena seats on mobile devices, and product designers or developers prototyping high-craft ticketing mini-programs.
- Tone: Precision concert-tech, atmospheric, crisp, high-contrast nocturnal energy; short scannable labels, tabular figures, zero filler or hype.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Stage Void** `#06080E` — Desktop studio canvas and deep backdrop
- **Obsidian Shell** `#0B0F1A` — Mobile mini-app primary canvas surface
- **Acoustic Slate** `#12192A` — Elevated ticket cards, map viewport, and bottom sheets
- **Truss Border** `#24304B` — 1px hairline dividers, card rims, and desktop viewport frame border
- **Electric Indigo** `#6366F1` — Primary interactive action, Floor tier, and active navigation glow
- **VIP Sovereign Gold** `#F5B942` — VIP Pit tier accent, priority gate badges, and holographic highlight
- **Acoustic Cyan** `#22D3EE` — Club tier, live QR security scan pulse, and sightline beam telemetry
- **Pulse Coral** `#F43F5E` — Upper Deck tier, low-time hold urgency warning, and live seat-drop tags
- **Stage White** `#F8FAFC` — High-contrast headings and primary body ink
- **Soundboard Muted** `#94A3B8` — Secondary metadata, row labels, and helper captions

## Typography
- **display** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **body** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **mono** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Tight native-mobile rhythm inside the app (16px horizontal gutter, 12px card gaps, 44px minimum touch targets on every button, tab, and pill); balanced 32px desktop studio stage gap separating the framed mobile viewport from the companion scenario rail.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% bespoke code-drawn vector SVG and Canvas artwork: curved multi-tier arena seating bowl with illuminated stage rig, perspective stage sightline simulator with volumetric light beams, locally computed deterministic vector QR matrix with holographic foil overlay, and an architectural concourse gate map. Zero external images or network requests.

## Shapes
- Border radius: 36px outer studio viewport corners on desktop (0px edge-to-edge on mobile <=640px), 20px for ticket pass cards and bottom sheets, 14px for interactive sub-cards, 9999px for tier filter pills and countdown badges. (token: `none`)

## Components
- Responsive Dual-Stage App Shell (Mobile <=640px: flex column h-[100dvh] w-full overflow-x-hidden bg-[#0B0F1A] with sticky 60px top header, scrollable main viewport, sticky bottom checkout bar (when seats selected on Seats tab), and 68px bottom tab bar. Desktop >640px: centered flex/grid studio stage min-h-screen items-center justify-center gap-10 px-8 py-6.)
- Interactive SVG Arena Seating Map (Seats Tab — Default) (Vertical stack inside the mobile viewport: tier filter pill bar, 330px tall interactive SVG map stage with touch-action pan/zoom controls and legend row (Available / Selected / Sold / ADA), compact selected-seat ribbon, and docked bottom checkout bar right above the tab bar.)
- Stage Sightline Simulator (Sightline Tab) (Full-width 16:10 rounded-2xl dark stage simulator viewport at top, compact lighting cue pills, 5-pill section selector strip, 3-column tabular telemetry cards, and section acoustics summary card with primary action button.)
- Timed Seat Lock & Checkout Bottom Sheet (Bottom-anchored rounded-t-[24px] dark slate sheet (#12192A) with drag handle indicator, scrollable order summary body, and sticky bottom confirm action button inside the mobile shell container.)
- Dynamic Holographic QR Ticket Wallet & Friend Transfer Drawer (Passes Tab) (Vertical mobile wallet view with pass pager header, centerpiece holographic perforated ticket card (subtle semicircular ticket notches on left/right edges), twin action buttons, and an overlay slide-up Friend Transfer Drawer.)
- Venue Concourse & Night Guide (Venue Tab) (Stacked compact mobile cards with 12px gaps, interactive SVG gate diagram at top, checkable list rows with >=44px hit height, and compact 2-column policy tiles.)

## Do's and Don'ts
- Don't: No real ticketing brands, messaging super-apps, venues, artists, or commercial trademark names anywhere in code, copy, or comments.
- Don't: No recognizable commercial smartphone hardware silhouettes, dynamic-island notches, physical side buttons, or proprietary OS status bar clones on the desktop showcase frame — keep the desktop frame a clean minimal anodized studio viewport enclosure.
- Don't: No outer frame, bezel, or padding on mobile viewports (<=640px): mobile must render edge-to-edge native full-bleed with zero horizontal overflow at 390x844.
- Don't: No calendar dates or years anywhere in visible UI copy (use timeless session phrasing such as 'Tonight · Doors 19:00 · Show 20:30' or 'Weekend Main Set').
- Don't: No backend, no external API calls, no external QR generation endpoints, no CDN fonts, and no remote image hotlinks.
- Don't: No source maps in production build (build.sourcemap: false) and keep dist/ well under 20 MB.
- Don't: No empty initial states: pre-populate 2 selected seats, an active countdown lock, and 2 active wallet passes on first load.
- Don't: Never hide visible sections with clip-path or opacity:0 waiting on IntersectionObserver; all content renders immediately visible and respects prefers-reduced-motion.
- Don't: No mention of VibeFather or any competitor product inside the site copy except the optional [CREDIT] footer link.

## Motion
- Spring-eased slide-up bottom sheets (cubic-bezier(0.22, 1, 0.36, 1), 280ms) for checkout and friend transfer drawers with dimmed backdrop blur.
- Smooth CSS transform zoom and drag pan on the SVG arena seating bowl plus subtle scale-pop detent when toggling seats.
- Pointer-driven and gently breathing holographic foil gradient sweep (indigo -> cyan -> gold) across the active e-ticket card, plus a continuous 2.4s horizontal security scan shimmer over the local vector QR code.
- Animated stage spotlight beams inside the SVG sightline simulator that smoothly re-angle whenever the user switches sections or lighting cues.
- All continuous loops and transitions disable cleanly under prefers-reduced-motion: reduce.

## Imagery
100% bespoke code-drawn vector SVG and Canvas artwork: curved multi-tier arena seating bowl with illuminated stage rig, perspective stage sightline simulator with volumetric light beams, locally computed deterministic vector QR matrix with holographic foil overlay, and an architectural concourse gate map. Zero external images or network requests.

## Tone
Precision concert-tech, atmospheric, crisp, high-contrast nocturnal energy; short scannable labels, tabular figures, zero filler or hype.

---
— Prompt by VibeFather · https://vibefather.ai/t/live-concert-seat-ticket-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
