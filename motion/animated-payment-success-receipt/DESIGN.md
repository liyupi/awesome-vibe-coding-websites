---
name: "Animated Payment Success Receipt"
rounded: "full"
colors:
  warm_linen_canvas: "#F6F3EC"
  thermal_cotton_paper: "#FFFDF8"
  warm_paper_shadow: "#E7E0D3"
  brushed_graphite_slot: "#1E2126"
  deep_slot_cavity: "#0D0F12"
  emerald_verified_ink: "#0F9D6E"
  mint_glow_halo: "#34D399"
  espresso_ink_black: "#181715"
  muted_thermal_slate: "#6B675E"
typography:
  hero_payment_amount_merchant_wordmark: { family: "Plus Jakarta Sans", weights: [600, 700, 800] }
  itemized_line_descriptions_popover_inputs_capsule_controls: { family: "Inter", weights: [400, 500, 600] }
  tabular_currency_figures_authorization_code_ink_seal_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh warm linen (#F6F3EC) pure studio stage with zero page scroll and zero permanent headers, sidebars, or footers. On 1440x900 desktop, the precision card-reader bezel (width ~460px, sleek architectural height ~88px with recessed discharge slit, tactile status LED, and subtle brushed aluminum bevel) sits cleanly above vertical center while the crisp serrated thermal paper receipt (width ~388px, extending gracefully to ~530px tall) hangs centered directly below it, occupying ~82% focal vertical balance with generous warm linen gallery breathing room on left and right. On 9:16 and 390x844 portrait mobile, the reader bezel scales gracefully to ~336px wide and the receipt to ~292px wide with >= 12px crisp tabular line items, zero clipped edges, and >= 76px bottom safe clearance above the compact bottom-right floating capsule (pinned 16px inset, <= 40px tall)."
radius: "18px machined rounded corners on the brushed-graphite card-reader housing with 999px recessed discharge slit and contactless wave rings; 4px clean top corners on the emerging receipt paper transitioning to crisp geometric triangular sawtooth serrations along the bottom tear edge; 999px pill corners on the emerald approval badge and bottom-right floating action capsule; 16px crisp corners on the Controls/Export popover; 8px on presets, inputs, and code tabs."
---

# Animated Payment Success Receipt — Design System

## Overview
A pure-stage, zero-chrome full-bleed warm linen (#F6F3EC) 60fps deterministic fintech payment confirmation motion block featuring an original precision brushed-graphite card-reader bezel (#1E2126), pulsing emerald contactless verification rings (#0F9D6E), and a tactile serrated thermal paper receipt (#FFFDF8) that glides smoothly downward to reveal itemized line entries, authorization code, procedural barcode, and a crisp angled emerald rubber-ink '[STAMP_TEXT]' (default 'PAID · VERIFIED') seal with spring paper recoil. At t = 0.00s, the machined reader bezel, emerald status indicator, and crisp thermal receipt displaying '[BRAND]' (default 'Kova Roasters') and bold tabular '[AMOUNT] · [STATUS_LABEL]' (default '$148.00 · APPROVED') are ALREADY heroically framed and razor-sharp—never opening on a blank canvas. Over a seamless 7.5-second deterministic loop exposed via window.__vfSeek(t), contactless rings pulse, tactile micro-stepped paper feed extends the receipt to full itemized reveal, the double-bordered ink seal stamps cleanly onto the lower-right corner with micro paper bounce, and the cycle resets cleanly into frame zero with zero empty frames. On initial load, only the live 60fps receipt stage occupying >= 82% focal dominance and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: Fintech founders, checkout product designers, e-commerce teams, indie SaaS makers, and motion directors crafting tactile payment confirmation moments.
- Tone: Warm tactile fintech precision — archival woven linen surface, precision-milled graphite hardware slot, crisp cotton thermal paper with serrated tear teeth, deep emerald verification ink, and subtle mechanical warmth.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Linen Canvas** `#F6F3EC` — Full-bleed 100dvh studio backdrop with delicate procedural woven linen fiber texture
- **Thermal Cotton Paper** `#FFFDF8` — Crisp matte serrated receipt paper sheet with subtle top-edge slot cast shadow and paper grain
- **Warm Paper Shadow** `#E7E0D3` — Soft ambient paper edge tint, micro-perforation divider dots, and receipt fold crease highlight
- **Brushed Graphite Slot** `#1E2126` — Precision-milled minimalist card-reader slot bezel housing with soft metallic chamfer specular highlights
- **Deep Slot Cavity** `#0D0F12` — Recessed receipt discharge opening casting a realistic grounded contact shadow across the emerging paper lip
- **Emerald Verified Ink** `#0F9D6E` — Contactless pulse wave rings, approved status badge, crisp checkmark icon, and angled rubber-ink 'PAID · VERIFIED' stamp
- **Mint Glow Halo** `#34D399` — Soft inner contactless wave highlight and active terminal readiness LED bloom
- **Espresso Ink Black** `#181715` — Bold tabular payment amount ('$148.00'), merchant wordmark, crisp itemized figures, and bottom-right floating capsule shell
- **Muted Thermal Slate** `#6B675E` — Secondary receipt metadata, itemized descriptions, subtotal/tax labels, and monospace authorization token

## Typography
- **Hero Payment Amount & Merchant Wordmark** — Plus Jakarta Sans (OFL), weights 600/700/800. Self-host the font files.
- **Itemized Line Descriptions, Popover Inputs & Capsule Controls** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Tabular Currency Figures, Authorization Code, Ink Seal & Code Drawer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh warm linen (#F6F3EC) pure studio stage with zero page scroll and zero permanent headers, sidebars, or footers. On 1440x900 desktop, the precision card-reader bezel (width ~460px, sleek architectural height ~88px with recessed discharge slit, tactile status LED, and subtle brushed aluminum bevel) sits cleanly above vertical center while the crisp serrated thermal paper receipt (width ~388px, extending gracefully to ~530px tall) hangs centered directly below it, occupying ~82% focal vertical balance with generous warm linen gallery breathing room on left and right. On 9:16 and 390x844 portrait mobile, the reader bezel scales gracefully to ~336px wide and the receipt to ~292px wide with >= 12px crisp tabular line items, zero clipped edges, and >= 76px bottom safe clearance above the compact bottom-right floating capsule (pinned 16px inset, <= 40px tall).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D tactile fintech stationery composition: subtle woven warm linen fiber background (#F6F3EC), precision brushed-graphite aluminum card-reader bezel (#1E2126) with linear specular rim lighting, pulsing emerald NFC/contactless arc waves (#0F9D6E), crisp serrated-tooth thermal paper sheet (#FFFDF8) with realistic top-slot ambient occlusion gradient, hairline dotted receipt dividers, procedural deterministic 1D barcode bars, and distressed-edge archival rubber-ink verification seal. Zero external photos, bitmaps, or real card network logos.

## Shapes
- Border radius: 18px machined rounded corners on the brushed-graphite card-reader housing with 999px recessed discharge slit and contactless wave rings; 4px clean top corners on the emerging receipt paper transitioning to crisp geometric triangular sawtooth serrations along the bottom tear edge; 999px pill corners on the emerald approval badge and bottom-right floating action capsule; 16px crisp corners on the Controls/Export popover; 8px on presets, inputs, and code tabs. (token: `full`)

## Components
- Full-Bleed Warm Linen Tactile Payment Receipt Stage (Fixed 100vw x 100dvh warm linen (#F6F3EC) container (overflow-hidden) centering the DPR-scaled HTML5 Canvas at >= 82% focal dominance across 1440x900 desktop and 390x844 portrait mobile (scaled ~336px reader + ~292px receipt with >= 12px line items and >= 76px bottom safe clearance above the compact capsule) and zero scroll.)
- Collapsed Bottom-Right Floating Action Capsule (Fixed bottom-4 right-4 z-30 wrapper with data-vf-stage-chrome, inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full, strictly <= 40px height and compact icon-only layout on 390x844 mobile with zero horizontal overflow.)
- On-Demand Receipt Customizer, Palette & Export Popover (Fixed bottom-16 right-4 z-40 dark-espresso popover (bg-[#181715]/96 backdrop-blur-2xl border border-[#FFFDF8]/14 rounded-2xl p-4 shadow-2xl text-[#FFFDF8]) wrapped in data-vf-stage-chrome with >= 36px touch targets.)
- On-Demand Multi-Engine Slide-Over Code Drawer (Fixed inset-y-0 right-0 z-40 flex flex-col bg-[#141311]/97 backdrop-blur-2xl border-l border-[#FFFDF8]/12 text-[#FFFDF8] with sticky tab switcher header and independently scrollable JetBrains Mono code viewport.)

## Do's and Don'ts
- Don't: NO permanent top header, NO permanent sidebar, NO permanent heavy bottom timeline deck, and NO page footer on initial load; the full-bleed warm linen (#F6F3EC) 100dvh stage must center the minimalist card-reader slot and serrated receipt at >= 82% focal dominance with only ONE collapsed bottom-right floating capsule (<= 40px tall) tagged with data-vf-stage-chrome.
- Don't: NEVER open on an empty linen canvas, blank card-reader slot, or unprinted hidden paper during t = 0.00s–1.20s: the brushed-graphite reader slot, pulsing emerald contactless ring, merchant wordmark, and bold '$148.00 · APPROVED' serrated paper receipt MUST already be vividly framed, razor-sharp, and legible at frame 0.
- Don't: NEVER leave an empty or blank canvas gap during the loop reset phase: smoothly transition the completed receipt while the incoming receipt emerges simultaneously so frame t = 7.50s matches frame t = 0.00s seamlessly.
- Don't: Render ZERO 'VibeFather' or 'Template by VibeFather' strings anywhere in the UI, floating capsule, canvas, popover, or copyable code snippets (omit [CREDIT] visually in this pure motion stage), and never use the phrase 'Vibe Motion' anywhere.
- Don't: Never reference real payment processors, banks, card networks, or commercial POS hardware silhouettes, and never display any calendar dates or years anywhere on the receipt or UI.
- Don't: No backend, remote API endpoints, analytics scripts, or external HTTP requests at runtime.
- Don't: Never include external CDN URLs (no fonts.googleapis, fonts.gstatic, unpkg, jsdelivr, or cdnjs links) anywhere in index.html, TypeScript source, or the copyable React/Motion, GSAP, and Plain HTML code tabs.
- Don't: Never use href='./' or bare directory links anywhere; use button elements or href='#' only for interactive actions.
- Don't: No source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Don't: Never autoplay Web Audio on initial page load; initialize AudioContext strictly after an explicit user click on the Audio Mute/Unmute toggle, with zero external .mp3/.wav files.
- Don't: Never hide elements with clip-path: inset(...) paired with IntersectionObserver; guarantee zero console errors, clean centered receipt proportions on 390x844 mobile with >= 12px itemized figures and >= 76px bottom clearance above the compact capsule, and zero horizontal overflow.

## Motion
- Pure deterministic 60fps seamless 7.5-second cycle (450 frames, speed-scalable 0.5x–2.0x) computed strictly from elapsed seconds t via renderReceiptFrame(ctx, w, h, t, config) and externally controllable via window.__vfSeek(t), pairing crisp micro-stepped thermal feed easing with physically damped spring recoil.
- CRITICAL FRAME-0 PRESENCE (0.00s–1.25s): NEVER open on an empty slot or blank linen! At t = 0.00s, the machined brushed-graphite card-reader slot AND a crisp, tactile serrated paper receipt are ALREADY emerged to 64% print depth—displaying the minimalist geometric merchant emblem, '[BRAND]' ('Kova Roasters'), bold tabular '[AMOUNT] · [STATUS_LABEL]' ('$148.00 · APPROVED') inside a crisp emerald badge, the first itemized line entry, and glowing emerald contactless wave arcs radiating rhythmically from the reader lip.
- Phase 2 — Tactile Micro-Stepped Thermal Paper Feed (1.25s–3.05s): Twin concentric emerald contactless rings settle into a crisp solid readiness LED as the thermal paper receipt glides smoothly downward with subtle micro-stepped roller increments from 64% to 100% extension, progressively revealing all three itemized line entries, dotted thermal perforation divider, tabular subtotal/service/total ledger, masked '[RECEIPT_CODE]' ('AUTH #8492-KV · CARD •••• 4019'), and a crisp deterministic 1D thermal barcode above the sawtooth serrated bottom edge.
- Phase 3 — Rubber-Ink Verification Seal Stamp (3.05s–4.50s): At t = 3.20s, an angled (-8 degree) double-bordered archival emerald ink stamp reading '[STAMP_TEXT]' ('PAID · VERIFIED') with a crisp vector checkmark lands cleanly onto the lower-right receipt body—compressing from 1.24x scale to 1.00x in 140ms with textured ink stipple micro-grain, triggering a subtle 3px damped vertical spring recoil across the hanging paper sheet and a quiet concentric emerald ring bloom.
- Phase 4 — Gallery Poise & Seamless Dual-Sheet Loop Reset (4.50s–7.50s): From 4.50s to 5.95s, the fully printed and verified receipt holds poised with delicate ambient light sheen grazing the graphite housing and crisp paper micro-elevation shadow. From 5.95s to 7.50s, the completed receipt cleanly detaches along its perforated top tear seam and drifts softly downward/fades out while the incoming crisp receipt smoothly glides out of the slot behind it so by t = 7.50s it matches frame t = 0.00s pixel-for-pixel with ZERO blank or empty frames. Under prefers-reduced-motion: reduce, pause deterministically at t = 4.90s (fully revealed receipt with crisp 'PAID · VERIFIED' seal) while scrubber, inputs, and exports remain fully functional.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D tactile fintech stationery composition: subtle woven warm linen fiber background (#F6F3EC), precision brushed-graphite aluminum card-reader bezel (#1E2126) with linear specular rim lighting, pulsing emerald NFC/contactless arc waves (#0F9D6E), crisp serrated-tooth thermal paper sheet (#FFFDF8) with realistic top-slot ambient occlusion gradient, hairline dotted receipt dividers, procedural deterministic 1D barcode bars, and distressed-edge archival rubber-ink verification seal. Zero external photos, bitmaps, or real card network logos.

## Tone
Warm tactile fintech precision — archival woven linen surface, precision-milled graphite hardware slot, crisp cotton thermal paper with serrated tear teeth, deep emerald verification ink, and subtle mechanical warmth.

---
— Prompt by VibeFather · https://vibefather.ai/t/animated-payment-success-receipt · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
