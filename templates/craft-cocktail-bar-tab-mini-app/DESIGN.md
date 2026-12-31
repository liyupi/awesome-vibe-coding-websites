---
name: "Craft Cocktail Bar Tab Mini-App"
rounded: "full"
colors:
  cellar_obsidian: "#09080A"
  charred_oak: "#141114"
  smoked_mahogany: "#1F191C"
  copper_amber: "#D89248"
  burnished_honey: "#EEB46B"
  absinthe_emerald: "#2D8A68"
  crimson_bitters: "#8F2638"
  vellum_ivory: "#F6EFE5"
  aged_pewter: "#A99E96"
  brass_hairline: "#30262A"
typography:
  editorial_display_headlines_cocktail_names_receipt_masthead: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  ui_controls_descriptions_navigation_tabs_modifier_labels: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  prices_abv_compass_coordinates_queue_status_itemized_tab_totals: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "True full-bleed responsive app shell with zero fake phone frames. Mobile (<768px): 16px horizontal padding, 14px vertical rhythm, 80px bottom clearance above the fixed frosted bottom tab bar, minimum 44px touch targets on every button, tab, stepper, and compass preset. Tablet (768px–1023px): 84px compact icon+label left rail + fluid workspace + sticky bottom tab summary strip. Desktop (>=1024px): 240px left navigation rail + fluid multi-column center stage + sticky 340px right-hand Live Table Tab Drawer at >=1180px."
radius: "18px rounded cards for the Flavor Compass deck, cocktail feature cards, and digital check ledger; 12px on modifier chips, glassware pedestals, and queue rows; 9999px pill radius on mood presets, zero-proof toggles, seat chips, and bottom-sheet grab handles."
---

# Craft Cocktail Bar Tab Mini-App — Design System

## Overview
A dark luxury, tactile speakeasy craft cocktail bar table-ordering, interactive 2D flavor-compass recommender, and shared tab-splitting mini-app for [BRAND] in [CITY]. Adapts natively across three breakpoints (mobile bottom tab bar and slide-up customizer sheets under 768px; tablet/desktop left navigation rail and persistent live table tab summary at 768px and above — never wrapped in a fake phone bezel). Highlights an interactive 2D Spirit x Flavor compass (Smoky / Botanical / Citrus / Spirit-Forward), 100% procedural multi-layered SVG glass silhouette illustrations with dynamic garnish and ice states, bartender modifier sheets (hand-carved ice sphere, smoked cloche, zero-proof swap), live table ordering queue, and multi-guest tab splitter with an instant itemized digital receipt stored in localStorage.

- Audience: Cocktail enthusiasts seated at boutique speakeasies, groups splitting craft bar tabs without friction, and hospitality founders or developers launching dark-luxury table-ordering web apps.
- Tone: Atmospheric, apothecary, unhurried luxury hospitality — tactile sensory tasting notes, concise craft terminology, warm and hospitable without gimmicky slang.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Cellar Obsidian** `#09080A` — Primary full-viewport background and deep atmospheric canvas
- **Charred Oak** `#141114` — Elevated cards, desktop left navigation rail, bottom sheets, and live tab drawer
- **Smoked Mahogany** `#1F191C` — Recessed control wells, inactive filter pills, glassware display pedestals, and modifier chips
- **Copper Amber** `#D89248` — Primary accent — compass reticle glow, primary conversion buttons, active nav states, and warm spirit highlights
- **Burnished Honey** `#EEB46B` — Hover highlight for copper CTAs, selected cocktail outlines, and amber glassware reflections
- **Absinthe Emerald** `#2D8A68` — Secondary jewel accent — Botanical compass pole, zero-proof botanical indicators, ready status dots, and paid seat seals
- **Crimson Bitters** `#8F2638` — Tertiary jewel accent — Spirit-Forward compass pole, spotlight ribbon, and spiced garnish accents
- **Vellum Ivory** `#F6EFE5` — High-contrast primary serif headlines and legible body text (WCAG AAA on Obsidian and Oak)
- **Aged Pewter** `#A99E96` — Secondary tasting descriptors, ABV specs, glassware metadata, and seat counts
- **Brass Hairline** `#30262A` — 1px structural card borders, polar compass rings, and perforated check dividers

