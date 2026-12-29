---
name: "Client New Year Thank You Microsite"
rounded: "full"
colors:
  cotton_rag_paper: "#F7F3EA"
  archival_vellum: "#EFE9DC"
  botanical_pine: "#163028"
  burnished_copper: "#B55E34"
  editorial_charcoal: "#191C1A"
  muted_graphite: "#525A55"
  hairline_linen: "#D5CDBE"
typography:
  editorial_headlines_personalized_greetings_pull_quotes_and_voucher_titles: { family: "Newsreader", weights: [400, 500, 600] }
  body_prose_navigation_links_milestone_breakdowns_and_modal_form_labels: { family: "Inter", weights: [400, 500, 600] }
  quarterly_indices_q1_q4_kpi_telemetry_figures_url_hash_preview_and_voucher_serial_numbers: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "Calm Swiss-editorial monograph grid: max-w-6xl (1152px) centered container, 24px mobile / 48px desktop horizontal padding, 88px to 120px vertical chapter rhythm with crisp 1px #D5CDBE hairline dividers and generous inner card padding (28px-40px)."
radius: "Refined print stationery geometry: 4px corners on editorial frames, milestone cards, and buttons; 9999px pill radius reserved strictly for the client switcher chips, discipline filter tags, and header sound toggle."
---

# Client New Year Thank You Microsite — Design System

