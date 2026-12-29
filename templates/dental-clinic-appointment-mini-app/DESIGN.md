---
name: "Dental Clinic Appointment Mini-App"
rounded: "full"
colors:
  daylight_mist: "#EEF5F8"
  frosted_porcelain: "#FFFFFF"
  glacier_surface: "#E3EFF4"
  clinical_cerulean: "#0284C7"
  botanical_mint: "#0D9488"
  soft_coral_alert: "#E11D48"
  deep_slate_ink: "#0F172A"
  calm_steel: "#475569"
  crystal_hairline: "#CBDCE6"
typography:
  display_app_headers: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  body_clinical_controls: { family: "Inter", weights: [400, 500, 600] }
  tooth_codes_wear_telemetry_pass_ids: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Airy native mobile rhythm on <=640px with 16px side gutters, 12px vertical card rhythm, >=44px tap targets, and a 68px frosted sticky bottom tab bar. On desktop (>640px), centered two-column sunlit studio showcase (max-w-1160px, 48px gap) balancing the 396px x 812px framed mobile viewport beside a 420px scenario deck."
radius: "Soft ceramic precision: 20px for primary frosted cards and bottom sheets, 14px for tooth-chart well and specialist cards, 9999px for symptom chips and status pills, and 36px for the unbranded desktop viewport frame."
---

# Dental Clinic Appointment Mini-App — Design System

## Overview
A mobile-first dental and orthodontics clinic booking, tooth-chart triage, and oral care timeline mini-program for [BRAND] in [CLINIC_BRANCH]. On mobile viewports (<=640px) the app runs edge-to-edge as a native mini-program with zero horizontal overflow; on desktop (>640px) it presents a bright frosted architectural framed mobile viewport paired with an interactive quick-scenario control panel.

- Audience: Dental patients, clear-aligner wearers, families managing checkups, and modern dental clinic operators seeking low-anxiety mobile scheduling, visual symptom triage, and contactless check-in.
- Tone: Calm, airy, clinical yet reassuring, uncluttered, and daylight-luminous—like a serene ceramic architectural clinic turned into a pocket care companion.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Daylight Mist** `#EEF5F8` — Primary cool morning mobile app backdrop and airy desktop canvas
- **Frosted Porcelain** `#FFFFFF` — Translucent frosted cards, bottom sheets, and desktop control deck surfaces
- **Glacier Surface** `#E3EFF4` — Recessed tooth-chart tray, segmented pill wells, and subtle metadata chips
- **Clinical Cerulean** `#0284C7` — Primary accent for selected teeth, active time slots, aligner wear dial, and primary CTAs
- **Botanical Mint** `#0D9488` — Secondary accent for open-suite live pills, aligner streak badges, and confirmed status checks
- **Soft Coral Alert** `#E11D48` — Targeted symptom markers (sensitivity or tenderness flags) on selected dental arch teeth
- **Deep Slate Ink** `#0F172A` — High-contrast clinical titles, specialist names, and tabular pricing
- **Calm Steel** `#475569` — Secondary clinical descriptions, credentials, and duration captions
- **Crystal Hairline** `#CBDCE6` — Crisp 1px frosted card borders, tooth-arch dividers, and architectural frame seams

## Typography
- **Display & App Headers** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Body & Clinical Controls** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Tooth Codes, Wear Telemetry & Pass IDs** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Airy native mobile rhythm on <=640px with 16px side gutters, 12px vertical card rhythm, >=44px tap targets, and a 68px frosted sticky bottom tab bar. On desktop (>640px), centered two-column sunlit studio showcase (max-w-1160px, 48px gap) balancing the 396px x 812px framed mobile viewport beside a 420px scenario deck.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% crisp code-drawn graphics with zero external requests: an anatomical-minimalist SVG upper and lower dental arch chart with 20 individually clickable teeth, geometric ceramic brand emblem SVG, illustrated abstract SVG specialist avatar badges, an interactive HTML5 Canvas aligner wear halo, a deterministic SVG QR clinic check-in matrix, and Lucide vector iconography.

## Shapes
- Border radius: Soft ceramic precision: 20px for primary frosted cards and bottom sheets, 14px for tooth-chart well and specialist cards, 9999px for symptom chips and status pills, and 36px for the unbranded desktop viewport frame. (token: `full`)

