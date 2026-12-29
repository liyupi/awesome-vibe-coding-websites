---
name: "Mobile Warranty Receipt Vault App"
rounded: "full"
colors:
  daylight_mist_canvas: "#F4F6F9"
  frosted_paper_glass: "#FFFFFF"
  porcelain_hairline: "#E2E8F0"
  charcoal_slate_ink: "#111827"
  muted_workspace_slate: "#5B6778"
  calm_cobalt_focus: "#2563EB"
  coverage_safe_emerald: "#0F9D76"
  expiring_soon_amber: "#D97706"
  quiet_studio_violet: "#7C3AED"
typography:
  vault_wordmark_screen_headings_gear_model_names_and_primary_action_buttons: { family: "Plus Jakarta Sans", weights: [500, 600, 700, 800] }
  claim_readiness_checklist_items_merchant_specs_resale_descriptions_and_form_helper_text: { family: "Inter", weights: [400, 500, 600] }
  serial_numbers_nb14_8842_kx9_receipt_ids_ks_4918_months_remaining_and_estimated_resale_values: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "Tranquil 4px calm-workspace grid inside the 390px viewport: 16px horizontal padding, 12px vertical card spacing, 14px frosted card padding, and >=44px touch targets on every category filter pill, gear card, Add Gear button, serial copy action, claim checkbox, condition toggle, and bottom nav tab. On desktop (>640px), serene 40px breathing room centering a 410px synchronized vault overview rail and a 390px minimalist frosted architectural mobile viewport shell separated by 52px."
radius: "20px on frosted vault summary cards and digital receipt cards, 14px on gear warranty rows, claim steps, and resale breakdown cards, 9999px on category pills, status badges, and condition capsules, 24px top radius on the Add Gear sheet, and 34px clean outer corner radius on the desktop architectural mobile shell."
---

# Mobile Warranty Receipt Vault App — Design System

## Overview
Build [BRAND], a mobile-first electronics, appliance, and personal gear warranty and receipt vault app for [OWNER_NAME] organizing [VAULT_SPACE] with [COVERAGE_TERM] tracking and [CURRENCY_SYMBOL] resale estimates. At viewports <=640px it renders 100% edge-to-edge as a native mobile app with zero outer bezel; on desktop (>640px) it presents a clean minimalist frosted-daylight architectural mobile viewport showcase beside a synchronized vault overview rail. Core workflows include visual remaining warranty coverage progress bars filterable across Audio, Laptop, and Home gear (with an interactive Add Gear drawer), a serial-number & vector digital receipt drawer with one-tap copy, a one-tap warranty claim readiness checklist per device, and an estimated resale value summary with live Mint/Good/Fair condition math — all persisted to localStorage with zero backend calls and zero calendar dates.

- Audience: Tech enthusiasts, remote professionals, and households organizing electronics warranties, serial numbers, digital receipts, and resale equity, plus calm minimal mobile UI builders.
- Tone: Calm workspace clarity and frosted-daylight minimalism: quiet Scandinavian utility, crisp tabular precision, gentle elevation, zero visual noise.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Daylight Mist Canvas** `#F4F6F9` — Primary calm-workspace frosted-daylight background for the mobile canvas and desktop stage
- **Frosted Paper Glass** `#FFFFFF` — Clean elevated gear cards, serial receipt drawer, claim cards, and resale summary sheet (92-98% opacity)
- **Porcelain Hairline** `#E2E8F0` — Crisp 1px calm workspace card borders, recessed coverage progress tracks, and receipt perforation rules
- **Charcoal Slate Ink** `#111827` — Primary headings, gear titles, serial codes, resale totals, and WCAG AAA minimal body text
- **Muted Workspace Slate** `#5B6778` — Secondary store labels, relative coverage subtitles, depreciation captions, and inactive tab labels
- **Calm Cobalt Focus** `#2563EB` — Primary action CTAs, active tab highlight, Add Gear button, and Laptop category indicator
- **Coverage Safe Emerald** `#0F9D76` — Healthy warranty remaining progress bars (>30% left), verified receipt badges, and completed claim steps
- **Expiring Soon Amber** `#D97706` — Expiring warranty alert pills (<=30% remaining) and Home appliance renewal attention badges
- **Quiet Studio Violet** `#7C3AED` — Audio gear category pills, extended care badges, and delicate frosted daylight tint

