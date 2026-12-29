---
name: "Floating 3D App Reviews Reveal"
rounded: "full"
colors:
  obsidian_aurora_void: "#060912"
  midnight_sapphire_mist: "#111B33"
  frosted_prism_glass: "#162038"
  specular_rim_frost: "#7DD3FC"
  aurora_electric_indigo: "#6366F1"
  aurora_luminous_cyan: "#22D3EE"
  aurora_violet_bloom: "#A855F7"
  molten_five_star_gold: "#FBBF24"
  incandescent_star_cream: "#FEF3C7"
  optical_crisp_white: "#F8FAFC"
  muted_glass_slate: "#94A3B8"
typography:
  testimonial_quotes_aggregate_rating_headline: { family: "Plus Jakarta Sans", weights: [500, 600, 700, 800] }
  reviewer_attribution_badges_popover_controls: { family: "Inter", weights: [400, 500, 600] }
  verified_maker_metrics_timecode_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh deep obsidian-aurora (#060912) stage with zero page scroll and zero permanent headers/sidebars/footers. On 1440x900 desktop, the glowing aggregate rating badge sits crisply at upper-center (~12% from top) above a wide 3D perspective carousel occupying ~88% width and ~64% height dead-center (active center glass card ~520px wide flanked by two angled 3D side cards in perspective depth) plus minimalist carousel progress pills softly beneath; on 9:16 and 390x844 mobile portrait, the aggregate badge and active tall glass testimonial card scale generously (~88% viewport width) with subtle peeking rear cards layered behind in Z-depth, crisp >= 13px quote copy, and >= 72px bottom clearance above the compact floating capsule. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall)."
radius: "26px precision optical corner radius on the 3D frosted glass testimonial cards (20px on mobile); 999px full capsule on the glowing aggregate rating badge ('4.98 ★ · 14,200 Makers'), verified role chips, carousel indicator pills, and the bottom-right floating capsule; 16px on the Controls/Export popover; 10px on palette swatches, inputs, and code tabs."
---

# Floating 3D App Reviews Reveal — Design System

## Overview
A pure-stage, zero-chrome full-bleed deep obsidian-aurora (#060912) 60fps deterministic SaaS social-proof motion block showcasing a 3D perspective carousel of three translucent frosted-glass testimonial cards floating beneath a glowing aggregate rating badge ([RATING_BADGE], '4.98 ★ · 14,200 Makers') for fictional product [BRAND] ('Vireo'). At t = 0.00s, the complete 3D carousel composition is ALREADY grandly framed, luminous, and sharply legible—featuring the centered hero testimonial card ([REVIEW_1_QUOTE]) angled gracefully between two recessed flanking glass cards in perspective depth, golden five-star fills gleaming crisply, specular glass rim light catching the beveled top edge, and soft sapphire-violet aurora clouds glowing behind. Across a seamless 8.0-second deterministic loop exposed via window.__vfSeek(t), the camera glides smoothly across all 3 fictional reviewer spotlights (Nadia Kovac, Devon Takahashi, Soraia Mendes), igniting golden five-star fills sequentially with crisp crystalline specular glints and sweeping edge light across each active card before cycling invisibly back to t = 0.00s. On initial load, only the live 60fps 3D glass review stage occupying >= 82% focal dominance and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: SaaS founders, growth marketers, product designers, and indie makers producing high-converting social-proof trailers, hero loops, and launch reels.
- Tone: Luminous obsidian-aurora clarity, optical glass luxury, and high-trust social proof — deep midnight depth contrasted with frosted glass refraction, electric aurora luminescence, and warm molten five-star gold.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Aurora Void** `#060912` — Full-bleed 100dvh studio canvas ground surrounding the floating 3D glass carousel
- **Midnight Sapphire Mist** `#111B33` — Deep atmospheric aurora underglow and subtle glass card shadow anchor
- **Frosted Prism Glass** `#162038` — Translucent dark frosted-glass testimonial card body fill with optical depth gradient
- **Specular Rim Frost** `#7DD3FC` — 1px luminous upper bevel edge highlight, sweeping glass sheen, and active pill outline
- **Aurora Electric Indigo** `#6366F1` — Left-to-center drifting volumetric aurora ribbon behind the 3D carousel
- **Aurora Luminous Cyan** `#22D3EE` — Right-hand aurora refraction bloom, verified maker dot, and active Controls accent
- **Aurora Violet Bloom** `#A855F7` — Soft rear harmonic light cloud adding glass refraction contrast behind angled cards
- **Molten Five-Star Gold** `#FBBF24` — Sequential igniting 5-star fill polygons, glowing aggregate rating star, and micro-glint sparks
- **Incandescent Star Cream** `#FEF3C7` — High-luminance star core highlight and diagonal glass specular flash peak
- **Optical Crisp White** `#F8FAFC` — High-contrast Plus Jakarta Sans testimonial quotes, aggregate rating numbers, and reviewer names
- **Muted Glass Slate** `#94A3B8` — Reviewer role subtitles, verified maker metadata, and secondary popover captions

## Typography
- **Testimonial Quotes & Aggregate Rating Headline** — Plus Jakarta Sans (OFL), weights 500/600/700/800. Self-host the font files.
- **Reviewer Attribution, Badges & Popover Controls** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Verified Maker Metrics, Timecode & Code Drawer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh deep obsidian-aurora (#060912) stage with zero page scroll and zero permanent headers/sidebars/footers. On 1440x900 desktop, the glowing aggregate rating badge sits crisply at upper-center (~12% from top) above a wide 3D perspective carousel occupying ~88% width and ~64% height dead-center (active center glass card ~520px wide flanked by two angled 3D side cards in perspective depth) plus minimalist carousel progress pills softly beneath; on 9:16 and 390x844 mobile portrait, the aggregate badge and active tall glass testimonial card scale generously (~88% viewport width) with subtle peeking rear cards layered behind in Z-depth, crisp >= 13px quote copy, and >= 72px bottom clearance above the compact floating capsule. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D obsidian-aurora social-proof showcase: layered multi-frequency sapphire-indigo-cyan-violet volumetric aurora ribbons, fine subtle starfield depth bokeh, frosted translucent dark glass cards with multi-stop vertical glass luminance, beveled 1px specular rim strokes, sweeping diagonal edge sheen, crisp geometric duotone monogram avatars (no photos or faces), sculpted 5-point golden star polygons with radial ignition halos, and glowing aggregate rating pill. Zero external images, bitmaps, or real app store logos.

## Shapes
- Border radius: 26px precision optical corner radius on the 3D frosted glass testimonial cards (20px on mobile); 999px full capsule on the glowing aggregate rating badge ('4.98 ★ · 14,200 Makers'), verified role chips, carousel indicator pills, and the bottom-right floating capsule; 16px on the Controls/Export popover; 10px on palette swatches, inputs, and code tabs. (token: `full`)

## Components
- Full-Bleed Obsidian-Aurora 60fps 3D Glass Reviews Stage (Fixed 100vw x 100dvh deep obsidian-aurora (#060912) container (overflow-hidden) centering the DPR-scaled HTML5 Canvas at >= 82% focal dominance across 1440x900 desktop and 390x844 portrait mobile (with >= 13px legible quote copy and >= 72px bottom clearance above the compact capsule) and zero scroll.)
- Collapsed Bottom-Right Floating Action Capsule (Fixed bottom-4 right-4 z-30 wrapper with data-vf-stage-chrome, inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full, strictly <= 40px height and compact icon-only layout on 390x844 mobile with zero horizontal overflow.)
- On-Demand Reviews Presets, Scrubber & Export Popover (Fixed bottom-16 right-4 z-40 frosted obsidian-glass panel (bg-[#0C1222]/96 backdrop-blur-2xl border border-[#7DD3FC]/20 rounded-2xl p-4 shadow-2xl) wrapped in data-vf-stage-chrome with >= 36px touch targets.)
- On-Demand Multi-Engine Slide-Over Code Drawer (Fixed inset-y-0 right-0 z-40 flex flex-col bg-[#080C18]/96 backdrop-blur-2xl border-l border-[#7DD3FC]/18 with sticky tab switcher header and independently scrollable JetBrains Mono code viewport.)

## Do's and Don'ts
- Don't: NO permanent top header, NO permanent sidebar, NO permanent heavy bottom timeline deck, and NO page footer on initial load; the full-bleed deep obsidian-aurora (#060912) 100dvh stage must center the 3D frosted glass testimonial carousel and aggregate badge at >= 82% focal dominance with only ONE collapsed bottom-right floating capsule (<= 40px tall) tagged with data-vf-stage-chrome.
- Don't: NEVER open on an empty dark canvas or invisible cards during t = 0.00s–0.80s: at t = 0.00s, the glowing aggregate badge ('4.98 ★ · 14,200 Makers') and all 3 translucent 3D glass testimonial cards MUST already be grandly framed, brightly illuminated, and 100% readable.
- Don't: Render ZERO 'VibeFather' or 'Template by VibeFather' strings anywhere in the UI, floating capsule, canvas, popover, or copyable code snippets (omit [CREDIT] visually in this pure motion stage), and never use the phrase 'Vibe Motion' anywhere.
- Don't: Never use real app stores, review platforms, software brands, or real people's names or portraits (no Apple App Store, Google Play, Product Hunt, G2, Trustpilot, Stripe, Linear, Figma, Notion), and never display any calendar dates or years anywhere.
- Don't: No backend, remote API endpoints, analytics scripts, or external HTTP requests at runtime.
- Don't: Never include external CDN URLs (no fonts.googleapis, fonts.gstatic, unpkg, jsdelivr, or cdnjs links) anywhere in index.html, TypeScript source, or the copyable React/Motion, GSAP, and Plain HTML code tabs.
- Don't: Never use href='./' or bare directory links anywhere; use button elements or href='#' only for interactive actions.
- Don't: No source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Don't: Never autoplay Web Audio on initial page load; initialize AudioContext strictly after an explicit user click on the Audio Mute/Unmute toggle, with zero external .mp3/.wav files.
- Don't: Never hide elements with clip-path: inset(...) paired with IntersectionObserver; guarantee zero console errors, crisp centered mobile portrait framing at 390x844 with >= 13px quote copy and >= 72px bottom clearance above the compact capsule, and zero horizontal overflow.

## Motion
- Pure deterministic 60fps seamless 8.0-second cycle (480 frames, speed-scalable 0.5x–2.0x) computed strictly from elapsed seconds t via renderReviewsFrame(ctx, w, h, t, config) and externally controllable via window.__vfSeek(t) so every 3D carousel orbital angle, aurora wave phase, specular edge sweep, and golden star ignition frame is 100% pixel-reproducible.
- CRITICAL FRAME-0 PRESENCE (0.00s–0.80s): NEVER open on an empty dark void or unlit cards! At t = 0.00s, the glowing aggregate badge ('4.98 ★ · 14,200 Makers' + [BRAND] mark) and all 3 translucent frosted-glass testimonial cards in 3D perspective are ALREADY grandly framed, brightly lit, and 100% legible—with Card 1 (Nadia Kovac) centered in crisp focus, its first four stars glowing warm Molten Five-Star Gold (#FBBF24) as the fifth star finishes igniting with a crisp diamond glint, and a subtle cyan-indigo aurora veil breathing gently behind the glass.
- Smooth 3D Carousel Camera Glide & Specular Edge Sweep (3 equal 2.667s beats across 8.0s): During each reviewer spotlight hold (first ~62% of each beat), the active glass card levitates gently (+/- 4px) while a diagonal Specular Rim Frost (#7DD3FC) edge sheen glides smoothly along its upper chamfered glass border and subtle bokeh starlight sparkles drift in depth. During the transition phase (final ~38% of each beat), the 3-card elliptical 3D orbit rotates effortlessly with cubic-bezier ease-in-out and true painter's depth sorting, banking each card realistically in 3D perspective yaw while bringing the next reviewer spotlight cleanly into front-center lock.
- Sequential Five-Star Golden Ignition: As each card glides into front-center spotlight, its 5 crisp beveled star polygons ignite sequentially left-to-right at 110ms staggered intervals—each star springing from 0.72x to 1.14x to 1.00x scale with a brief warm radial Molten Five-Star Gold (#FBBF24) halo burst and four-point Incandescent Star Cream (#FEF3C7) glint flare, while the glowing aggregate rating badge above pulses subtly in harmonic resonance.
- Seamless periodic wrap & reduced-motion fallback: Because the 3-card orbit completes exactly one full 360° cycle across 8.00s (3 x 2.6667s) and aurora trigonometric waves use integer periods over 8.0s, frame 480 wraps seamlessly to frame 0 with zero jump. Under prefers-reduced-motion: reduce, pause deterministically at the iconic gleaming showcase frame (t = 0.45s, Card 1 centered with all 5 golden stars fully lit and flanked cleanly by Cards 2 and 3) while click-to-advance, scrubbing, presets, and exports remain fully interactive.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D obsidian-aurora social-proof showcase: layered multi-frequency sapphire-indigo-cyan-violet volumetric aurora ribbons, fine subtle starfield depth bokeh, frosted translucent dark glass cards with multi-stop vertical glass luminance, beveled 1px specular rim strokes, sweeping diagonal edge sheen, crisp geometric duotone monogram avatars (no photos or faces), sculpted 5-point golden star polygons with radial ignition halos, and glowing aggregate rating pill. Zero external images, bitmaps, or real app store logos.

## Tone
Luminous obsidian-aurora clarity, optical glass luxury, and high-trust social proof — deep midnight depth contrasted with frosted glass refraction, electric aurora luminescence, and warm molten five-star gold.

---
— Prompt by VibeFather · https://vibefather.ai/t/floating-3d-app-reviews-reveal · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
