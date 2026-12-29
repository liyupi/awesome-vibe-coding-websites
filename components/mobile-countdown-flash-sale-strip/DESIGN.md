---
name: "Mobile Countdown Flash Sale Strip"
rounded: "full"
colors:
  obsidian_stage: "#090A0E"
  tactical_matte_shell: "#12131A"
  split_flap_slate: "#1B1D28"
  carbon_trim: "#2A2730"
  flare_ember: "#FF5A1F"
  solar_amber: "#FBBF24"
  tactical_emerald: "#22C55E"
  warm_ivory_ink: "#FAF8F5"
  warm_slate_muted: "#9C96A3"
typography:
  strip_header_product_label_claim_deal_cta: { family: "Space Grotesk Variable", weights: [500, 600, 700] }
  split_flap_hh_mm_ss_digits_prices_stock_counters_code_drawer: { family: "JetBrains Mono Variable", weights: [500, 600, 700] }
spacing: "Viewport-centered single-stage flex canvas (min-h-[100dvh], px-4 py-6 on 390px mobile, p-8 on 1440px desktop) with 0px horizontal overflow. Flash sale strip capped at max-w-[432px] w-full, internal padding 20px, crisp 16px vertical rhythm across header, 3D split-flap timer block, stock progress meter, and price/CTA footer."
radius: "Outer strip chassis 26px (rounded-[26px]), split-flap digit cards 12px with central 1px hinge groove, savings & live pills full pill (9999px), stock progress track full pill (9999px), Claim Deal button 16px, corner Controls/Code pill full pill (9999px)."
---

# Mobile Countdown Flash Sale Strip — Design System