## Overview
Build a warm cotton-paper, editorial B2B client New Year appreciation microsite for [BRAND] in [STUDIO_CITY], defaulting to partner [DEFAULT_CLIENT] while supporting instant personalization via URL hash (#client=Partner+Name) and an inline client switcher & customizer bar. Feature a split letterpress hero with a deep-pine keepsake foil card, a filterable Q1-Q4 shared-project milestones gallery illustrated with bespoke editorial SVG architecture/telemetry plates and real impact metrics, heartfelt studio team signature cards with original calligraphic SVG handwritten signatures, and an exclusive [SPRINT_OFFER] voucher with an interactive claim modal, offline scannable QR code, genuine 2x Retina PNG Canvas download, @media print keepsake letter layout, subtle Web Audio tactile feedback with mute toggle, localStorage persistence, and a single-file src/content.ts five-minute agency swap architecture. Never include any hardcoded calendar years or specific dates anywhere.

- Audience: B2B client executives, product leaders, and design/engineering agency founders sending personalized New Year gratitude microsites and priority sprint vouchers to valued partners.
- Tone: Warm letterpress editorial, understated studio craft, sincere human gratitude, calm precision without corporate clichés.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Cotton Rag Paper** `#F7F3EA` — Primary warm archival paper canvas with ultra-subtle tactile fiber grain
- **Archival Vellum** `#EFE9DC` — Elevated milestone frames, client switcher bar, signature folios, and voucher cardstock
- **Botanical Pine** `#163028` — Deep heritage studio green for the hero keepsake foil card, primary CTAs, calligraphic ink, and voucher seal
- **Burnished Copper** `#B55E34` — Warm letterpress terracotta-copper accent for Q1-Q4 chapter tags, foil borders, KPI underlines, and active highlights
- **Editorial Charcoal** `#191C1A` — High-contrast primary serif headlines and body copy on warm paper (WCAG AAA)
- **Muted Graphite** `#525A55` — Secondary captions, milestone metadata, and quiet studio footnotes (WCAG AA on paper)
- **Hairline Linen** `#D5CDBE` — Fine 1px architectural rules, perforated ticket dividers, and subtle card borders

## Typography
- **Editorial headlines, personalized greetings, pull-quotes, and voucher titles** — Newsreader (OFL), weights 400/500/600. Self-host the font files.
- **Body prose, navigation links, milestone breakdowns, and modal form labels** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Quarterly indices (Q1-Q4), KPI telemetry figures, URL hash preview, and voucher serial numbers** — IBM Plex Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Calm Swiss-editorial monograph grid: max-w-6xl (1152px) centered container, 24px mobile / 48px desktop horizontal padding, 88px to 120px vertical chapter rhythm with crisp 1px #D5CDBE hairline dividers and generous inner card padding (28px-40px).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Zero external stock photos. Visual craftsmanship is anchored by bespoke, publication-grade inline SVG editorial plates: a compass-rose copper-foil hero keepsake monogram card with a Q1-Q4 momentum arc, four custom architectural/UI telemetry illustration plates for each quarterly milestone, fine-line ink studio emblems and original multi-stroke calligraphic SVG handwritten signatures for every team member, and a letterpress priority sprint voucher carrying an offline scannable QR code.

## Shapes
- Border radius: Refined print stationery geometry: 4px corners on editorial frames, milestone cards, and buttons; 9999px pill radius reserved strictly for the client switcher chips, discipline filter tags, and header sound toggle. (token: `full`)

## Components
- Sticky Studio Monograph Header (Fixed top bar (h-16), bg-[#F7F3EA]/92 backdrop-blur-md, bottom 1px border in #D5CDBE. Max-w-6xl centered flex row with zero horizontal overflow at 390px.)
- Client Personalization Bar & Split Letterpress Hero (Max-w-6xl centered hero (pt-24 pb-16 md:pt-28 md:pb-24) with crisp personalization toolbar above a balanced 12-column asymmetric split (7 cols editorial letter + 5 cols deep-pine keepsake foil card). Stacks cleanly on 390px mobile with full legibility and touch-friendly controls.)
- Shared Q1–Q4 Project Milestones Gallery (Two-column editorial gallery grid on desktop (1 column on mobile) with 16:10 Archival Vellum SVG blueprint frame at top of each card, monospace quarter badge in Burnished Copper, Newsreader serif title, two tabular monospace impact stat chips, and expandable craft note.)
- Heartfelt Team Signature Cards (Two-by-two balanced editorial card grid on desktop (1 column on mobile) framed in 1px #D5CDBE hairlines with soft vellum surface (#EFE9DC) and generous whitespace around each handwritten SVG signature.)
- Exclusive New Year Priority Sprint Credit Voucher & Claim Modal (Archival editorial showcase card (max-w-4xl centered) with 8-column voucher body + perforated hairline divider + 4-column Botanical Pine QR stub on desktop, stacking cleanly into a vertical ticket on 390px mobile; accessible centered modal overlay with Escape/backdrop close.)
- Partner Note Reply & 5-Minute Agency Handoff Footer (Centered compact reply panel (max-w-3xl) above a calm three-column footer (py-14, border-t border-[#D5CDBE]) stacking neatly on mobile.)

## Do's and Don'ts
- Don't: Never include any hardcoded four-digit calendar year or specific month/day date anywhere in headlines, milestones, voucher validity, QR payload, print letter, or footer; always use evergreen terms such as New Year Edition, This Year, Q1-Q4, and Q1-Q2.
- Don't: Never reference real design agencies, SaaS corporations, or trademarked client brands.
- Don't: Never call any backend API, database, external analytics, CDN script, Google Fonts URL, or external stock photo URL.
- Don't: Never use empty initials-only circles for the team section; always pair every team member with a bespoke fine-line editorial SVG studio emblem and a unique multi-stroke calligraphic SVG handwritten signature.
- Don't: Never ship source maps (build.sourcemap must be false) and always configure Vite with base: './' so all relative assets resolve cleanly.
- Don't: Never hide sections with clip-path or opacity: 0 waiting on IntersectionObserver; all editorial content and SVG signatures must be visible by default and respect prefers-reduced-motion.
- Don't: Never play Web Audio automatically without user interaction; always keep a visible Sound/Mute toggle in the top header.
- Don't: Never allow horizontal overflow at 390px mobile width or leave non-functional download/print buttons (both 2x PNG Canvas voucher download and @media print keepsake letter must work genuinely offline).
- Don't: Never mention VibeFather inside the site content except the optional [CREDIT] footer slot.

## Motion
- Hero deep-pine keepsake foil card responds to pointer movement with gentle 3D perspective tilt (max +/-3.5deg) and a warm copper-foil specular sheen glide.
- Switching client profiles or typing a custom #client= name crossfades personalized headings, KPIs, and voucher names smoothly over 220ms with a tactile paper-tap Web Audio cue.
- Team handwritten SVG signatures animate smoothly via stroke-dashoffset ink drawing on card hover or when clicking Replay Signatures, remaining 100% visible by default without blocking render.
- Opening the Priority Sprint Voucher claim modal lifts in smoothly (240ms cubic-bezier(0.22, 1, 0.36, 1)) and confirming a claim stamps a copper-foil CLAIMED seal with spring detent and a soft harmonic chime.
- All motion gracefully simplifies to instant crisp state changes under prefers-reduced-motion.

## Imagery
Zero external stock photos. Visual craftsmanship is anchored by bespoke, publication-grade inline SVG editorial plates: a compass-rose copper-foil hero keepsake monogram card with a Q1-Q4 momentum arc, four custom architectural/UI telemetry illustration plates for each quarterly milestone, fine-line ink studio emblems and original multi-stroke calligraphic SVG handwritten signatures for every team member, and a letterpress priority sprint voucher carrying an offline scannable QR code.

## Tone
Warm letterpress editorial, understated studio craft, sincere human gratitude, calm precision without corporate clichés.

---
— Prompt by VibeFather · https://vibefather.ai/t/client-new-year-thank-you-microsite · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
