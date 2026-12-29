---
name: "Clear Aligner Dental Clinic Site"
rounded: "full"
colors:
  porcelain_daylight: "#F7F8FA"
  frosted_alabaster: "#FFFFFF"
  mist_veil: "#EDF1F5"
  mineral_teal: "#0E5A58"
  champagne_brass: "#B88B4A"
  deep_obsidian: "#121C22"
  slate_mineral: "#4D5E66"
  frost_seam: "#D7E0E6"
typography:
  editorial_luxury_display_section_headings: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  ui_controls_body_copy_clinical_details: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  week_counters_measurements_financing_math: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "8px architectural rhythm. Desktop container max-w-1240px with 32px side gutters and generous 88px section vertical breathing room. Mobile (<=640px, verified at 390x844) uses 16px side gutters, crisp single-column vertical flow, >=44px tap targets on all sliders, pills, and buttons, and zero horizontal overflow."
radius: "Soft frosted architectural radii: 24px for hero glass showcase and primary simulator tray, 18px for pricing cards and booking modal, 12px for inputs and studio cards, and 9999px for primary CTA pills and case tabs."
---

# Clear Aligner Dental Clinic Site — Design System

## Overview
A high-conversion boutique cosmetic dentistry and clear aligner clinic flagship website for [BRAND] in [CITY]. Pairs frosted-daylight clinical luxury with deeply practical interactive tools: a live Week 1 to Week 24 tooth-alignment progression simulator in crisp procedural SVG/Canvas, transparent 3-tier aligner pricing cards, a live 0% APR monthly financing calculator, board-certified clinician profiles, a neighborhood studio locator with interactive SVG transit map, a clinical FAQ accordion, and an instant 3D-scan consultation booking modal persisted in localStorage. Strictly zero calendar dates or years anywhere.

- Audience: Design-conscious adults and young professionals researching doctor-supervised clear aligners who want to preview expected weekly movement, understand exact monthly financing without hidden lab fees, and book a complimentary 3D scan in seconds.
- Tone: Serene, clinically authoritative, reassuring, and architecturally refined—like a sunlit private orthodontic atelier that explains every step clearly without pushy sales jargon.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Porcelain Daylight** `#F7F8FA` — Primary luminous clinic canvas and calm architectural backdrop
- **Frosted Alabaster** `#FFFFFF` — Translucent frosted glass cards, pricing tiers, calculator dock, and booking modal
- **Mist Veil** `#EDF1F5` — Recessed dental-arch simulator tray, soft metric pills, and subtle section alternating bands
- **Mineral Teal** `#0E5A58` — Primary clinical luxury accent for CTAs, active dental arch trajectory, slider fills, and verified clinical badges
- **Champagne Brass** `#B88B4A` — Warm luxury secondary accent for featured tier framing, alignment force indicators, milestones, and rating stars
- **Deep Obsidian** `#121C22` — High-contrast serif display headings, pricing numbers, and primary body ink
- **Slate Mineral** `#4D5E66` — Secondary clinical descriptions, FAQ answers, studio hours, and footnotes
- **Frost Seam** `#D7E0E6` — Crisp 1px translucent glass hairlines, comparison dividers, and input outlines

## Typography
- **Editorial Luxury Display & Section Headings** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **UI Controls, Body Copy & Clinical Details** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Week Counters, Measurements & Financing Math** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: 8px architectural rhythm. Desktop container max-w-1240px with 32px side gutters and generous 88px section vertical breathing room. Mobile (<=640px, verified at 390x844) uses 16px side gutters, crisp single-column vertical flow, >=44px tap targets on all sliders, pills, and buttons, and zero horizontal overflow.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% bespoke code-drawn clinical luxury graphics with zero stock photos or external requests: an architectural optical-grid hero card with a subtle HTML5 Canvas scan-beam sweep over a luminous SVG upper-arch aligner blueprint, a detailed interactive procedural SVG upper-and-lower tooth alignment progression visualizer, geometric studio-framed SVG clinician portrait emblems, an interactive architectural SVG neighborhood clinic locator map, and Lucide vector iconography.

## Shapes
- Border radius: Soft frosted architectural radii: 24px for hero glass showcase and primary simulator tray, 18px for pricing cards and booking modal, 12px for inputs and studio cards, and 9999px for primary CTA pills and case tabs. (token: `full`)

