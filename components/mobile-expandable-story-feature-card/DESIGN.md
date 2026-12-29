---
name: "Mobile Expandable Story Feature Card"
rounded: "full"
colors:
  frosted_daylight_stage: "#F5F7FA"
  pure_editorial_sheet: "#FFFFFF"
  frosted_spotlight_veil: "#F8FAFC"
  midnight_sapphire_canvas: "#0F1D3A"
  cobalt_glass_accent: "#2563EB"
  sky_prism_glow: "#38BDF8"
  warm_apricot_flare: "#FB923C"
  ink_slate_primary: "#0F172A"
  editorial_slate_muted: "#64748B"
typography:
  editorial_display_accent_pull_quote: { family: "Instrument Serif", weights: [400] }
  card_headlines_ui_controls_story_body: { family: "Plus Jakarta Sans Variable", weights: [500, 600, 700] }
  ratings_numerals_pill_progress_code_drawer: { family: "JetBrains Mono", weights: [500, 600] }
spacing: "Viewport fills 100svh with pure #F5F7FA canvas, centered flex layout, 12px horizontal safety padding (px-3) so both the collapsed max-w-[366px] card and expanded max-w-[424px] sheet fit 390px mobile with 0px horizontal overflow. Collapsed card height 468px with generous 24px internal typography inset and 80px frosted bottom app bar. Expanded sheet caps at max-h-[min(740px,calc(100svh-32px))] with internal scroll container and 24px reading margins."
radius: "Collapsed editorial feature card 30px (rounded-[30px]), expanded editorial sheet 24px (rounded-[24px]), bespoke vector app icon 14px (rounded-[14px]), GET/OPEN pill 9999px, circular close button 9999px, feature highlight sub-cards 18px, corner Controls & Code pill 9999px, collapsible drawers 20px."
---

# Mobile Expandable Story Feature Card — Design System

