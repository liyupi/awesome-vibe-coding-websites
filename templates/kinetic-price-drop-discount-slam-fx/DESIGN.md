---
name: "Kinetic Price Drop Discount Slam FX"
rounded: "full"
colors:
  void_obsidian: "#07090E"
  carbon_card_chassis: "#111520"
  recessed_slate_well: "#1A2030"
  precision_grid_hairline: "#263044"
  volt_acid_surge: "#B6FF3B"
  laser_coral_slash: "#FF4D6D"
  electric_sky_spark: "#38BDF8"
  solar_amber_burst: "#FFB703"
  pure_signal_white: "#F8FAFC"
  muted_telemetry_slate: "#94A3B8"
typography:
  oversized_offer_price_original_price_hero_brand_title: { family: "Space Grotesk Variable", weights: [600, 700] }
  promo_subline_perk_chips_studio_drawer_ui: { family: "Inter Variable", weights: [400, 500, 600] }
  discount_badge_tabular_numbers_timecode_code_snippets: { family: "JetBrains Mono Variable", weights: [500, 600, 700] }
spacing: "Full-viewport 100vw x 100dvh locked zero-scroll studio canvas (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center`). The offer card stage occupies 85%+ of the viewport cleanly across 16:9 (default on desktop), 1:1, and 9:16 (auto-adapted vertical composition on narrow mobile viewports <= 640px) with >= 24px desktop safe margin and >= 14px mobile safe margin. Reserve clean bottom clearance above the bottom-right control pill so zero badges, prices, or buttons ever overlap on 390x844 mobile or 1440x900 desktop."
radius: "28px hero offer card container, 9999px [OFFER_BADGE] floating pill, CTA subline chip, and bottom-right control pill, 18px Studio popover drawer."
---

# Kinetic Price Drop Discount Slam FX — Design System

## Overview
A pure studio-stage 60fps deterministic price-drop promo slam motion studio for [BRAND] exposing renderAt(t) and window.__VF_RENDER_AT__(t). Set on a dark obsidian volt-fintech stage with playful kinetic bounce, a luminous offer card is already crisp and clearly composed by t=0.4s as an animated diagonal laser slash strikes through [ORIGINAL_PRICE] and [OFFER_PRICE] slams onto center stage with an elastic shockwave ring, deterministic geometric spark burst, [OFFER_BADGE] lock-in, and gesture-unlocked Web Audio impact thump + chime. Includes responsive 16:9 / 1:1 / 9:16 framing, Transparent/Solid backdrop toggle, editable copy/prices/accent, watermark-free 60fps WebM & 2x PNG export, and Web / HyperFrames / Remotion code tabs.

- Audience: SaaS founders, indie product makers, growth marketers, and motion editors creating punchy launch discount reels, pricing announcement clips, and transparent promo overlays.
- Tone: Playful kinetic energy meets electric volt-fintech dark precision: bold oversized tabular pricing, crisp obsidian card sheen, high-contrast neon acid and coral bursts, zero clutter.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Void Obsidian** `#07090E` — Default dark studio canvas backdrop allowing electric volt shockwaves and luminous typography to pop
- **Carbon Card Chassis** `#111520` — Elevated dark chamfered hero offer card surface with subtle diagonal specular sheen
- **Recessed Slate Well** `#1A2030` — Subtle inner price framing pill, perk chip surfaces, and dark studio control buttons
- **Precision Grid Hairline** `#263044` — 1px precision borders, subtle studio coordinate grid lines, and card rim bevels
- **Volt Acid Surge** `#B6FF3B` — Default [ACCENT_COLOR] powering the slammed offer price glow, expanding shockwave rings, and promo badge
- **Laser Coral Slash** `#FF4D6D` — High-energy diagonal strike-through laser beam slicing across the original price with glowing trail sparks
- **Electric Sky Spark** `#38BDF8` — Secondary playful geometric confetti spark color and optional accent preset
- **Solar Amber Burst** `#FFB703` — Secondary warm geometric burst particle color and optional accent preset
- **Pure Signal White** `#F8FAFC` — High-contrast product headline, oversized slammed offer price fill, and crisp active labels
- **Muted Telemetry Slate** `#94A3B8` — Receding original price text, subtle feature subline, and timecode readout

## Typography
- **Oversized Offer Price, Original Price & Hero Brand Title** — Space Grotesk Variable (OFL), weights 600/700. Self-host the font files.
- **Promo Subline, Perk Chips & Studio Drawer UI** — Inter Variable (OFL), weights 400/500/600. Self-host the font files.
- **Discount Badge, Tabular Numbers, Timecode & Code Snippets** — JetBrains Mono Variable (OFL), weights 500/600/700. Self-host the font files.