## Overview
A standalone, zero-chrome dark mobile flash-sale countdown and stock scarcity strip component for [BRAND] centered on a pure obsidian studio canvas (#090A0E). Features 3D mechanical split-flap HH:MM:SS tabular countdown digits, an animated ember-to-amber stock-claimed meter with flame badge, a live buyer counter, a tactile Claim Deal button that increments live claims with pulse and Web Audio chime, and a floating bottom-right Controls & Code corner pill.

- Audience: E-commerce product designers, growth engineers, and mobile frontend teams crafting tactile limited-drop countdown banners.
- Tone: Urgent yet refined, mechanical, warm-tactical, kinetic, and crisp.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Stage** `#090A0E` — Pure zero-chrome dark studio backdrop
- **Tactical Matte Shell** `#12131A` — Main flash-sale strip chassis surface with crisp warm bevel border
- **Split-Flap Slate** `#1B1D28` — 3D hinged countdown digit tile upper and lower card halves
- **Carbon Trim** `#2A2730` — 1px precision hairline borders and recessed meter well
- **Flare Ember** `#FF5A1F` — Primary tactical urgency accent for Claim Deal CTA, live dot, and meter base
- **Solar Amber** `#FBBF24` — Warm humanist secondary highlight for savings tag, meter highlight, and flame glow
- **Tactical Emerald** `#22C55E` — Instant Claimed confirmation flash and live pulse accent
- **Warm Ivory Ink** `#FAF8F5` — Primary countdown digits, flash price, and high-contrast labels
- **Warm Slate Muted** `#9C96A3` — Unit captions (HRS/MIN/SEC), struck-through price, and secondary metadata

## Typography
- **Strip header, product label & Claim Deal CTA** — Space Grotesk Variable (OFL), weights 500/600/700. Self-host the font files.
- **Split-flap HH:MM:SS digits, prices, stock counters & code drawer** — JetBrains Mono Variable (OFL), weights 500/600/700. Self-host the font files.

## Layout
- Spacing system: Viewport-centered single-stage flex canvas (min-h-[100dvh], px-4 py-6 on 390px mobile, p-8 on 1440px desktop) with 0px horizontal overflow. Flash sale strip capped at max-w-[432px] w-full, internal padding 20px, crisp 16px vertical rhythm across header, 3D split-flap timer block, stock progress meter, and price/CTA footer.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-drawn mechanical split-flap cards with split hinge geometry, radial ember rim light, kinetic progress gradient, crisp Lucide vector icons, and zero raster images or external URLs.

## Shapes
- Border radius: Outer strip chassis 26px (rounded-[26px]), split-flap digit cards 12px with central 1px hinge groove, savings & live pills full pill (9999px), stock progress track full pill (9999px), Claim Deal button 16px, corner Controls/Code pill full pill (9999px). (token: `full`)

## Components
- Zero-Chrome Obsidian Studio Canvas (Full-viewport centered flex stage (min-h-[100dvh] w-full flex items-center justify-center overflow-x-hidden px-4 py-6) holding ONLY the standalone countdown strip centered cleanly at generous mobile scale (max-w-[432px] w-full, 0px horizontal overflow at 390x844 and 1440x900).)
- Drop Header & Split-Flap HH:MM:SS Countdown (Balanced 3-group horizontal timer bar inside a recessed dark well so all 6 digit tiles stay spacious, crisp, and single-row at 390px mobile width without crowding or overflow.)
- Ember Stock Scarcity Meter & Claim Deal Bar (Compact stacked scarcity meter (12px bar height + crisp mono labels) above a 2-column horizontal price-and-CTA footer row (minimum 48px CTA tap height).)
- Floating Corner Controls & Code Chrome (Wrapper strictly fixed bottom-4 right-4 z-50 with data-vf-stage-chrome; upward-opening dark popover drawers (w-[336px] Controls, w-[460px] Code, max-w-[calc(100vw-32px)]) with Escape and outside-click close.)

## Do's and Don'ts
- Don't: Do NOT add any outer page title, storefront header, product gallery, marketing description, or visible page footer outside the centered flash-sale strip.
- Don't: Do NOT omit the data-vf-stage-chrome attribute on the fixed bottom-4 right-4 Controls/Code pill and its open drawers.
- Don't: Do NOT place any VibeFather branding or credit on the obsidian canvas; place the optional [CREDIT] link strictly inside the Controls drawer footer.
- Don't: Do NOT draw a fake phone bezel, device frame, notch, or status bar around the component.
- Don't: Do NOT use any real e-commerce, hardware, gaming, or competitor brand names anywhere in copy or code.
- Don't: Do NOT display any calendar dates or years anywhere on the frontend UI (only relative HH:MM:SS countdown durations are allowed).
- Don't: Do NOT load external fonts, remote scripts, remote audio files, or network requests — synthesize all sounds locally with the Web Audio API and bundle fonts via Fontsource.
- Don't: Do NOT emit source maps in production build and ensure 0px horizontal overflow at 390x844 mobile and 1440x900 desktop.

## Motion
- Each changed digit in the HH:MM:SS timer performs a crisp 3D mechanical split-flap fold (perspective 520px, upper flap rotateX 0 -> -90deg over 150ms, lower flap rotateX 90deg -> 0 over 170ms spring) with soft specular shadow across the hinge
- Stock-claimed progress fill animates smoothly via Motion spring (stiffness 260, damping 28) with a continuous 2.6s diagonal gloss sheen sweep and gentle breathing glow on the leading Flame icon badge
- Clicking Claim Deal compresses the button (scale 0.96), radiates an expanding Flare Ember (#FF5A1F) pulse ring (scale 1 -> 1.28, opacity 0.6 -> 0, 420ms), spawns a floating '+1 claimed' micro-toast rising 16px, and smoothly rolls the live buyer counter upward
- Entering the final 60 seconds intensifies the countdown tile borders with a rhythmic 1000ms Flare Ember urgency pulse
- All animations respect prefers-reduced-motion by disabling 3D folds, shimmer sweeps, and pulse rings in favor of crisp instant digit and bar updates

## Imagery
100% pure code-drawn mechanical split-flap cards with split hinge geometry, radial ember rim light, kinetic progress gradient, crisp Lucide vector icons, and zero raster images or external URLs.

## Tone
Urgent yet refined, mechanical, warm-tactical, kinetic, and crisp.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-countdown-flash-sale-strip · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