## Typography
- **Editorial display headlines, cocktail names & receipt masthead** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **UI controls, descriptions, navigation tabs & modifier labels** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Prices, ABV %, compass coordinates, queue status & itemized tab totals** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: True full-bleed responsive app shell with zero fake phone frames. Mobile (<768px): 16px horizontal padding, 14px vertical rhythm, 80px bottom clearance above the fixed frosted bottom tab bar, minimum 44px touch targets on every button, tab, stepper, and compass preset. Tablet (768px–1023px): 84px compact icon+label left rail + fluid workspace + sticky bottom tab summary strip. Desktop (>=1024px): 240px left navigation rail + fluid multi-column center stage + sticky 340px right-hand Live Table Tab Drawer at >=1180px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural, museum-grade inline SVG and canvas visuals — zero stock photography required. Five bespoke multi-layered SVG glass silhouettes (Nick & Nora coupe, heavy Double Rocks with faceted hand-carved ice sphere, Fluted Highball with crystal spear and micro-bubbles, Broad Coupe with velvet foam cap and bitters swirl droplets, and Tulip Smoked Snifter with translucent rising smoke wisps) dynamically colored per cocktail's liquid hex gradient, ice style, and garnish (flamed citrus twist, charred rosemary, dehydrated blood orange, emerald olive skewer, gold flake). Paired with a precision brass-and-obsidian polar 2D Flavor Compass instrument, apothecary alembic brand crest SVG, and deterministic 21x21 SVG verification matrix on the digital checkout receipt.

## Shapes
- Border radius: 18px rounded cards for the Flavor Compass deck, cocktail feature cards, and digital check ledger; 12px on modifier chips, glassware pedestals, and queue rows; 9999px pill radius on mood presets, zero-proof toggles, seat chips, and bottom-sheet grab handles. (token: `full`)