## Layout
- Spacing system: Full-viewport 100vw x 100dvh locked zero-scroll studio canvas (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center`). The offer card stage occupies 85%+ of the viewport cleanly across 16:9 (default on desktop), 1:1, and 9:16 (auto-adapted vertical composition on narrow mobile viewports <= 640px) with >= 24px desktop safe margin and >= 14px mobile safe margin. Reserve clean bottom clearance above the bottom-right control pill so zero badges, prices, or buttons ever overlap on 390x844 mobile or 1440x900 desktop.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D motion graphics: subtle precision radial volt grid, chamfered obsidian offer card with layered drop shadow and sweeping specular sheen, glowing Laser Coral diagonal strike beam, double concentric expanding shockwave halos, deterministic multi-shape playful geometric spark particles, crisp pill badges, and razor-sharp tabular typography. Zero raster images, zero external URLs.

## Shapes
- Border radius: 28px hero offer card container, 9999px [OFFER_BADGE] floating pill, CTA subline chip, and bottom-right control pill, 18px Studio popover drawer. (token: `full`)

## Components
- Full-Viewport Kinetic Price Slam Canvas Stage (Fixed full-viewport centered stage (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 sm:p-6`). Automatically respects responsive layout across 16:9 widescreen, 1:1 square, and 9:16 mobile portrait with proportional font scaling and generous safe padding so zero badges, prices, or borders clip or overlap on 390x844 mobile or 1440x900 desktop.)
- Corner Floating Control Pill & Collapsible Studio Drawer (Pinned `fixed bottom-4 right-4 z-30` on desktop and `fixed bottom-3 right-3 left-3 sm:left-auto z-30` on 390x844 mobile with crisp hairline obsidian border, responsive flex wrapping/truncation so no pills collide, and strict 0px horizontal overflow.)

## Do's and Don'ts
- Don't: Do NOT render a blank, black, or dim hero frame at t = 0.4s-0.8s; ensure the chamfered offer card, brand title, and pricing typography are already luminous, crisp, and clearly composed on screen.
- Don't: Do NOT omit window.__VF_RENDER_AT__(t) or renderAt(ctx, width, height, tSeconds, config), and never use non-deterministic Math.random() inside renderAt(t).
- Don't: Do NOT add permanent sidebars, marketing navbars, prose sections, or page footers outside the full-viewport motion stage.
- Don't: Do NOT omit the data-vf-stage-chrome attribute on the fixed bottom-right control pill wrapper and its open Studio drawer.
- Don't: Do NOT place any VibeFather credit on the open canvas stage; tuck the optional [CREDIT] link strictly inside the expanded Studio drawer footer.
- Don't: Do NOT mention any real brand names, retail marketplaces, payment networks, or competitor names anywhere in copy, code, or comments.
- Don't: Do NOT display any calendar years, dates, or dated campaign deadlines (e.g., no 2024/2025/2026/2027) anywhere on the canvas or UI.
- Don't: Do NOT autoplay Web Audio before an explicit user gesture; start muted by default with a clear unmute toggle in the floating pill.
- Don't: Do NOT ship source maps (build.sourcemap: false), break relative paths (base: './'), load external URLs/CDNs, or allow overlapping pills or cropped text on 390x844 mobile or 1440x900 desktop.

## Motion
- Deterministic 60fps renderAt(ctx, width, height, tSeconds, config) timeline looping seamlessly over 6.0 seconds and mirrored on window.__VF_RENDER_AT__(t). Initial live load starts playing smoothly at t = 1.45s (right after the offer price slams into lock with glowing shockwave ring, slashed original price, and floating sparks immediately visible on screen), while t = 0.0s–0.4s ALSO already presents the bold crisp offer card, brand title, and original price cleanly composed so any capture at t = 0.4s–0.8s is always luminous and legible (never blank or dim). When prefers-reduced-motion is active, render statically at t = 2.1s.
- Immediate luminous stage composition (0.0s to 0.45s): chamfered obsidian offer card, electric volt horizon glow, [BRAND] header, and bold [ORIGINAL_PRICE] are already crisply framed and scale with a tight energetic settle (0.94 -> 1.0) so the hero frame is unmistakable by t = 0.4s.
- Animated laser diagonal slash (0.45s to 0.90s): a luminous Laser Coral (#FF4D6D) diagonal slash beam slices dynamically across [ORIGINAL_PRICE] from lower-left to upper-right, shedding 14 deterministic bright trailing sparks as the slashed original price shrinks and lifts cleanly into an upper-left corner slot.
- Elastic price-drop slam & shockwave impact (0.90s to 1.55s): oversized [OFFER_PRICE] drops from z-depth with snappy elastic bounce (scale 1.65 -> 0.92 -> 1.04 -> 1.0) and a subtle damped 4px micro-camera impact shake, detonating two concentric expanding [ACCENT_COLOR] shockwave rings, a radial burst of 24 deterministic geometric sparks (diamonds, pills, dots), and snapping the [OFFER_BADGE] pill into place above the offer price while firing the gesture-unlocked Web Audio thump + chime.
- Luminous triumphant hold & loop reset (1.55s to 6.0s): sweeping diagonal specular glass glint crosses the obsidian offer card twice while the electric rim pulses gently and geometric sparks drift gracefully; from 5.45s to 6.0s elements cleanly settle into a crisp loop seam back to t = 0.0s.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D motion graphics: subtle precision radial volt grid, chamfered obsidian offer card with layered drop shadow and sweeping specular sheen, glowing Laser Coral diagonal strike beam, double concentric expanding shockwave halos, deterministic multi-shape playful geometric spark particles, crisp pill badges, and razor-sharp tabular typography. Zero raster images, zero external URLs.

## Tone
Playful kinetic energy meets electric volt-fintech dark precision: bold oversized tabular pricing, crisp obsidian card sheen, high-contrast neon acid and coral bursts, zero clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/kinetic-price-drop-discount-slam-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