## Components
- Dual-Mode Frosted App Shell & Desktop Scenario Showcase (CSS responsive breakpoint at 640px (`sm:`). Mobile uses single full-bleed flex-col shell with scrollable content body and sticky bottom bar. Desktop uses centered `min-h-screen flex items-center justify-center px-8 py-6` two-column showcase (`gap-12`) keeping the entire mobile shell and scenario deck comfortably visible within 1440x900.)
- Frosted Clinic Top Bar & Care Mode Switch (56px translucent frosted header (`bg-white/85 backdrop-blur-md`) with 1px #CBDCE6 divider and sleek pill toggle bar underneath.)
- Book Tab — Interactive SVG Tooth-Chart Symptom Selector (Full-width rounded-2xl frosted card inside 16px horizontal padding with centered SVG arch (`viewBox` cleanly scaled to 0px overflow), live selected-tooth mono pills, and wrap-safe horizontal symptom chip row.)
- Book Tab — Care Packages, Dentist Picker & Schedule Drawer (12px stacked frosted cards, horizontal scroll-snap specialist row (zero page overflow), 4-column `min-h-[44px]` slot grid, floating docked action bar, and modal bottom sheet strictly bounded inside the mobile shell.)
- Aligner Tab — Wear-Day Streak Tracker & Oral Care Timeline (Full-width frosted wear-dial card with centered Canvas/SVG ring, 2-column streak KPI strip + 7-bar micro visualization, and clean vertical timeline with cerulean/mint progress rail.)
- Check-In Tab — Digital Clinic Card & Deterministic SVG QR (Elevated glass clinic pass card, centered QR optical frame with 1px hairline border, full-width primary action button, and clean tappable checklist rows.)

## Do's and Don'ts
- Don't: No backend, API calls, external network requests, stock photos, remote image URLs, or CDN font links; every visual and font must be 100% local and code-drawn.
- Don't: No calendar dates, month names, or years anywhere in the UI, visit history, aligner streak bars, check-in card, or footer.
- Don't: No real dental clinic chains, real orthodontic product trademarks, real dentist names, or recognizable commercial smartphone hardware silhouettes/notches on the desktop showcase frame.
- Don't: Never render a desktop phone bezel or side showcase panel on mobile viewports (<=640px); at 390x844 the interface must be 100% edge-to-edge native mobile with zero horizontal overflow.
- Don't: No source maps in production build (build.sourcemap: false) and keep dist/ well under 20 MB.
- Don't: No empty states on initial load; pre-populate a selected tooth symptom, specialist schedule slots, active aligner tray progress, digital check-in pass, and family profiles immediately.
- Don't: Never hide visible sections with opacity: 0 or clip-path waiting for IntersectionObserver; content renders immediately and respects prefers-reduced-motion.
- Don't: No mention of VibeFather anywhere inside the mobile app UI except an optional discreet [CREDIT] link on the desktop showcase footer.

## Motion
- 180ms cubic-bezier(0.22, 1, 0.36, 1) sliding pill highlight across symptom chips and bottom navigation tabs
- 240ms damped slide-up bottom sheet with translucent mist backdrop dim for Booking Confirmation and Add Family Member drawers
- Smooth SVG tooth highlight pulse and enamel glow when toggling individual teeth on the interactive dental arch
- Gentle 60fps HTML5 Canvas translucent daylight aura ring behind the Aligner Wear-Day dial, pausing cleanly under prefers-reduced-motion

## Imagery
100% crisp code-drawn graphics with zero external requests: an anatomical-minimalist SVG upper and lower dental arch chart with 20 individually clickable teeth, geometric ceramic brand emblem SVG, illustrated abstract SVG specialist avatar badges, an interactive HTML5 Canvas aligner wear halo, a deterministic SVG QR clinic check-in matrix, and Lucide vector iconography.

## Tone
Calm, airy, clinical yet reassuring, uncluttered, and daylight-luminous—like a serene ceramic architectural clinic turned into a pocket care companion.

---
— Prompt by VibeFather · https://vibefather.ai/t/dental-clinic-appointment-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
