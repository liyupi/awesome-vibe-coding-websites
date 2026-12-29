---
name: "Camera Lens Gear Rental Mini-App"
rounded: "full"
colors:
  obsidian_matte_chassis: "#09090B"
  anodized_cage_surface: "#131417"
  machined_gunmetal: "#1E2025"
  precision_knurl_border: "#2C2F36"
  optical_white: "#F4F4F5"
  tungsten_silver: "#A1A1AA"
  cinema_tally_amber: "#F59E0B"
  locker_ready_green: "#22C55E"
  overload_crimson: "#EF4444"
typography:
  rental_house_wordmark_screen_titles_gear_model_designations_and_primary_cta_buttons: { family: "Space Grotesk", weights: [500, 600, 700] }
  gear_feature_callouts_damage_waiver_coverage_summary_and_locker_pickup_instructions: { family: "Inter", weights: [400, 500, 600] }
  focal_lengths_35mm_t1_5_mount_codes_e_rf_l_pl_rig_weight_4_01_kg_daily_rates_and_locker_pins: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "Tight 4px industrial instrument spacing inside the 390px viewport: 16px horizontal gutters, 12px vertical card stacks, 14px anodized module padding, and >=44px touch targets on every mount filter tab, category chip, Add-to-Kit button, shoot-day stepper, waiver toggle, and bottom nav tab. On desktop (>640px), generous 40px outer padding centering a 410px synchronized kit telemetry rail and a 390px minimalist dark architectural mobile viewport shell separated by 52px."
radius: "16px on anodized gear modules and studio locker pass cards, 12px on mount filter capsules, stepper rows, and accessory chips, 6px on crisp monochrome technical spec tags, and 32px clean outer corner radius on the desktop architectural mobile shell."
---

# Camera Lens Gear Rental Mini-App — Design System

## Overview
Build [BRAND], a mobile-first filmmaker and photographer camera body, cinema prime lens, and gimbal rental mini-program operating out of [STUDIO_HUB] with [DEFAULT_MOUNT] flagship kits starting at [BODY_DAILY_RATE]/day and 24/7 automated locker pickup at [LOCKER_CODE]. At viewports <=640px it renders 100% edge-to-edge as a native mobile mini-program with zero outer bezel; on desktop (>640px) it presents a clean minimalist dark architectural mobile viewport container beside a synchronized production kit manifest rail. Core workflows include an E/RF/L/PL mount-compatibility filter, live kit weight and gimbal payload gauge, multi-day shoot-day duration calculator, one-tap accidental damage-waiver toggle, relative pickup window selector, and deterministic SVG studio locker pickup QR pass — all persisted to localStorage with zero external requests and zero calendar dates.

- Audience: Cinematographers, commercial photographers, indie filmmakers reserving cinema primes and camera kits, rental houses building self-serve locker booking apps, and dark industrial UI builders.
- Tone: Monochrome obsidian industrial hardware precision, anodized matte black metal with crisp etched technical engravings, tabular telemetry clarity, and restrained cinema tally-amber highlights.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Matte Chassis** `#09090B` — Primary monochrome dark industrial background for the mobile canvas and desktop stage
- **Anodized Cage Surface** `#131417` — Elevated gear cards, kit weight analyzer panel, calculator blocks, and locker QR card
- **Machined Gunmetal** `#1E2025` — Interactive mount filter rail, recessed payload meter well, and stepper controls
- **Precision Knurl Border** `#2C2F36` — Fine 1px technical hairlines, optical ruler ticks, card frames, and hairline dividers
- **Optical White** `#F4F4F5` — Primary headings, gear model names, focal length engravings, and WCAG AAA numerals
- **Tungsten Silver** `#A1A1AA` — Secondary lens specs, weight units, mount descriptions, and inactive navigation tabs
- **Cinema Tally Amber** `#F59E0B` — Restrained instrument accent for active mount selection, damage waiver shield, and primary pickup CTA
- **Locker Ready Green** `#22C55E` — Mount compatibility match badges, studio bay availability dots, and verified locker unlatch indicator
- **Overload Crimson** `#EF4444` — Mount mismatch alert tag and gimbal payload ceiling warning state

## Typography
- **Rental house wordmark, screen titles, gear model designations, and primary CTA buttons** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Gear feature callouts, damage-waiver coverage summary, and locker pickup instructions** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Focal lengths (35mm T1.5), mount codes (E/RF/L/PL), rig weight (4.01 kg), daily rates, and locker PINs** — JetBrains Mono (OFL), weights 500/600/700. Self-host the font files.