## Typography
- **Vault wordmark, screen headings, gear model names, and primary action buttons** — Plus Jakarta Sans (OFL), weights 500/600/700/800. Self-host the font files.
- **Claim readiness checklist items, merchant specs, resale descriptions, and form helper text** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Serial numbers (NB14-8842-KX9), receipt IDs (#KS-4918), months remaining, and estimated resale values** — JetBrains Mono (OFL), weights 500/600/700. Self-host the font files.

## Layout
- Spacing system: Tranquil 4px calm-workspace grid inside the 390px viewport: 16px horizontal padding, 12px vertical card spacing, 14px frosted card padding, and >=44px touch targets on every category filter pill, gear card, Add Gear button, serial copy action, claim checkbox, condition toggle, and bottom nav tab. On desktop (>640px), serene 40px breathing room centering a 410px synchronized vault overview rail and a 390px minimalist frosted architectural mobile viewport shell separated by 52px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% custom code-drawn calm-workspace frosted SVG artwork and Lucide icons with zero external image fetches. Includes a minimalist interlocked vault-shield emblem for [BRAND], clean vector category illustrations for Laptop, Audio, and Home appliances, a crisp SVG thermal/digital receipt header with deterministic verification barcode and stamp emblem, radial claim-readiness SVG ring, and horizontal category resale retention bar chart.

## Shapes
- Border radius: 20px on frosted vault summary cards and digital receipt cards, 14px on gear warranty rows, claim steps, and resale breakdown cards, 9999px on category pills, status badges, and condition capsules, 24px top radius on the Add Gear sheet, and 34px clean outer corner radius on the desktop architectural mobile shell. (token: `full`)

## Components
- Responsive Mobile Shell & Desktop Frosted Vault Stage (Mobile <=640px: full-viewport flex column with sticky 58px frosted minimal header, independently scrollable view area, and fixed 68px frosted bottom tab bar. Desktop >640px: centered max-w-[980px] min-h-screen flex items-center justify-center gap-12 px-8 py-6 comfortably fitting within 1440x900.)
- Sticky Frosted Vault Header & Quick Add Trigger (58px sticky frosted header (bg-white/90 backdrop-blur-md border-b border-[#E2E8F0]) with clean spacing and zero text wrapping at 390px.)
- Visual Coverage Remaining Progress Vault (#/vault) (Compact 3-stat frosted summary card, horizontal category pills, stacked 12px-spaced warranty cards (rounded-[16px], p-3.5) with crisp 6px rounded progress tracks, and smooth slide-up quick drawer.)
- Serial-Number & Digital Receipt Drawer (#/receipts) (Horizontal item selector strip, elevated crisp white receipt proof sheet (rounded-[20px], border-[#E2E8F0]) with tabular JetBrains Mono fields, SVG barcode, and primary action button.)
- One-Tap Warranty Claim Readiness Checklist (#/claims) (Compact device picker, radial SVG progress summary banner, 5 tactile >=52px checklist rows with emerald check circles, editable symptom note field, and full-width Cobalt CTA.)
- Estimated Resale Value Portfolio Summary (#/value) (Frosted hero valuation card with 3-pill condition toggle, horizontal SVG category bar chart, ranked tabular resale rows with zero wrapping at 390px, and clean footer credit.)

## Do's and Don'ts
- Don't: Do NOT use any real consumer electronics, laptop, headphone, smartphone, or home appliance brands or real retail chain names; keep every device, merchant, and vault brand 100% fictional.
- Don't: Do NOT draw a fake commercial smartphone bezel, notch, Dynamic Island, or hardware brand silhouette on the desktop showcase container; keep desktop framing a clean minimalist frosted-daylight architectural viewport shell, and render 100% edge-to-edge with zero outer chrome at <=640px.
- Don't: Do NOT display any calendar years, calendar purchase/expiry dates, or copyright years anywhere in the UI (including inside digital receipts — use strictly relative durations like '16 mos left of 24-mo', '2 mos left', 'Purchased 8 mos ago').
- Don't: Do NOT make any external network requests, CDN font links, external image fetches, or backend API calls; bundle everything locally and persist state in localStorage.
- Don't: Do NOT emit source maps in dist/ or cause any horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT mention VibeFather anywhere inside the app content other than the optional [CREDIT] attribution.

## Motion
- Filtering between All, Audio, Laptop, and Home smoothly animates the active capsule and refines the gear warranty cards in 180ms.
- Opening the Serial-Number & Receipt Drawer slides the clean frosted paper receipt sheet upward with subtle elevation over 220ms.
- Tapping any warranty claim checklist row smoothly fills the Coverage Safe Emerald checkmark and updates the radial readiness ring in 200ms.
- Switching Resale Condition Grade between Mint, Good, and Fair smoothly updates estimated portfolio equity and category retention bars in 200ms.
- All sheet slides and progress transitions strictly respect prefers-reduced-motion: reduce.

## Imagery
100% custom code-drawn calm-workspace frosted SVG artwork and Lucide icons with zero external image fetches. Includes a minimalist interlocked vault-shield emblem for [BRAND], clean vector category illustrations for Laptop, Audio, and Home appliances, a crisp SVG thermal/digital receipt header with deterministic verification barcode and stamp emblem, radial claim-readiness SVG ring, and horizontal category resale retention bar chart.

## Tone
Calm workspace clarity and frosted-daylight minimalism: quiet Scandinavian utility, crisp tabular precision, gentle elevation, zero visual noise.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-warranty-receipt-vault-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
