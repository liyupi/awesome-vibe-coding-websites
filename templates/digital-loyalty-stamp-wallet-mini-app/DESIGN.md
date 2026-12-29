---
name: "Digital Loyalty Stamp Wallet Mini App"
rounded: "full"
colors:
  cotton_cream_paper: "#F4EEE2"
  cardstock_ivory: "#FBF8F1"
  forest_emerald: "#1B4D3E"
  burnished_brass: "#B6802C"
  terracotta_stamp_ink: "#B84C39"
  roasted_umber_ink: "#271F1B"
  warm_clay_muted: "#6B5F55"
  perforated_sand_rule: "#DDD2BF"
typography:
  artisanal_card_titles_tier_headings_and_stamp_celebration_display: { family: "Fraunces", weights: [500, 600, 700] }
  primary_ui_controls_perk_descriptions_and_ledger_rows: { family: "DM Sans", weights: [400, 500, 600, 700] }
  member_ids_stamp_counters_point_totals_and_voucher_serial_codes: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "Tight, tactile mobile spacing inside the mini-app: 16px horizontal padding, 14px vertical section rhythm, 16px card inset, >= 44px touch targets on every stamp slot, perk CTA, and bottom tab, and 88px bottom scroll clearance. On desktop (>= 641px), balanced centered 2-column showcase stage (max-width 1120px, 48px gap) fitting cleanly inside 1440x900."
radius: "22px on heavyweight loyalty stamp card and member pass, 16px on reward perk tiles and ledger panels, 9999px full circular radius on ink-stamp slots and filter pills, and 36px on the neutral desktop architectural mobile stage frame."
---

# Digital Loyalty Stamp Wallet Mini App — Design System

## Overview
A tactile, mobile-first artisan cafe and neighborhood retail loyalty stamp card and rewards wallet mini-app for the fictional collective [BRAND]. Built on a textured cream cardstock aesthetic with deep forest emerald and burnished brass stamps, it renders edge to edge on mobile (<= 640px) and sits inside a sleek neutral architectural mobile showcase stage alongside live scenario controls on desktop (>= 641px).

- Audience: Independent coffee roasters, craft bakeries, multi-shop neighborhood collectives, and mobile product teams prototyping retail loyalty mini-apps.
- Tone: Warm, neighborly, tactile, artisanal, and grounded — like a freshly inked letterpress card handed across an oak espresso bar.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Cotton Cream Paper** `#F4EEE2` — Primary warm textured cardstock background for mobile shell and desktop studio surface
- **Cardstock Ivory** `#FBF8F1` — Elevated tactile stamp card, voucher tickets, and ledger cards with subtle paper fiber texture
- **Forest Emerald** `#1B4D3E` — Primary botanical ink for rubber stamps, member pass card body, active navigation state, and primary actions
- **Burnished Brass** `#B6802C` — Secondary warm metallic accent for milestone bonus stamps, Reserve tier progress arc, foil seals, and voucher badges
- **Terracotta Stamp Ink** `#B84C39` — Seasonal guest-roast stamp ink variation and high-attention perk availability badges
- **Roasted Umber Ink** `#271F1B` — Primary high-contrast serif and sans typography ink on cream paper surfaces (WCAG AAA)
- **Warm Clay Muted** `#6B5F55` — Secondary labels, inactive tab icons, subtitles, and ledger metadata (WCAG AA)
- **Perforated Sand Rule** `#DDD2BF` — Dashed ticket perforations, unfilled stamp circles, and fine letterpress borders

## Typography
- **Artisanal card titles, tier headings, and stamp celebration display** — Fraunces (OFL), weights 500/600/700. Self-host the font files.
- **Primary UI controls, perk descriptions, and ledger rows** — DM Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Member IDs, stamp counters, point totals, and voucher serial codes** — IBM Plex Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Tight, tactile mobile spacing inside the mini-app: 16px horizontal padding, 14px vertical section rhythm, 16px card inset, >= 44px touch targets on every stamp slot, perk CTA, and bottom tab, and 88px bottom scroll clearance. On desktop (>= 641px), balanced centered 2-column showcase stage (max-width 1120px, 48px gap) fitting cleanly inside 1440x900.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn SVG and CSS tactile craft: subtle inline SVG feTurbulence cotton-paper grain overlay, bespoke hand-crafted SVG rubber-stamp motifs (espresso cup, flaky croissant, tea leaf, ceramic mug, coffee bean, brass bonus star, botanical wreath), perforated paper-ticket notches, precision deterministic SVG barcode and 2D pass matrix, and circular brass/emerald tier ring. Zero external image requests.

