---
name: "MiniApp Floating Cart Capsule Drawer"
rounded: "full"
colors:
  warm_alabaster_stage: "#F6F3EC"
  porcelain_sheet_surface: "#FFFDFA"
  warm_stone_border: "#E7E1D6"
  obsidian_capsule: "#171513"
  charcoal_progress_well: "#27231F"
  citrus_gold_cta: "#F4B426"
  deep_espresso_ink: "#1C1917"
  muted_umber: "#6F675E"
  herb_sage_unlock: "#2B8A5B"
typography:
  ui_headings_product_chips_checkout_cta: { family: "Plus Jakarta Sans Variable", weights: [500, 600, 700] }
  rolling_price_odometer_badges_code_drawer: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "Viewport fills 100svh with pure #F6F3EC warm alabaster canvas, centered flex column, 12px horizontal safety padding (px-3) so the max-w-[396px] interactive cluster fits 390px mobile with 0px horizontal overflow. Quick-add shelf sits 20px above the capsule/sheet container using a balanced 3-column grid (gap-2.5) with crisp compact cards. Obsidian capsule maintains 64px height with 14px horizontal padding, 44px circular bag emblem, and >=44px touch target on the Checkout pill."
radius: "Obsidian floating cart capsule 9999px (full stadium pill when collapsed; seamlessly morphing top corners to rounded-b-[28px] rounded-t-[20px] or docked cleanly beneath a rounded-t-[28px] sheet when expanded), quick-add product chips 20px (rounded-[20px]), Checkout CTA 9999px, stepper buttons 9999px, corner Controls & Code bar 9999px, collapsible drawers 20px."
---

# MiniApp Floating Cart Capsule Drawer — Design System