## Components
- Frosted Sticky Clinical Navigation Bar (Fixed/sticky top-0 z-40 h-16 max-w-[1240px] mx-auto px-4 sm:px-8 flex items-center justify-between.)
- Luminous Split Hero & Optical Aligner Arch Blueprint (12-column responsive split (7 left / 5 right on desktop with 48px gap, padding-top 48px padding-bottom 72px); stacks cleanly on mobile with optical arch card sized cleanly below hero CTAs.)
- Interactive Week 1 to Week 24 Tooth-Alignment Progression Simulator (Full-width rounded-3xl frosted container (`bg-white border border-[#D7E0E6] p-6 sm:p-8`) with 12-column inner layout: 7 columns interactive SVG arch canvas + slider bar on left, 5 columns structured clinical telemetry panel on right.)
- Transparent 3-Tier Pricing Comparison Cards (3-column equal-height responsive grid (`grid-cols-1 lg:grid-cols-3 gap-6`), stacking gracefully on mobile with tabular JetBrains Mono pricing.)
- Interactive 0% APR Monthly Financing Plan Calculator (Two-column split inside a frosted porcelain panel (7 columns interactive sliders/selectors on left, 5 columns elevated Mineral Teal-accented readout summary on right).)
- Board-Certified Clinicians & 4-Step Digital Protocol (3-column clinician card grid followed by a 4-column hairline-connected horizontal protocol strip (stacks into clean 1-col / 2-col on mobile).)

## Do's and Don'ts
- Don't: Zero real aligner, orthodontic, or dental brands anywhere — NEVER mention Invisalign, SmileDirectClub, Byte, Candid, iTero, or any real trademark; use only [BRAND] (default Aurelia Smile Studio).
- Don't: Zero calendar years, dates, or month names anywhere in hero copy, booking slots, testimonials, FAQs, or footer (never write 2024, 2025, 2026, 2027, March, etc. — use strictly Week 1–24 and relative days like Tomorrow, Thu, Fri, Sat).
- Don't: No backend, API calls, form submission to external URLs, remote images, stock photos, or CDN font links; persist consultation reservations solely in localStorage.
- Don't: No source maps in production build (build.sourcemap: false), keep base: './', and keep dist/ well under 20 MB.
- Don't: Must render cleanly at 1440x900 desktop and 390x844 mobile with zero console errors, zero horizontal overflow, and >=44px touch targets on interactive controls.
- Don't: Never hide visible sections with opacity: 0 or clip-path waiting for IntersectionObserver; content must be visible immediately and respect prefers-reduced-motion.
- Don't: Do not fabricate unrealistic medical guarantees; keep clinical copy calm, transparent, and include a concise simulation disclaimer.
- Don't: No mention of VibeFather inside the clinic site except the discreet optional [CREDIT] footer link.

## Motion
- Continuous real-time SVG/Canvas tooth position, rotation, and translucent aligner shell interpolation driven directly by the Week 1 to Week 24 progression slider (plus smooth 60fps auto-play mode)
- 180ms cubic-bezier(0.22, 1, 0.36, 1) tactile pill slides on case presets, financing term selectors, and studio locator cards
- 240ms damped frosted backdrop fade and subtle 12px lift for the 3D-Scan Consultation Booking Modal
- Gentle HTML5 Canvas optical scan grid sweep inside the hero architectural card, gracefully paused under prefers-reduced-motion

## Imagery
100% bespoke code-drawn clinical luxury graphics with zero stock photos or external requests: an architectural optical-grid hero card with a subtle HTML5 Canvas scan-beam sweep over a luminous SVG upper-arch aligner blueprint, a detailed interactive procedural SVG upper-and-lower tooth alignment progression visualizer, geometric studio-framed SVG clinician portrait emblems, an interactive architectural SVG neighborhood clinic locator map, and Lucide vector iconography.

## Tone
Serene, clinically authoritative, reassuring, and architecturally refined—like a sunlit private orthodontic atelier that explains every step clearly without pushy sales jargon.

---
— Prompt by VibeFather · https://vibefather.ai/t/clear-aligner-dental-clinic-site · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