## Layout
- Spacing system: Tight 4px industrial instrument spacing inside the 390px viewport: 16px horizontal gutters, 12px vertical card stacks, 14px anodized module padding, and >=44px touch targets on every mount filter tab, category chip, Add-to-Kit button, shoot-day stepper, waiver toggle, and bottom nav tab. On desktop (>640px), generous 40px outer padding centering a 410px synchronized kit telemetry rail and a 390px minimalist dark architectural mobile viewport shell separated by 52px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% custom code-drawn monochrome industrial SVG technical schematics and Lucide icons with zero external image fetches. Includes a geometric aperture-blade emblem for [BRAND], crisp orthographic vector schematics for cinema camera bodies, cinema prime barrels with knurled focus gear rings, cine zooms, and 3-axis gimbals, optical flange mount icons (E/RF/L/PL), a live linear payload balance gauge, and a deterministic high-contrast SVG studio locker pickup QR matrix.

## Shapes
- Border radius: 16px on anodized gear modules and studio locker pass cards, 12px on mount filter capsules, stepper rows, and accessory chips, 6px on crisp monochrome technical spec tags, and 32px clean outer corner radius on the desktop architectural mobile shell. (token: `full`)

## Components
- Responsive Mobile Shell & Desktop Industrial Showcase (Mobile <=640px: full-viewport flex column with sticky 58px anodized header, independently scrollable active screen, and fixed 68px industrial bottom tab bar. Desktop >640px: centered max-w-[980px] min-h-screen flex items-center justify-center gap-12 px-8 py-6 comfortably fitting inside 1440x900.)
- Sticky Anodized Header & Live Kit Telemetry Pill (58px sticky dark anodized header (bg-[#09090B]/92 backdrop-blur-md border-b border-[#2C2F36]) with crisp tabular badges and strict single-line alignment at 390px.)
- Gear Catalog & E/RF/L/PL Mount-Compatibility Filter (#/catalog) (Sticky anodized mount filter bar + category capsules, compact 12px-spaced gear cards (rounded-[16px], bg-[#131417], border-[#2C2F36]) with left 64px technical SVG schematic bay and right spec/CTA column.)
- Kit Weight Summary & Gimbal Payload Gauge (#/kit) (Top monochrome telemetry card with tabular numeric grid and segmented payload progress gauge, mount verification pill, interactive item manifest list, accessory add-on chips, and primary CTA.)
- Shoot-Day Duration Calculator & Damage-Waiver Toggle (#/schedule) (Anodized duration stepper + 4-pill preset grid, 2x2 relative pickup slot buttons (>=48px touch height), tactile damage-waiver toggle module, and tabular JetBrains Mono pricing ledger.)
- Studio Locker Pickup QR & Bay Access Pass (#/locker) (Centered high-contrast QR viewport card with optical corner reticles, mono PIN + copy row, interactive bay latch control, compact verified kit manifest, and subtle credit footer.)

## Do's and Don'ts
- Don't: Do NOT use any real camera, lens, gimbal, media card, or hard-case brand names or trademarks; keep every body, lens, accessory, and studio house 100% fictional.
- Don't: Do NOT draw a fake commercial smartphone bezel, notch, Dynamic Island, or hardware brand logo on the desktop showcase shell; keep desktop framing a clean minimalist dark architectural viewport container, and render 100% edge-to-edge with zero outer chrome at <=640px.
- Don't: Do NOT display any calendar years, specific calendar dates, or copyright years anywhere in the UI (use strictly relative labels like 'Today 17:00', 'Tomorrow 06:30', '3 Shoot Days').
- Don't: Do NOT make any external network requests, CDN font links, external image fetches, or backend API calls; bundle everything locally and persist state in localStorage.
- Don't: Do NOT emit source maps in dist/ or cause any horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT mention VibeFather anywhere inside the app content other than the optional [CREDIT] attribution.

## Motion
- Switching mount filters (All / E / RF / L / PL) slides the crisp optical white/amber indicator across the anodized mount rail in 180ms and cross-fades compatible gear cards.
- Adding or removing a cinema lens or body smoothly interpolates the Kit Weight Summary and Gimbal Payload Headroom bar over 220ms with tabular numeric updates.
- Toggling the Damage Waiver switch triggers a crisp 160ms mechanical slide detent and immediately recalculates the security hold ($1,500 -> $0) and itemized total.
- Tapping Test Locker Latch on the QR pass pulses the Locker Ready Green status beacon in 200ms and swaps bay state cleanly.
- All instrument transitions and status pulses strictly honor prefers-reduced-motion: reduce.

## Imagery
100% custom code-drawn monochrome industrial SVG technical schematics and Lucide icons with zero external image fetches. Includes a geometric aperture-blade emblem for [BRAND], crisp orthographic vector schematics for cinema camera bodies, cinema prime barrels with knurled focus gear rings, cine zooms, and 3-axis gimbals, optical flange mount icons (E/RF/L/PL), a live linear payload balance gauge, and a deterministic high-contrast SVG studio locker pickup QR matrix.

## Tone
Monochrome obsidian industrial hardware precision, anodized matte black metal with crisp etched technical engravings, tabular telemetry clarity, and restrained cinema tally-amber highlights.

---
— Prompt by VibeFather · https://vibefather.ai/t/camera-lens-gear-rental-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
