---
name: "Artisan Kyoto Matcha Ceremony Storefront"
rounded: "full"
colors:
  washi_parchment: "#F6F2E9"
  bamboo_mist: "#EAE6DB"
  roasted_charcoal: "#1D211D"
  ceremonial_uji_jade: "#2D5E3F"
  persimmon_lacquer: "#B84A27"
  stone_mill_slate: "#5E645C"
  washi_hairline: "#D5D0C3"
typography:
  ceremonial_serif_display: { family: "Cormorant Garamond", weights: [400, 500, 600, 700] }
  storefront_prose_and_controls: { family: "DM Sans", weights: [400, 500, 600, 700] }
  harvest_telemetry_and_whisk_timer: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Balanced Neo-Zen cadence with max-w-[1320px] container, 24px mobile / 48px desktop horizontal padding, and 88px–120px vertical chapter rhythm delineated by 1px Washi Hairlines (#D5D0C3)."
radius: "Tactile natural geometry: 2px editorial edges on macro photographic frames, 10px soft corners on cultivar cards and subscription boxes, and 9999px pills for buttons and cadence badges."
---

# Artisan Kyoto Matcha Ceremony Storefront — Design System

## Overview
An artisanal Kyoto single-cultivar ceremonial matcha and handcrafted chawan DTC storefront in a Neo-Zen / Neo-Chinese organic paper aesthetic. Features bespoke sunlit macro matcha photography, an interactive cultivar flavor-profile selector with SVG sensory chart, a ceremonial Usucha/Koicha whisking timer, a subscription tin configurator, and a slide-out cart drawer.

- Audience: Specialty tea enthusiasts, home matcha practitioners, boutique cafe buyers, and design-minded culinary gift shoppers.
- Tone: Serene, precise, botanical, and reverent toward craft—combining gallery editorial calm with effortless direct-to-consumer clarity.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Washi Parchment** `#F6F2E9` — Primary warm handmade-paper background canvas
- **Bamboo Mist** `#EAE6DB` — Elevated cultivar workbench, whisking panel, and teaware plinths
- **Roasted Charcoal** `#1D211D` — Primary serif headlines, body copy, and dark footer surface
- **Ceremonial Uji Jade** `#2D5E3F` — Signature deep matcha emerald accent in hero badge, flavor radar fill, and primary DTC buttons
- **Persimmon Lacquer** `#B84A27` — Secondary warm seal-vermilion accent in hero harvest stamp, subscription savings tag, and active timer cues
- **Stone Mill Slate** `#5E645C` — Muted tasting coordinates, gram specs, and secondary labels
- **Washi Hairline** `#D5D0C3` — 1px grid lines separating tasting rows and cards

## Typography
- **Ceremonial serif display** — Cormorant Garamond (OFL), weights 400/500/600/700. Self-host the font files.
- **Storefront prose and controls** — DM Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Harvest telemetry and whisk timer** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Balanced Neo-Zen cadence with max-w-[1320px] container, 24px mobile / 48px desktop horizontal padding, and 88px–120px vertical chapter rhythm delineated by 1px Washi Hairlines (#D5D0C3).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Three cohesive sunlit Kyoto editorial photographs downloaded locally into public/images/: hero.webp (16:9 macro emerald matcha micro-foam in dark stoneware chawan with bamboo chasen on pale cypress), harvest.webp (4:3 vivid stone-milled matcha mound beside granite mill rim), and chawan.webp (4:3 three handcrafted stoneware matcha bowls on travertine bench).

## Shapes
- Border radius: Tactile natural geometry: 2px editorial edges on macro photographic frames, 10px soft corners on cultivar cards and subscription boxes, and 9999px pills for buttons and cadence badges. (token: `full`)

## Components
- Sticky Storefront Navigation (Fixed 76px header in Washi Parchment (#F6F2E9/94) with backdrop-blur and 1px Washi Hairline (#D5D0C3) border.)
- Sunlit Ceremonial Macro Hero (Asymmetric 12-column desktop hero split with immediate above-the-fold photographic impact on both desktop and mobile viewports.)
- Interactive Single-Cultivar Flavor-Profile Selector (12-column Bamboo Mist (#EAE6DB) tasting workbench: 4 selectable cultivar selector tabs across top, 6-column crisp SVG flavor radar + meter readout on left, 6-column cultivar story and direct buy card on right.)
- Interactive Ceremonial Whisking Timer & Guide (12-column split on Washi Parchment framed by 1px Washi Hairlines (7 cols mode switch + 4 stage guide cards / 5 cols interactive timer console).)
- Granite Stone-Mill Provenance Feature (12-column gallery spread (6 cols harvest.webp framed at 4:3 / 6 cols structured 3-step craft ledger with JetBrains Mono process metrics).)
- Subscription Tin Configurator & Handcrafted Chawan Tools (12-column Bamboo Mist configurator panel above a 12-column chawan.webp editorial spread and 3-column handcrafted tool grid.)

## Do's and Don'ts
- Don't: Do not include any backend, payment processor, external API, or server routes; run cart state, subscriptions, and order confirmation strictly in React state and localStorage.
- Don't: Do not load Google Fonts or hotlink stock photography from Unsplash, Pexels, or Pixabay; download all 3 bespoke .webp photographs into public/images/ and document them in ASSETS.md.
- Don't: Do not generate source maps or use root-relative paths (/images/...); use relative paths (./images/hero.webp) and Vite base: './'.
- Don't: Do not print calendar dates or years anywhere on harvest badges, packaging notes, or footers; use seasonal harvest descriptors (First Flush, Spring Harvest).
- Don't: Do not use real Uji or Kyoto heritage tea-brand names, trademarked tea-school crests, pastel influencer latte clichés, or cartoon bamboo graphics.
- Don't: Do not hide full sections with clip-path or opacity: 0 waiting on IntersectionObserver; keep all content visible by default.
- Don't: Do not mention VibeFather anywhere in site copy except the optional [CREDIT] footer link.

## Motion
- Smooth 360ms SVG polygon and horizontal bar interpolation when switching between the 4 single-cultivar flavor profiles.
- Live 1-second ceremonial whisking timer ring with gentle stage indicator highlights for Usucha and Koicha.
- Crisp 280ms right-side slide-over Shopping Bag drawer with quantity increment/decrement feedback.
- Full prefers-reduced-motion compliance keeping all sections visible by default.

## Imagery
Three cohesive sunlit Kyoto editorial photographs downloaded locally into public/images/: hero.webp (16:9 macro emerald matcha micro-foam in dark stoneware chawan with bamboo chasen on pale cypress), harvest.webp (4:3 vivid stone-milled matcha mound beside granite mill rim), and chawan.webp (4:3 three handcrafted stoneware matcha bowls on travertine bench).

## Tone
Serene, precise, botanical, and reverent toward craft—combining gallery editorial calm with effortless direct-to-consumer clarity.

---
— Prompt by VibeFather · https://vibefather.ai/t/artisan-kyoto-matcha-ceremony-storefront · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
