---
name: "Specialty Coffee Order Mini-App"
rounded: "full"
colors:
  vellum_paper: "#F5EFE6"
  porcelain_ticket: "#FCF9F4"
  stone_linen: "#EAE0D2"
  kraft_hairline: "#D9CCB9"
  espresso_ink: "#1F1713"
  roasted_umber: "#614F43"
  kiln_terracotta: "#C24B27"
  botanical_sage: "#2E5E4E"
  crema_gold: "#C98A2C"
typography:
  display_headings_drink_titles_hero_headline_and_order_ticket_numbers: { family: "Fraunces", weights: [400, 500, 600, 700] }
  body_ui_labels_filter_pills_customizer_controls_and_store_descriptions: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  prices_brew_ratios_temperatures_caffeine_mg_queue_codes_and_star_counters_tabular_nums: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Generous tactile 4px/8px spatial grid: mobile edge padding 16px, card inner padding 16px–20px, desktop workspace padding 28px–36px, touch targets minimum 44px×44px everywhere, perforated ticket horizontal dividers with subtle notch cutouts."
radius: "Soft tactile letterpress curves: 20px for hero feature cards and loyalty pass, 16px for menu cards and customizer sheets, 12px for buttons and segmented tracks, 9999px for origin chips, wait-time pills, and active navigation capsules."
---

# Specialty Coffee Order Mini-App — Design System

## Overview
Build a production-ready, mobile-first specialty pour-over coffee and espresso bar ordering mini-app for [BRAND] in [CITY]. The viewport itself is the app across all breakpoints (mobile bottom tab bar, tablet/desktop adaptive left rail + persistent order-ticket sidebar — never draw a fake phone frame). Ship a pre-populated editorial ordering experience with origin & process menu filtering, a deep drink customizer featuring a real-time 5-axis SVG tasting-note radar, a live interactive 4-stage brew queue tracker, a tiered [LOYALTY_CLUB] membership card with redeemable vouchers, a deterministic SVG QR pickup pass, a nearby roastery store selector with an interactive SVG neighborhood map, optional Web Audio tactile click feedback with a visible mute toggle, and full localStorage persistence backed by a single-file src/content.ts branding & catalog config.

- Audience: Specialty coffee regulars, mobile pick-up commuters, and boutique roastery owners who want tactile, frictionless ahead-of-line pour-over and espresso ordering.
- Tone: Warm, tactile, unhurried, and deeply knowledgeable — like an uncoated letterpress tasting card handed across a sunlit cedar coffee bar.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Vellum Paper** `#F5EFE6` — Primary warm uncoated paper app background with a subtle inline SVG paper-fiber noise overlay (2.5% opacity)
- **Porcelain Ticket** `#FCF9F4` — Elevated tactile menu cards, order ticket sidebar, bottom sheets, and pass card surface
- **Stone Linen** `#EAE0D2` — Recessed segmented control wells, filter pill fills, inactive progress tracks, and map surface blocks
- **Kraft Hairline** `#D9CCB9` — Crisp 1px structural borders, perforated ticket dividers, and card frames
- **Espresso Ink** `#1F1713` — Primary display headlines, active tabs, dark tactile primary buttons, and body copy (high WCAG AAA contrast)
- **Roasted Umber** `#614F43` — Secondary descriptions, tasting-note captions, and muted metadata (WCAG AA compliant on Vellum and Porcelain)
- **Kiln Terracotta** `#C24B27` — Signature strong accent #1: hero seasonal badge, active brew stage indicator, Customize & Checkout CTAs, active radar polygon fill
- **Botanical Sage** `#2E5E4E` — Signature strong accent #2: hero origin badge, single-origin process tags, Ready-at-Bar status pill, open roastery map pins
- **Crema Gold** `#C98A2C` — Star-loyalty progress accents, Reserve tier emblem, and tasting-note highlight markers

## Typography
- **Display headings, drink titles, hero headline, and order ticket numbers** — Fraunces (OFL), weights 400/500/600/700. Self-host the font files.
- **Body UI labels, filter pills, customizer controls, and store descriptions** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Prices, brew ratios, temperatures, caffeine mg, queue codes, and star counters (tabular-nums)** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Generous tactile 4px/8px spatial grid: mobile edge padding 16px, card inner padding 16px–20px, desktop workspace padding 28px–36px, touch targets minimum 44px×44px everywhere, perforated ticket horizontal dividers with subtle notch cutouts.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Four cohesive, sunlit warm-paper editorial specialty coffee photographs generated by VibeFather (stored locally in `public/images/`) showing ceramic pour-over blooming, iced citrus espresso tonic, speckled stoneware cortado, and ceramic single-origin cupping bowls — paired with crisp Lucide icons and bespoke vector graphics (5-axis tasting-note radar, perforated ticket notches, SVG QR pickup pass, and interactive SVG roastery map). Zero text or logos inside photos; zero stock watermarks.

## Shapes
- Border radius: Soft tactile letterpress curves: 20px for hero feature cards and loyalty pass, 16px for menu cards and customizer sheets, 12px for buttons and segmented tracks, 9999px for origin chips, wait-time pills, and active navigation capsules. (token: `full`)

