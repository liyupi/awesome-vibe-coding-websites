---
name: "Secondhand Resale Thrift Mini-App"
rounded: "full"
colors:
  archival_paper_linen: "#F6F2EA"
  pressed_cotton_card: "#FCFBF7"
  warm_parchment_field: "#EDE6D8"
  archival_espresso_ink: "#1E1A16"
  muted_sepia_slate: "#665E54"
  terracotta_drop_rust: "#B84A2E"
  verified_pine_seal: "#1F5E4B"
  brass_tag_ochre: "#B88224"
typography:
  brand_masthead_editorial_screen_titles_lot_names_and_payout_receipt_totals: { family: "Playfair Display", weights: [500, 600, 700] }
  filter_pills_provenance_descriptions_inspection_notes_and_form_controls: { family: "DM Sans", weights: [400, 500, 600, 700] }
  lot_numbers_rl_01_condition_grades_a_a_b_price_offers_and_payout_percentages: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Crisp 4px editorial rhythm inside the 390px viewport: 16px horizontal gutters, 14px vertical card spacing, 14px card internal padding, 1px hairline dividers (#1E1A16 at 10% opacity), and >=44px tap targets on every filter chip, heart icon, Make Offer button, loupe hotspot, and bottom tab. On desktop (>640px), generous 40px viewport padding centering a 410px editorial overview rail and a 390px minimalist mobile viewport shell separated by 52px."
radius: "16px on curated lot cards and inspection dossiers, 10px on inset object frames and bid preset pills, 9999px on condition grade badges and category tabs, 24px top radius on the Make Offer negotiation bottom sheet, and 34px clean outer corner radius on the desktop architectural viewport container."
---

# Secondhand Resale Thrift Mini-App — Design System

## Overview
Build [BRAND], a mobile-first curated pre-loved fashion, analog film camera, and designer object resale mini-app operating from [CURATOR_HUB], curated by [LEAD_CURATOR], offering [PAYOUT_RATE] consignment returns and [AUTH_BADGE] inspection guarantees. At viewports <=640px it renders 100% edge-to-edge as a native mobile mini-program with zero outer frame; on desktop (>640px) it presents a clean minimalist framed interactive mobile viewport alongside a synchronized editorial overview rail. All saved lots, live price-offer negotiations and counter-offers, authenticity inspection notes, and submitted seller payout consignment drafts persist to localStorage with zero backend calls.

- Audience: Design-conscious secondhand buyers hunting authenticated film cameras, archival outerwear, and studio objects, plus indie consignment shop owners and circular commerce founders.
- Tone: Warm archival paper, understated editorial luxury, tactile print-catalog restraint, transparent and trustworthy.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Archival Paper Linen** `#F6F2EA` — Primary warm-paper editorial background inside the mobile app canvas
- **Pressed Cotton Card** `#FCFBF7` — Elevated curated lot cards, authenticity dossiers, payout receipt cards, and offer bottom sheets
- **Warm Parchment Field** `#EDE6D8` — Desktop studio canvas backdrop, framed SVG object wells, and subtle hairline section separators
- **Archival Espresso Ink** `#1E1A16` — Primary Playfair Display headings, price figures, active pills, and WCAG AAA body copy
- **Muted Sepia Slate** `#665E54` — Secondary provenance captions, original retail strikethrough prices, and inactive tab labels
- **Terracotta Drop Rust** `#B84A2E` — Primary Make Offer CTA buttons, live bid slider track, active filter indicators, and urgency tags
- **Verified Pine Seal** `#1F5E4B` — Authenticity inspection pass badges, Mint A+ condition pills, and net seller payout highlight
- **Brass Tag Ochre** `#B88224` — Vintage Patina B+ badges, live seller counter-offer alerts, and archival lot tag accents

## Typography
- **Brand masthead, editorial screen titles, lot names, and payout receipt totals** — Playfair Display (OFL), weights 500/600/700. Self-host the font files.
- **Filter pills, provenance descriptions, inspection notes, and form controls** — DM Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Lot numbers (#RL-01), condition grades (A+/A/B+), price offers, and payout percentages** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Crisp 4px editorial rhythm inside the 390px viewport: 16px horizontal gutters, 14px vertical card spacing, 14px card internal padding, 1px hairline dividers (#1E1A16 at 10% opacity), and >=44px tap targets on every filter chip, heart icon, Make Offer button, loupe hotspot, and bottom tab. On desktop (>640px), generous 40px viewport padding centering a 410px editorial overview rail and a 390px minimalist mobile viewport shell separated by 52px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% custom code-drawn editorial SVG vector artwork and Lucide icons with zero external image fetches. Includes a minimalist interlocking-loop archival monogram for [BRAND], 6 rich multi-layered editorial still-life SVG object illustrations framed on warm parchment mats (Sora Optical 35mm Rangefinder Camera with silver lens barrel and leatherette grip; Atelier Verve Double-Breasted Camel Wool Trench; Koma Pleated Opal Glass Table Lamp; Bramwell Bridle-Leather Weekender; Tide & Clay Matte Stoneware Tea Pitcher; Norden Brushed Steel Field Chrono), an interactive circular SVG Curator Verification Stamp, and a perforated-edge SVG consignment payout receipt.

## Shapes
- Border radius: 16px on curated lot cards and inspection dossiers, 10px on inset object frames and bid preset pills, 9999px on condition grade badges and category tabs, 24px top radius on the Make Offer negotiation bottom sheet, and 34px clean outer corner radius on the desktop architectural viewport container. (token: `full`)

## Components
- Responsive Mobile Shell & Desktop Architectural Showcase (Mobile <=640px: full-viewport flex column with sticky 58px warm-paper header, independently scrollable screen area, and fixed 68px bottom tab bar. Desktop >640px: centered max-w-[980px] min-h-screen flex items-center justify-center gap-12 px-8 py-6 fitting cleanly inside 1440x900.)
- Sticky Archival Masthead & Drop Counter Strip (58px sticky header (bg-[#F6F2EA]/94 backdrop-blur-md border-b border-[#1E1A16]/10) with clean single-line alignment and zero text wrap at 390px.)
- Curated Drop Feed & Condition Grade Badges (#/drops) (Horizontal scrollable pill filters above a hero editorial lot card and clean 14px-gapped lot cards with 1px hairline borders on Pressed Cotton (#FCFBF7).)
- Live Price-Offer Negotiation Bottom Sheet (Modal overlay anchored strictly inside the mobile viewport shell (rounded-t-[24px], max-h-[84%], overflow-y-auto, p-5) with 44px+ touch controls and clear tabular mono pricing.)
- Authenticity Inspection Checklist & Loupe Dossier (#/inspect) (Compact lot switcher pills, 210px interactive SVG inspection stage with clickable loupe pins, hairline-divided expandable 6-point checklist rows, and stamped curator sign-off card.)
- Instant Seller Payout Estimator & Consignment Ledger (#/sell) (Compact 2x2 category tiles, horizontal grade pills, interactive price slider card, and high-contrast warm-paper SVG perforated receipt card with Verified Pine payout summary.)

## Do's and Don'ts
- Don't: Do NOT use any real resale marketplaces, luxury fashion houses, camera brands, watch brands, or commercial super-app names; every maker, lot, curator, and piece must be 100% fictional.
- Don't: Do NOT make any external network requests, CDN font links, external image fetches, or backend API calls; bundle everything locally and persist state in localStorage.
- Don't: Do NOT draw a fake commercial smartphone bezel, notch, Dynamic Island, or hardware brand logo on the desktop showcase shell; keep desktop framing a clean minimalist architectural viewport container, and render 100% edge-to-edge with zero outer chrome at <=640px.
- Don't: Do NOT display any calendar years, specific calendar dates, or copyright years anywhere in the UI (use only relative labels such as 'Dropped 18m ago', 'Inspected Today', 'Avg. 24h Turnaround').
- Don't: Do NOT emit source maps in dist/ or cause any horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT mention VibeFather anywhere inside the app content other than the optional [CREDIT] attribution.

## Motion
- Filtering curated drops by category or condition grade smoothly slides the active ink underline in 200ms cubic-bezier(0.22, 1, 0.36, 1) while transitioning visible cards cleanly.
- Opening the Make an Offer bottom sheet glides the drawer upward over 240ms cubic-bezier(0.16, 1, 0.3, 1) with a soft warm backdrop scrim; scrubbing the bid slider animates the Seller Acceptance Odds bar in real time.
- Submitting an offer plays a crisp 180ms status morph from Sending to Seller Counter-Offer or Offer Accepted badge.
- Clicking a numbered loupe hotspot on the Authenticity Inspection SVG smoothly expands the matching verification detail card in 180ms.
- All transitions and subtle seal reveals respect prefers-reduced-motion: reduce.

## Imagery
100% custom code-drawn editorial SVG vector artwork and Lucide icons with zero external image fetches. Includes a minimalist interlocking-loop archival monogram for [BRAND], 6 rich multi-layered editorial still-life SVG object illustrations framed on warm parchment mats (Sora Optical 35mm Rangefinder Camera with silver lens barrel and leatherette grip; Atelier Verve Double-Breasted Camel Wool Trench; Koma Pleated Opal Glass Table Lamp; Bramwell Bridle-Leather Weekender; Tide & Clay Matte Stoneware Tea Pitcher; Norden Brushed Steel Field Chrono), an interactive circular SVG Curator Verification Stamp, and a perforated-edge SVG consignment payout receipt.

## Tone
Warm archival paper, understated editorial luxury, tactile print-catalog restraint, transparent and trustworthy.

---
— Prompt by VibeFather · https://vibefather.ai/t/secondhand-resale-thrift-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