## Overview
A pure zero-chrome standalone UI component stage presenting the [BRAND] MiniApp Floating Cart Capsule Drawer centered on a warm alabaster studio backdrop (#F6F3EC). Above a sculpted high-contrast obsidian cart capsule (#171513) float 3 tactile quick-add mini product chips that fire smooth quadratic Bezier parabolic dot-fly animations into the shopping bag badge on tap. The obsidian capsule houses an integrated free-delivery progress ribbon toward [FREE_DELIVERY_THRESHOLD], a bouncing item-count badge, a vertically rolling tabular-nums price odometer, and a citrus-gold (#F4B426) [CHECKOUT_CTA] pill button. Clicking the capsule body smoothly expands a scrollable warm-porcelain item stepper drawer directly above the docked capsule, with full quantity controls, empty-bag recovery, inline checkout confirmation state, and optional procedural Web Audio micro-clicks. All playground triggers, TSX code export, and optional credit reside strictly inside a compact fixed bottom-4 right-4 pill tagged with data-vf-stage-chrome.

- Audience: Mobile commerce engineers, product designers, and mini-program teams crafting tactile add-to-bag physics, animated price counters, and expandable checkout sheets.
- Tone: Warm humanist tactile minimalism — calm alabaster paper surface, crisp obsidian mass, and inviting citrus-gold action warmth.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Alabaster Stage** `#F6F3EC` — Pure uniform zero-chrome warm alabaster studio backdrop across the full viewport
- **Porcelain Sheet Surface** `#FFFDFA` — Quick-add mini product chips and expanding cart stepper sheet surface with crisp warm hairline border
- **Warm Stone Border** `#E7E1D6` — 1px hairline strokes framing quick-add chips, stepper controls, and subtle sheet dividers
- **Obsidian Capsule** `#171513` — High-contrast matte obsidian floating cart capsule and bag badge housing
- **Charcoal Progress Well** `#27231F` — Integrated free-delivery threshold ribbon and progress bar track above the obsidian pill
- **Citrus Gold CTA** `#F4B426` — Primary tactile accent for the Checkout pill CTA, parabolic flying dots, live item count badge, and progress fill
- **Deep Espresso Ink** `#1C1917` — Primary high-contrast headings, product chip names, stepper numerals, and ink on Citrus Gold button
- **Muted Umber** `#6F675E` — Product flavor sub-labels, delivery fee caption, and quiet secondary metadata
- **Herb Sage Unlock** `#2B8A5B` — Unlocked free-delivery progress fill, emerald check badge, and order-placed confirmation accent

## Typography
- **UI Headings, Product Chips & Checkout CTA** — Plus Jakarta Sans Variable (OFL), weights 500/600/700. Self-host the font files.
- **Rolling Price Odometer, Badges & Code Drawer** — JetBrains Mono (OFL), weights 500/600/700. Self-host the font files.

## Layout
- Spacing system: Viewport fills 100svh with pure #F6F3EC warm alabaster canvas, centered flex column, 12px horizontal safety padding (px-3) so the max-w-[396px] interactive cluster fits 390px mobile with 0px horizontal overflow. Quick-add shelf sits 20px above the capsule/sheet container using a balanced 3-column grid (gap-2.5) with crisp compact cards. Obsidian capsule maintains 64px height with 14px horizontal padding, 44px circular bag emblem, and >=44px touch target on the Checkout pill.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% original code-drawn geometric vector culinary icons (minimalist layered cardamom pastry swirl, iced citrus glass with straw, rosemary olive focaccia tile, warm shopping bag emblem) paired with tactile warm porcelain and matte obsidian elevation shadows. Zero photographs, zero remote assets, zero fake device bezels.

## Shapes
- Border radius: Obsidian floating cart capsule 9999px (full stadium pill when collapsed; seamlessly morphing top corners to rounded-b-[28px] rounded-t-[20px] or docked cleanly beneath a rounded-t-[28px] sheet when expanded), quick-add product chips 20px (rounded-[20px]), Checkout CTA 9999px, stepper buttons 9999px, corner Controls & Code bar 9999px, collapsible drawers 20px. (token: `full`)

## Components
- Pure Warm Alabaster Stage & Floating Cart Capsule Drawer (Full-viewport min-h-screen w-full bg-[#F6F3EC] flex items-center justify-center px-3 sm:px-6 py-8 overflow-x-hidden relative. Centered interactive cluster w-full max-w-[396px] flex flex-col gap-5. Quick-add chips shelf uses grid-cols-3 gap-2.5 with rounded-[20px] bg-[#FFFDFA] border border-[#E7E1D6] p-2.5 shadow-[0_6px_18px_-8px_rgba(28,25,23,0.09)]. Cart unit combines an expandable rounded-t-[28px] bg-[#FFFDFA] border border-[#E7E1D6] shadow-[0_24px_56px_-18px_rgba(28,25,23,0.16)] cleanly seated over the sculpted bg-[#171513] obsidian capsule with shadow-[0_22px_48px_-12px_rgba(23,21,19,0.42),inset_0_1px_0_rgba(255,255,255,0.09)]. Guaranteed 0px horizontal overflow at both 390x844 mobile and 1440x900 desktop.)
- Corner Controls & Code Pill (data-vf-stage-chrome) (Fixed outer wrapper at fixed bottom-4 right-4 z-50 with exact attribute data-vf-stage-chrome. Compact 40px rounded-full bg-[#FFFDFA]/95 backdrop-blur-md border border-[#E2DACD] shadow-[0_8px_24px_-6px_rgba(28,25,23,0.14)] text-[#1C1917]. Collapsible drawers positioned at absolute bottom-12 right-0 with widths w-[min(324px,calc(100vw-32px))] (Controls) and w-[min(460px,calc(100vw-32px))] (Code), max-h-[72vh] overflow-y-auto, guaranteeing 0px overflow on 390px mobile. Outside click or Escape dismisses active drawer.)

## Do's and Don'ts
- Don't: No outer page headers, hero headlines, marketing blurbs, permanent sidebars, or visible stage footers outside the compact bottom-right data-vf-stage-chrome pill and its collapsible Controls drawer.
- Don't: Never draw a fake smartphone hardware frame, device bezel, notch, status bar clock, or battery icon around the component.
- Don't: Never include any real commercial platform, delivery app, or operating system brand names (no WeChat, Meituan, Uber Eats, DoorDash, Apple, or iOS anywhere in copy, labels, aria text, or code).
- Don't: Always pin the floating Controls & Code pill strictly at fixed bottom-4 right-4 with the exact HTML attribute data-vf-stage-chrome on its outer wrapper, keeping both drawers closed by default on load.
- Don't: Place the optional [CREDIT] link strictly inside the bottom of the collapsible Controls drawer (within data-vf-stage-chrome), never directly on the warm alabaster studio stage.
- Don't: No calendar dates or years anywhere in UI copy, order tickets, or code snippets.
- Don't: No backend, no network checkout calls, no external APIs, no CDN scripts or fonts, no external image requests, and no external audio files; synthesize subtle audio purely via Web Audio API after first user gesture.
- Don't: No competitor names anywhere in copy, comments, or metadata.
- Don't: No source maps in production build (build.sourcemap: false) and always use relative asset base path (base: './').
- Don't: Ensure 0px horizontal overflow at both 1440x900 desktop and 390x844 mobile viewports, and ensure the quick-add chips and obsidian cart capsule render immediately visible on load without hiding behind IntersectionObserver triggers.
- Don't: Respect prefers-reduced-motion across parabolic dot-fly animations, bag squash-and-bounce recoil, rolling price odometer transitions, and sheet expansion.

## Motion
- Parabolic dot-fly trajectory: tapping a quick-add chip launches a 12px glowing citrus-gold dot (#F4B426 with soft warm halo) from the tapped chip button to the obsidian bag emblem along a quadratic Bezier arc elevated 72-110px above the midpoint over 460ms (easeInOutCubic), shrinking cleanly on impact.
- Bag icon squash-and-bounce recoil: upon each parabolic dot arrival, the circular bag emblem executes a snappy 320ms spring impulse (scaleX 1.2 -> 0.92 -> 1.04 -> 1; scaleY 0.84 -> 1.12 -> 0.97 -> 1) while the citrus-gold count pill pops (scale 0.7 -> 1.24 -> 1).
- Rolling price odometer: each numeric digit slot of the live subtotal renders a vertical 0-9 digit strip (translateY(-digit * 10%)) transitioning over 360ms cubic-bezier(0.22, 1, 0.36, 1) with masked vertical overflow so subtotal changes roll smoothly like a mechanical counter.
- Spring capsule-to-drawer expansion: clicking the cart summary area smoothly reveals the attached warm-porcelain item-stepper sheet upward via grid-template-rows / spring height & opacity transition (340ms cubic-bezier(0.22, 1, 0.36, 1)) with subtle staggered row fade-in and chevron 180deg rotation.
- Free-delivery threshold sweep: the horizontal progress bar animates width smoothly (400ms cubic-bezier(0.22, 1, 0.36, 1)), shifting hue from Citrus Gold (#F4B426) to Herb Sage (#2B8A5B) with a brief specular sheen pulse when subtotal >= [FREE_DELIVERY_THRESHOLD].
- Under prefers-reduced-motion: reduce, parabolic flying dots, bag squash-and-bounce, and vertical odometer rolls fall back cleanly to crisp instant value updates and subtle opacity highlights.

## Imagery
100% original code-drawn geometric vector culinary icons (minimalist layered cardamom pastry swirl, iced citrus glass with straw, rosemary olive focaccia tile, warm shopping bag emblem) paired with tactile warm porcelain and matte obsidian elevation shadows. Zero photographs, zero remote assets, zero fake device bezels.

## Tone
Warm humanist tactile minimalism — calm alabaster paper surface, crisp obsidian mass, and inviting citrus-gold action warmth.

---
— Prompt by VibeFather · https://vibefather.ai/t/miniapp-floating-cart-capsule-drawer · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