## Components
- Adaptive App Shell & Persistent Navigation (Mobile (`< 768px`): edge-to-edge viewport (`100%` width, zero horizontal overflow) with sticky 56px top bar, fixed 68px translucent warm-paper bottom tab bar (4 evenly spaced `>= 48px` touch targets with icon + label), and a floating Espresso Ink cart pill right above the bottom tab bar whenever the bag has items (pre-populated with 2 items on load). Tablet (`768px–1199px`): fixed 88px left icon-and-label navigation rail + single/two-column fluid workspace + slide-over Bag drawer button. Desktop (`>= 1200px`): 3-column full-viewport workspace — `224px` left navigation rail (brand emblem, 4 nav links, active pickup bar mini-card, Web Audio toggle, subtle [CREDIT] link at rail foot), fluid center workspace (`minmax(0, 1fr)`), and persistent `368px` right tactile Order Ticket & Cart sidebar.)
- Seasonal Microlot Editorial Hero Card (Asymmetric 12-column warm-paper split card (`Porcelain Ticket` surface with 1px `Kraft Hairline` border): on desktop/tablet 7 columns copy + telemetry / 5 columns full-bleed 16:9→4:3 cropped editorial photograph; on mobile stacked compactly with the crisp 16:9 photograph on top and headline + dual action pills immediately visible above the fold.)
- Origin & Category Filter Strip + Signature Menu Grid (Sticky sub-header filter row with horizontal scroll snap on mobile and wrapped pills on desktop. Cards render in a 1-column horizontal list on mobile (`< 640px`), 2-column tactile grid on tablet/desktop (`>= 640px`), and 2–3 column balanced grid on wide desktop so every card maintains generous breathing room next to the persistent Order Ticket sidebar.)
- Deep Drink Customizer Drawer / Sheet with Live 5-Axis Tasting Radar (Mobile (`< 768px`): bottom sheet rising to `92dvh` with top drag-handle pill, scrollable controls, sticky compact tasting-radar header, and pinned bottom CTA bar. Tablet/Desktop (`>= 768px`): crisp `540px` right-anchored slide-over panel with dual-pane tasting radar summary on top and crisp tactile control groups underneath.)
- Persistent Order Ticket Sidebar & Checkout Flow (Desktop Rail / Mobile Bag Sheet) (Desktop (`>= 1200px`): pinned `368px` right sidebar (`h-[100dvh] sticky top-0`) with scrollable line-items middle and anchored totals/checkout footer. Mobile & Tablet (`< 1200px`): triggered via the floating cart ribbon or header bag button as a full-height tactile sheet.)
- Active Order Ticket & 4-Stage Live Brew Progress Tracker (2-column editorial layout on desktop (`Porcelain Ticket` live tracker card on left + itemized perforated receipt & pickup instructions card on right); single-column stacked cards on mobile.)

## Do's and Don'ts
- Don't: NEVER wrap the application in a fake phone bezel, device mockup frame, notch, or artificial centered mobile container on desktop — the browser viewport itself IS the responsive app across 390px, 820px, and 1440px.
- Don't: NEVER hardcode calendar years (e.g. 2024, 2025, 2026, 2027) or calendar dates anywhere in the UI, order history, roast tags, or footer — use timeless relative labels like 'Roasted 4 days ago', 'Earlier today', or 'Daily 7:00 AM – 6:30 PM'.
- Don't: NEVER use real specialty coffee brands, chain names, logos, copyrighted slogans, or competitor names anywhere in copy, code, or sample data.
- Don't: NEVER leave the first screen, cart, brew queue, or loyalty card in an empty state on initial load — always seed rich, realistic fictional data in localStorage defaults.
- Don't: NEVER use external font CDNs, external image hotlinks, external map tiles, third-party analytics, or backend API calls — bundle every font, image, icon, SVG map, QR matrix, and Web Audio sound locally inside `dist/`.
- Don't: NEVER ship source maps (`build.sourcemap` must be `false`) or broken non-relative asset paths (`base` must be `'./'`); keep total `dist/` size well under 20 MB.
- Don't: NEVER hide sections permanently behind `clip-path: inset(0 0 100% 0)` or `opacity: 0` waiting on scroll observers — all primary content must be immediately visible and keyboard accessible.
- Don't: NEVER trigger Web Audio before a user interaction or omit an obvious mute/unmute toggle in the top bar / left rail.
- Don't: NEVER mention VibeFather inside the app UI except the optional subtle [CREDIT] link.

## Motion
- Physical spring press detents (`scale(0.975)` on active press, crisp `180ms cubic-bezier(0.22, 1, 0.36, 1)` recovery) on drink cards, filter pills, and checkout buttons.
- Smooth morphing 5-axis SVG tasting-note radar polygon interpolation (`260ms ease-out`) whenever the user changes bean origin, roast level, shots, ice, milk, or sweetness.
- Animated spring slide-up bottom sheet on mobile (`< 768px`) and smooth right-side drawer on tablet/desktop (`>= 768px`) for the Drink Customizer and Mobile Bag Checkout.
- Subtle pouring-water pulse ring and animated progress line connecting the 4 brew queue stages (`Weighing`, `Blooming`, `Pouring`, `Ready`).
- All motion strictly honors `@media (prefers-reduced-motion: reduce)` by disabling transforms/pulses while preserving instant visual state feedback.

## Imagery
Four cohesive, sunlit warm-paper editorial specialty coffee photographs generated by VibeFather (stored locally in `public/images/`) showing ceramic pour-over blooming, iced citrus espresso tonic, speckled stoneware cortado, and ceramic single-origin cupping bowls — paired with crisp Lucide icons and bespoke vector graphics (5-axis tasting-note radar, perforated ticket notches, SVG QR pickup pass, and interactive SVG roastery map). Zero text or logos inside photos; zero stock watermarks.

## Tone
Warm, tactile, unhurried, and deeply knowledgeable — like an uncoated letterpress tasting card handed across a sunlit cedar coffee bar.

---
— Prompt by VibeFather · https://vibefather.ai/t/specialty-coffee-order-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