## Components
- Adaptive Speakeasy App Shell (Mobile Bottom Tabs, Desktop Rail & Persistent Table Tab) (Never framed inside a simulated phone mockup. Under 768px: sticky 56px obsidian/frosted top bar + fixed 64px frosted bottom tab bar (#141114/94 backdrop-blur, 1px #30262A top border, copper active icon/label, safe-area inset). 768px–1023px: 84px icon+label left rail + fluid workspace + floating compact bottom tab bar when draft items exist. >=1024px: 240px fixed left rail + fluid main workspace + 340px right-hand live tab column (>=1180px).)
- Hero Header & Interactive 2D Spirit × Flavor Compass Workspace (Full-width rounded-2xl dark obsidian-to-charred-oak stage with subtle multi-accent radial glow (copper amber + crimson bitters + absinthe emerald). Desktop uses a balanced 12-column split (5 cols for the 1:1 interactive square Polar Compass + mood presets; 7 cols for the 3 live-ranked matched cocktail cards). Mobile stacks the interactive touch-friendly 300px Polar Compass cleanly above a vertical stack of the top matched pours with zero horizontal overflow.)
- House Tasting Flights & Quick-Add Cellar Highlights (3-column card grid on desktop (>=1024px), 2-column on tablet, clean 1-column stack on mobile, framed in Charred Oak (#141114) with 1px Brass Hairline borders.)
- Filterable Apothecary Menu & Spirit-Base Browser (Sticky sub-header filter strip above a responsive 2-column grid (desktop/tablet) and 1-column spacious card stack (mobile). Every card pairs a dark Smoked Mahogany (#1F191C) SVG glassware pedestal on the left with title, tasting copy, horizontal tasting bars, and action buttons on the right.)
- Interactive Bartender Customization Drawer (Bottom Sheet / Modal) (Slide-up frosted bottom sheet (max-height 88vh, scrollable interior, sticky CTA footer, drag handle) on mobile (<768px); centered 640px two-column luxury modal sheet (left live SVG preview & tasting radar, right customization controls) on tablet/desktop. Closes cleanly on Escape or backdrop tap.)
- Unfired Draft Round Tray (Charred Oak (#141114) card with copper top hairline accent when draft items are present; compact prompt with quick 'Browse Compass' shortcut when draft is empty.)

## Do's and Don'ts
- Don't: NEVER wrap the app in a fake smartphone bezel, iPhone frame, notch, status bar, or narrow mobile container on desktop — the viewport itself is the responsive application across 390px mobile, 768px tablet, and 1440px desktop.
- Don't: NEVER include real spirit, liquor, distillery, mixer, or bar brand names anywhere in menu copy, ingredients, variables, or sample data (use artisanal generic descriptions like aged rye whiskey, charred agave spirit, juniper botanical distillate, bitter blood-orange aperitivo).
- Don't: NEVER display hardcoded calendar dates or years (no 2024, 2025, 2026, 2027, or month/day numbers) — always use relative hospitality labels like Tonight, Late Seating, Round 1, or Check #NA-0418.
- Don't: NEVER load Google Fonts, CDN scripts, external stock images, Unsplash/Pexels URLs, or backend payment APIs — bundle all Fontsource fonts locally and draw every glass illustration and compass instrument procedurally in SVG/Canvas.
- Don't: NEVER start with an empty table or empty menu — hydrate first load with rich pre-populated cocktails, active table seats, one served round, and one active bar-prep round backed by localStorage.
- Don't: NEVER hide sections behind scroll-triggered opacity:0 or clip-path gates that could leave blank areas on load; respect prefers-reduced-motion across all animations and keep Web Audio muted until the user enables it.
- Don't: NEVER ship source maps in dist/ (set build.sourcemap: false and base: './' in vite.config.ts) and never mention VibeFather anywhere inside the app except the optional [CREDIT] footer line.

## Motion
- Dragging or clicking the 2D Flavor Compass reticle glides smoothly with pointer-capture responsiveness (zero lag during drag, gentle 220ms cubic-bezier(0.22, 1, 0.36, 1) spring settle on preset click) while live cocktail match badges and card ordering update seamlessly.
- Procedural SVG glassware illustrations feature subtle ambient liquid meniscus shimmer, slowly rising effervescent micro-bubbles in highballs, and delicate drifting cedar smoke curls when Smoked Cloche is enabled (paused automatically under prefers-reduced-motion).
- Tactile press detent (scale 0.97 over 120ms) on cocktail add buttons, seat assignment chips, tip selectors, and Fire Round CTA.
- View transitions between Compass, Menu, Queue, and Tab use a crisp 180ms opacity + 6px settle without hiding elements behind scroll observers.
- All animations collapse gracefully to instant transitions when @media (prefers-reduced-motion: reduce) is active.

## Imagery
100% procedural, museum-grade inline SVG and canvas visuals — zero stock photography required. Five bespoke multi-layered SVG glass silhouettes (Nick & Nora coupe, heavy Double Rocks with faceted hand-carved ice sphere, Fluted Highball with crystal spear and micro-bubbles, Broad Coupe with velvet foam cap and bitters swirl droplets, and Tulip Smoked Snifter with translucent rising smoke wisps) dynamically colored per cocktail's liquid hex gradient, ice style, and garnish (flamed citrus twist, charred rosemary, dehydrated blood orange, emerald olive skewer, gold flake). Paired with a precision brass-and-obsidian polar 2D Flavor Compass instrument, apothecary alembic brand crest SVG, and deterministic 21x21 SVG verification matrix on the digital checkout receipt.

## Tone
Atmospheric, apothecary, unhurried luxury hospitality — tactile sensory tasting notes, concise craft terminology, warm and hospitable without gimmicky slang.

---
— Prompt by VibeFather · https://vibefather.ai/t/craft-cocktail-bar-tab-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
