---
name: "Hotpot Broth & Table Order Mini-App"
rounded: "full"
colors:
  xuan_rice_paper: "#F6EFE4"
  warm_stoneware: "#EFE5D4"
  porcelain_cream: "#FBF7F0"
  oiled_walnut_ink: "#1E1713"
  smoked_tea: "#5E5045"
  cinnabar_mala: "#B92B1F"
  saffron_broth_gold: "#C88A22"
  celadon_glaze: "#3B6B5C"
  porcelain_hairline: "#DDD0BC"
typography:
  editorial_display_section_headings: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  interface_controls_body_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  boil_timers_prices_receipt_tabular_numerals: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Mobile-first 4px grid with generous breathing room: 16px outer mobile padding, 24px tablet padding, 32px desktop workspace gutters; >= 44px minimum touch height on all mobile tabs, steppers, and filter pills; safe-area-inset bottom padding on mobile fixed bars."
radius: "Tactile stoneware curvature: 20px for major studio panels and bottom sheets, 14px for dish cards and interactive chambers, 999px for pills, guest chips, and stepper buttons, and crisp 4px vertical-seal corner radius for the cinnabar brand chop."
---

# Hotpot Broth & Table Order Mini-App — Design System

## Overview
A tactile, warm Neo-Chinese mobile-first table ordering and live cooking companion web app for [BRAND], a boutique hotpot house in [CITY]. Diners at [TABLE_LABEL] configure dual or quad split-pot broths (featuring [SIGNATURE_BROTH]), browse categorized fresh ingredients with live per-item boil countdown timers and gentle Web Audio chimes, compose custom dipping sauces, and split the shared table check per guest with full localStorage persistence.

- Audience: Table-side hotpot diners ordering together on smartphones, plus hosts and small dining groups browsing on tablets or desktop screens.
- Tone: Warm, editorial, craft-forward Neo-Chinese hospitality — calm stoneware tactility paired with appetizing sensory precision, never loud fast-food clutter.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Xuan Rice Paper** `#F6EFE4` — Primary app canvas background with ultra-subtle woven paper grain
- **Warm Stoneware** `#EFE5D4` — Elevated surface for dish cards, bottom tab bar, pot studio deck, and bottom sheets
- **Porcelain Cream** `#FBF7F0` — Inner crisp card surface for interactive controls, active pills, and receipt paper
- **Oiled Walnut Ink** `#1E1713` — Primary display and body text, desktop navigation rail, and cast-iron vessel body
- **Smoked Tea** `#5E5045` — Secondary tasting notes, captions, gram weights, and inactive tab labels (WCAG AA compliant)
- **Cinnabar Mala** `#B92B1F` — Primary action buttons, signature red stamp seal, spicy mala broth fill, and active timer urgency
- **Saffron Broth Gold** `#C88A22` — Golden chicken broth fill, recessed brass burner halo, chef signature badges, and simmering glow
- **Celadon Glaze** `#3B6B5C` — Wild mushroom broth fill, dipping sauce freshness accents, ready-to-lift chime badge, and plant-based pills
- **Porcelain Hairline** `#DDD0BC` — 1px tactile dividers, stoneware borders, and subtle debossed track rails

## Typography
- **Editorial Display & Section Headings** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **Interface Controls & Body Copy** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Boil Timers, Prices & Receipt Tabular Numerals** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Mobile-first 4px grid with generous breathing room: 16px outer mobile padding, 24px tablet padding, 32px desktop workspace gutters; >= 44px minimum touch height on all mobile tabs, steppers, and filter pills; safe-area-inset bottom padding on mobile fixed bars.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Three cohesive warm editorial culinary photographs shot in matching directional studio light over dark oiled walnut wood and raw rice-paper linen (zero text, zero people, zero logos): one 16:9 simmering split-pot hero scene plus two 4:3 signature platter spotlights (marbled beef ribbons over crushed ice and a woven wild mushroom harvest platter). Complemented by precision custom inline SVGs for the overhead Dual/Quad cast-iron vessel diagram, live dipping sauce swirl bowl, and circular timer rings.

## Shapes
- Border radius: Tactile stoneware curvature: 20px for major studio panels and bottom sheets, 14px for dish cards and interactive chambers, 999px for pills, guest chips, and stepper buttons, and crisp 4px vertical-seal corner radius for the cinnabar brand chop. (token: `full`)