## Overview
A pure zero-chrome standalone UI component stage presenting the [BRAND] Mobile Expandable Story Feature Card centered on a crisp light daylight studio backdrop (#F5F7FA). In its signature collapsed portrait state, the tactile rounded-[30px] editorial spotlight card combines bespoke layered geometric vector hero artwork, a tracked [STORY_KICKER] eyebrow, bold display headline [STORY_HEADLINE], and a frosted-glass lower bar featuring a geometric emblem for [BRAND] ([APP_CATEGORY]) alongside a morphing GET -> radial progress -> OPEN pill button. Tapping the card smoothly expands it via shared-element spring geometry into a full scrollable editorial story sheet containing a crisp close button, vertical rubber-band drag-down-to-dismiss physics, a 3-column rating/metrics strip, curated editorial story highlights, and an interactive share pill. All extra playground controls, copyable TSX code, and optional credit live strictly inside a compact fixed bottom-4 right-4 pill tagged with data-vf-stage-chrome.

- Audience: Mobile frontend engineers, editorial product designers, and design-system builders crafting shared-element card-to-sheet transitions and frosted glass consumer showcases.
- Tone: Frosted daylight editorial poise, lush geometric optical glass, smooth tactile consumer craft.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Frosted Daylight Stage** `#F5F7FA` — Pure uniform zero-chrome light studio backdrop across the full viewport
- **Pure Editorial Sheet** `#FFFFFF` — Expanded scrollable editorial article surface and crisp high-contrast overlay ink
- **Frosted Spotlight Veil** `#F8FAFC` — Translucent bottom app bar surface (rgba(255,255,255,0.84) + 24px blur) and highlight card inset fill
- **Midnight Sapphire Canvas** `#0F1D3A` — Deep editorial vector artwork base creating lush contrast beneath crisp white display typography
- **Cobalt Glass Accent** `#2563EB` — Primary interactive GET pill accent, radial download progress ring, and optical artwork highlight
- **Sky Prism Glow** `#38BDF8` — Luminous translucent acoustic wave rings and specular prism edge inside the bespoke hero SVG
- **Warm Apricot Flare** `#FB923C` — Warm editorial sunlit orb counterbalancing the cool cobalt geometric artwork
- **Ink Slate Primary** `#0F172A` — Primary app title, rating figures, and crisp expanded editorial article headings
- **Editorial Slate Muted** `#64748B` — Category tagline, metric sub-labels, body copy secondary tone, and drag hint cue

## Typography
- **Editorial Display Accent & Pull Quote** — Instrument Serif (OFL), weights 400. Self-host the font files.
- **Card Headlines, UI Controls & Story Body** — Plus Jakarta Sans Variable (OFL), weights 500/600/700. Self-host the font files.
- **Ratings Numerals, Pill Progress & Code Drawer** — JetBrains Mono (OFL), weights 500/600. Self-host the font files.

## Layout
- Spacing system: Viewport fills 100svh with pure #F5F7FA canvas, centered flex layout, 12px horizontal safety padding (px-3) so both the collapsed max-w-[366px] card and expanded max-w-[424px] sheet fit 390px mobile with 0px horizontal overflow. Collapsed card height 468px with generous 24px internal typography inset and 80px frosted bottom app bar. Expanded sheet caps at max-h-[min(740px,calc(100svh-32px))] with internal scroll container and 24px reading margins.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% original code-drawn geometric vector editorial hero artwork (layered midnight-sapphire canvas, translucent sky-blue concentric acoustic wave arcs, warm apricot solar lens bloom, frosted glass diagonal prism facets, and matching rounded-square geometric app emblem). Zero photographs, zero remote assets, zero fake phone frames.

## Shapes
- Border radius: Collapsed editorial feature card 30px (rounded-[30px]), expanded editorial sheet 24px (rounded-[24px]), bespoke vector app icon 14px (rounded-[14px]), GET/OPEN pill 9999px, circular close button 9999px, feature highlight sub-cards 18px, corner Controls & Code pill 9999px, collapsible drawers 20px. (token: `full`)

## Components
- Pure Daylight Studio Stage & Expandable Story Feature Card (Full-viewport min-h-screen w-full bg-[#F5F7FA] flex items-center justify-center px-3 sm:px-6 py-6 overflow-x-hidden relative. Collapsed card w-full max-w-[366px] h-[468px] rounded-[30px] overflow-hidden shadow-[0_28px_64px_-22px_rgba(15,23,42,0.22),0_6px_18px_-6px_rgba(15,23,42,0.08)] border border-white/70 cursor-pointer relative select-none. Expanded sheet w-full max-w-[424px] max-h-[min(740px,calc(100svh-32px))] rounded-[24px] bg-white shadow-[0_36px_84px_-20px_rgba(15,23,42,0.28)] border border-[#E2E8F0] flex flex-col overflow-hidden relative z-20. Guarantees 0px horizontal overflow at both 390x844 mobile and 1440x900 desktop.)
- Corner Controls & Code Pill (data-vf-stage-chrome) (Fixed outer wrapper at fixed bottom-4 right-4 z-50 with exact attribute data-vf-stage-chrome. Compact 40px rounded-full bg-white/92 backdrop-blur-md border border-[#E2E8F0] shadow-[0_8px_24px_-6px_rgba(15,23,42,0.12)] text-[#0F172A]. Collapsible drawers anchored at absolute bottom-12 right-0 with widths w-[min(324px,calc(100vw-32px))] (Controls) and w-[min(460px,calc(100vw-32px))] (Code), max-h-[72vh] overflow-y-auto, guaranteeing 0px overflow on 390px mobile. Outside click or Escape dismisses active drawer.)

## Do's and Don'ts
- Don't: No outer page headers, hero headlines, marketing blurbs, permanent sidebars, or visible stage footers outside the compact bottom-right data-vf-stage-chrome pill and its collapsible Controls drawer.
- Don't: Never draw a fake smartphone hardware frame, device bezel, notch, dynamic island, status bar clock, or battery icon around the editorial card.
- Don't: Never include any real app marketplace, device maker, or mobile OS brand names or trademarks (no Apple, App Store, iOS, Google Play, or Android anywhere in copy, labels, aria text, or code).
- Don't: Always pin the floating Controls & Code pill strictly at fixed bottom-4 right-4 with the exact HTML attribute data-vf-stage-chrome on its outer wrapper, keeping both drawers closed by default on load.
- Don't: Place the optional [CREDIT] link strictly inside the bottom of the collapsible Controls drawer (within data-vf-stage-chrome), never directly on the light daylight studio stage.
- Don't: No calendar dates or years anywhere in UI copy, ratings metadata, or code snippets.
- Don't: No backend, no external APIs, no CDN scripts or fonts, no external image requests, and no external audio files; draw all hero editorial art in local SVG and synthesize subtle audio via Web Audio API only after first user gesture.
- Don't: No competitor names anywhere in copy, comments, or metadata.
- Don't: No source maps in production build (build.sourcemap: false) and always use relative asset base path (base: './').
- Don't: Ensure 0px horizontal overflow at both 1440x900 desktop and 390x844 mobile viewports, and ensure the collapsed editorial feature card renders immediately visible on load without hiding behind IntersectionObserver triggers.
- Don't: Respect prefers-reduced-motion across shared-element expansion, rubber-band drag scaling, GET radial progress animation, and ambient vector prism shimmer.

## Motion
- Tactile press detent: pressing the collapsed feature card gently compresses scale to 0.972 over 140ms ease-out before launching expansion on release.
- Shared-element spring morph: tapping the card smoothly animates width, height, border-radius (30px -> 24px), shadow elevation, and hero artwork proportions over 420ms cubic-bezier(0.22, 1, 0.36, 1) while fading in the scrollable editorial body with a 90ms stagger.
- Drag-down rubber-band dismiss: vertical pointer dragging downward from the top of the expanded sheet smoothly scales the sheet (1 -> 0.88) and pulls a subtle progress indicator toward dismiss threshold (96px), springing cleanly back to the collapsed card on release or rebounding smoothly if cancelled.
- GET -> progress ring -> OPEN pill morph: clicking 'GET' transitions the pill width to a 34px circular SVG radial progress ring sweeping 0% -> 100% over 1100ms, then springs outward into an 'OPEN' pill with an emerald checkmark flash.
- Subtle ambient vector prism drift: gentle 12s breathing radial light glow and subtle acoustic ring shimmer inside the hero SVG artwork.
- Under prefers-reduced-motion: reduce, spring expansion, ambient prism drift, and drag scaling degrade cleanly to crisp instant opacity/state transitions.

## Imagery
100% original code-drawn geometric vector editorial hero artwork (layered midnight-sapphire canvas, translucent sky-blue concentric acoustic wave arcs, warm apricot solar lens bloom, frosted glass diagonal prism facets, and matching rounded-square geometric app emblem). Zero photographs, zero remote assets, zero fake phone frames.

## Tone
Frosted daylight editorial poise, lush geometric optical glass, smooth tactile consumer craft.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-expandable-story-feature-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