## Shapes
- Border radius: 22px on heavyweight loyalty stamp card and member pass, 16px on reward perk tiles and ledger panels, 9999px full circular radius on ink-stamp slots and filter pills, and 36px on the neutral desktop architectural mobile stage frame. (token: `full`)

## Components
- Responsive Mini-App Shell & Desktop Architectural Stage (Single-column full-viewport flex shell <= 640px; centered max-w-[1120px] two-column studio stage >= 641px fitting cleanly inside 1440x900.)
- Mini-App Top Bar & Interactive 10-Slot Ink-Stamp Card (Sticky 54px top bar followed by a full-width tactile cardstock hero card with a clean 5-column x 2-row circular stamp grid and horizontal shop-selector chips underneath.)
- Tier Progress Ring & Member Perks Summary (Cardstock Ivory horizontal split card (left SVG ring, right concise tier metrics and perk pills).)
- Fixed 4-Tab Tactile Bottom Navigation Bar (Cardstock Ivory translucent bar with fine top sand hairline, 4 equal columns, Forest Emerald active pill indicator, and crisp labels.)
- Points Balance Header & Catalog / Vouchers Switcher (Compact emerald accent balance strip above a full-width cardstock pill toggle.)
- Perforated Perk Cards & Tear-Off Voucher Sheet (Vertical stack of 16px-rounded cardstock reward cards with dashed right-side ticket stub styling; bottom sheet renders a classic notched paper voucher.)

## Do's and Don'ts
- Don't: Do not include any backend logic, API calls, external network requests, or CDN links for fonts, icons, or images.
- Don't: Do not display any calendar dates, months, days of the week, or years anywhere in the stamp card, voucher tickets, pass, or visit ledger (use strictly relative markers like 'Just now', 'Recent visit', '2 visits ago', 'Earlier this cycle').
- Don't: Do not use any real coffee chain, bakery, retail, messaging, or tech brand names or logos — keep all shops, rewards, and member names 100% fictional.
- Don't: Do not draw recognizable commercial smartphone hardware silhouettes such as screen notches, camera cutouts, carrier status bars, or physical side buttons around the desktop showcase stage — use a neutral warm-paper architectural frame on desktop and edge-to-edge full viewport layout on mobile (<= 640px).
- Don't: Do not allow horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do not hide content behind clip-path or opacity 0 waiting for IntersectionObserver; ensure all initial UI is immediately visible on load.
- Don't: Do not emit source maps in production (build.sourcemap must be false) and keep Vite base set to './'.
- Don't: Do not mention VibeFather (except an optional subtle [CREDIT] link) or any third-party template platform anywhere inside the app.

## Motion
- Rubber-stamp impact physics when adding a stamp: stamp drops in with spring overshoot (scale 1.48 -> 0.93 -> 1.0 over 260ms cubic-bezier(0.22, 1.25, 0.36, 1)) accompanied by a subtle concentric ink ripple and slight organic angle settle.
- Crisp press detent (translateY 1px, scale 0.985) on primary cardstock buttons and perk redeem triggers.
- Smooth SVG stroke-dashoffset sweep on the circular tier progress ring and animated emerald optical scan beam across the member barcode pass.
- Slide-up warm cardstock bottom sheets with perforated ticket headers for voucher redemption and tier perks breakdown.
- Respect prefers-reduced-motion by disabling stamp drop bounce and scan beam sweeps in favor of immediate crisp state updates.

## Imagery
100% code-drawn SVG and CSS tactile craft: subtle inline SVG feTurbulence cotton-paper grain overlay, bespoke hand-crafted SVG rubber-stamp motifs (espresso cup, flaky croissant, tea leaf, ceramic mug, coffee bean, brass bonus star, botanical wreath), perforated paper-ticket notches, precision deterministic SVG barcode and 2D pass matrix, and circular brass/emerald tier ring. Zero external image requests.

## Tone
Warm, neighborly, tactile, artisanal, and grounded — like a freshly inked letterpress card handed across an oak espresso bar.

---
— Prompt by VibeFather · https://vibefather.ai/t/digital-loyalty-stamp-wallet-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