## Components
- Adaptive Three-Breakpoint App Shell & Navigation (Mobile (< 768px): full-bleed viewport with sticky 56px top bar and fixed 64px bottom tab bar (5 icon+label tabs, >= 48px touch targets, frosted warm stoneware background with hairline top border, zero horizontal overflow). Tablet (768px–1179px): persistent 84px icon-and-label left navigation rail in oiled walnut (#1E1713) with warm paper active indicators + main scrollable canvas + floating cart drawer trigger. Desktop (>= 1180px): 3-zone workspace with 236px oiled walnut left navigation rail (brand seal, table info, guest roster pills, 5 destinations, credit), fluid central content column (max-w-4xl), and persistent 360px right-hand Live Table Ticket & Mini Boil Dock panel so desktop users view active timers, per-seat order totals, and quick Send Wave CTA simultaneously.)
- Editorial Hero Split-Pot Banner (On mobile: stacked 16:9 photographic top card (rounded-2xl, crisp edge, no face crop) directly above warm porcelain summary strip with horizontal KPI chips. On tablet/desktop: 12-column asymmetric split card (7 cols rich editorial photograph with subtle inner brass hairline frame, 5 cols Cormorant Garamond headline, tasting notes, and CTAs) visible immediately above the fold at 1440x900.)
- Interactive Dual / Quad Split-Pot Broth Customizer (2-column bento studio card on desktop (left: square recessed brass-ring induction stage housing the overhead interactive SVG pot with chamber labels and temperature indicator; right: chamber selector tabs, 2x2 broth cards with swatch dots and tasting notes, spice/oil segmented rails, and aromatic chips). Stacks cleanly on mobile with the overhead SVG pot centered at 240px diameter above compact tactile selectors.)
- Table Quick-Launch Highlights (Menu & Boil Shortcuts) (Horizontal scroll-snap row on mobile with visible peek of next card; crisp 3-column stoneware grid on tablet and desktop.)
- Category Rail, Search & Dietary Filters (Single sticky warm-paper filter band beneath the top header; scrollable pill rows on mobile, wrapped compact toolbar on desktop.)
- Editorial Feature Spotlights & Categorized Ingredient Grid (2-column editorial spotlight cards above a responsive dish grid (1 column wide horizontal cards on mobile for effortless thumb reach, 2 columns on tablet and desktop).)

## Do's and Don'ts
- Don't: Never wrap the app in a fake smartphone bezel, device frame, notch, or mock phone shell — render a true responsive mobile bottom-tab, tablet rail, and desktop split workspace.
- Don't: Never include hardcoded calendar years (such as 2024, 2025, 2026, 2027) or dated timestamps anywhere in UI copy, receipts, wave labels, or footer text.
- Don't: Never reference any real hotpot restaurant chains, real trademarks, or external competitor names.
- Don't: Never load external fonts, scripts, CDN stylesheets, analytics, or hotlinked images; download all three template images locally into public/images/ and list them in ASSETS.md.
- Don't: Never auto-play Web Audio without a user gesture, and never omit a clearly accessible mute/unmute toggle in the top bar.
- Don't: Never render an empty first screen or empty cart/timer views on initial load — pre-populate realistic table guests, an active split pot, kitchen Wave 1 + draft items, 2 boil timers, and 2 saved dipping sauce blends persisted to localStorage.
- Don't: Never ship source maps (build.sourcemap: false), backend API calls, broken relative paths (always set Vite base: './'), or horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Never hide sections behind opacity-0 / clip-path IntersectionObserver gates that could leave content invisible; respect prefers-reduced-motion throughout.

## Motion
- Physical tactile spring detent on dish steppers, broth chamber selection, and tab switches (180ms cubic-bezier(0.22, 1, 0.36, 1) with subtle 0.97 press scale).
- Continuous gentle rising SVG steam curls and soft slow simmering bubble ripples inside the overhead split-pot vessel diagram; static crisp rings when prefers-reduced-motion is active.
- Smooth SVG circular stroke-dashoffset progression for active boil timers, pulsing gently in celadon green when an ingredient hits 00:00 Lift Now.
- Fluid slide-up bottom sheets on mobile (< 768px) and crisp side drawers on tablet/desktop for ingredient details and checkout confirmation.
- Synthesized Web Audio feedback: muted soft porcelain click on taps and warm pentatonic brass-chime triad when a boil timer reaches zero, strictly gated behind user gesture and a visible mute toggle.

## Imagery
Three cohesive warm editorial culinary photographs shot in matching directional studio light over dark oiled walnut wood and raw rice-paper linen (zero text, zero people, zero logos): one 16:9 simmering split-pot hero scene plus two 4:3 signature platter spotlights (marbled beef ribbons over crushed ice and a woven wild mushroom harvest platter). Complemented by precision custom inline SVGs for the overhead Dual/Quad cast-iron vessel diagram, live dipping sauce swirl bowl, and circular timer rings.

## Tone
Warm, editorial, craft-forward Neo-Chinese hospitality — calm stoneware tactility paired with appetizing sensory precision, never loud fast-food clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/hotpot-broth-table-order-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
