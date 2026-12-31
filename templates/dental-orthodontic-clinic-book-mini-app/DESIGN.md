---
name: "Dental & Aligner Clinic Booking Mini-App"
rounded: "full"
colors:
  warm_porcelain_paper: "#F7F4EE"
  frosted_alabaster_glass: "#FFFFFF"
  soft_linen_tray: "#EFEAE0"
  deep_pine_ink: "#162421"
  muted_sage_ink: "#526560"
  clinical_eucalyptus_teal: "#0E7C7B"
  mint_enamel_tint: "#D8F0EC"
  warm_apricot_coral: "#D96B43"
  sandstone_hairline: "#E2DBCE"
typography:
  editorial_display_view_titles: { family: "Fraunces", weights: [500, 600] }
  app_interface_labels_clinical_body: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  wear_timers_slot_times_tray_numbers_fee_readouts: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "True 3-breakpoint responsive app geometry with zero fake phone bezel: Mobile (<768px) uses 16px horizontal gutters, 16px vertical card spacing, 48px minimum touch targets, and 88px bottom safe padding above the fixed bottom tab bar; Tablet (768px-1199px) switches to an 80px-220px left rail with 24px gutters and 2-column content cards; Desktop (>=1200px) uses a fixed 252px left navigation rail plus a centered max-w-6xl fluid workspace with 24px-28px Bento grid gaps and generous 24px internal card padding."
radius: "Soft architectural curvature throughout: 24px (rounded-3xl) on hero glass containers and bottom sheets, 20px (rounded-2xl) on Bento cards and specialist panels, 14px (rounded-xl) on time-slot buttons and inputs, and 9999px (rounded-full) on filter pills, status dots, and progress tracks."
---

# Dental & Aligner Clinic Booking Mini-App — Design System

## Overview
Build a calm, ultra-clean responsive dental clinic appointment booking and clear-aligner care-plan mini-app for [BRAND] in [CITY]. The app opens directly into a rich, pre-populated patient Care Hub featuring an interactive anatomical SVG dental arch focus selector, specialist dentist schedule grid, live daily clear-aligner wear-hour progress ring with tray-change tracker, and a transparent treatment fee estimator—all persisting smoothly in localStorage with zero backend dependencies.

- Audience: Existing clear-aligner orthodontic patients tracking daily wear habits and prospective dental patients comparing transparent fees and booking specialist chair visits from mobile or desktop.
- Tone: Calm, reassuring, clinically precise, transparent, and tactile—like a Scandinavian architectural wellness clinic rather than a sterile hospital portal.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Porcelain Paper** `#F7F4EE` — Primary full-viewport background canvas with an ultra-subtle organic paper warmth that replaces harsh clinical white.
- **Frosted Alabaster Glass** `#FFFFFF` — Primary translucent glass card surface (used at 78% opacity with 18px backdrop blur and soft inner top highlight).
- **Soft Linen Tray** `#EFEAE0` — Inset segmented controls, inactive time-slot chips, unselected tooth fill tones, and recessed metric wells.
- **Deep Pine Ink** `#162421` — Primary display serif headlines, body copy, and key numerical metrics (WCAG AAA contrast on Warm Porcelain).
- **Muted Sage Ink** `#526560` — Secondary descriptions, specialist credentials, helper notes, and subtle axis labels (WCAG AA compliant).
- **Clinical Eucalyptus Teal** `#0E7C7B` — Signature primary accent for active dental arch enamel highlights, daily aligner wear progress ring, selected booking slots, and primary action buttons.
- **Mint Enamel Tint** `#D8F0EC` — Soft luminous fill behind selected focus badges, active navigation pills, and verified care-plan indicators.
- **Warm Apricot Coral** `#D96B43` — Secondary warm accent visible in the Care Hub hero and aligner view—marks tray-change countdowns, meal-pause state, active focus callout dots, and benefit savings.
- **Sandstone Hairline** `#E2DBCE` — Crisp 1px structural borders on frosted glass cards, schedule dividers, and tabular fee rows.

## Typography
- **Editorial Display & View Titles** — Fraunces (OFL), weights 500/600. Self-host the font files.
- **App Interface, Labels & Clinical Body** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Wear Timers, Slot Times, Tray Numbers & Fee Readouts** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: True 3-breakpoint responsive app geometry with zero fake phone bezel: Mobile (<768px) uses 16px horizontal gutters, 16px vertical card spacing, 48px minimum touch targets, and 88px bottom safe padding above the fixed bottom tab bar; Tablet (768px-1199px) switches to an 80px-220px left rail with 24px gutters and 2-column content cards; Desktop (>=1200px) uses a fixed 252px left navigation rail plus a centered max-w-6xl fluid workspace with 24px-28px Bento grid gaps and generous 24px internal card padding.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% crisp code-drawn SVG architectural and anatomical clinical graphics plus Lucide icons—no external bitmap photography or stock assets. The visual centerpiece is a detailed dual-arch anatomical SVG dental map (16 upper and 16 lower sculpted tooth silhouettes arranged along natural parabolic curves with layered porcelain enamel gradients, gum-line contour, translucent aligner tray sheen overlay, and interactive zone hit targets). Specialist profiles use custom geometric mid-century clinical portrait medallions drawn cleanly in SVG with distinct warm terracotta, eucalyptus, and sand palettes rather than bare initials circles.

## Shapes
- Border radius: Soft architectural curvature throughout: 24px (rounded-3xl) on hero glass containers and bottom sheets, 20px (rounded-2xl) on Bento cards and specialist panels, 14px (rounded-xl) on time-slot buttons and inputs, and 9999px (rounded-full) on filter pills, status dots, and progress tracks. (token: `full`)

## Components
- Adaptive App Shell (Left Rail on >=768px / Bottom Tab Bar on <768px) (Full-viewport CSS grid/flex shell (`min-h-screen bg-[#F7F4EE]`). Desktop uses `md:pl-[252px]` with a fixed left translucent frosted-paper rail (`border-r border-[#E2DBCE] bg-[#F7F4EE]/90 backdrop-blur-xl`); mobile hides the left rail and fixes the bottom tab bar (`fixed inset-x-0 bottom-0 z-40 h-[72px] border-t border-[#E2DBCE] bg-white/88 backdrop-blur-xl`). Zero horizontal overflow at 390px and 1440px.)
- Patient Care Pulse Header (Responsive flex header with serif H1 (`Fraunces`, 28px mobile / 34px desktop) on the left and two equal-height frosted status cards (`rounded-2xl`, `border-[#E2DBCE]`) on the right.)
- Hero Visual Anchor: Interactive Anatomical SVG Dental Arch Focus Selector (Full-width frosted alabaster glass card (`rounded-3xl bg-white/80 backdrop-blur-xl border border-[#E2DBCE] p-5 md:p-7`) with an internal 12-column desktop split: 7 columns for the interactive anatomical SVG arch stage (on a soft radial warm-porcelain backdrop with upper/lower arch legend and tap hint) and 5 columns for the dynamic Focus Care Card.)
- Care Hub Bento Workspace: Live Wear Ring Snapshot & Confirmed Visits (1-column stack on mobile (`gap-4`), balanced 2-column grid (`lg:grid-cols-12` with 5 cols for Wear Ring card + 7 cols for Visits & Specialists card) on tablet/desktop.)
- Treatment Filter Ribbon & Relative Clinic Day Selector (Sticky-friendly stacked control bar inside a frosted glass container (`rounded-2xl p-4`), horizontally scrollable pill groups on mobile with clean touch targets (`min-h-[44px]`).)
- Specialist Dentist Schedule Grid (Asymmetric 12-column desktop workspace (`lg:grid-cols-12 gap-6`): 7 columns for the specialist schedule card stack and 5 columns for the sticky right Booking Summary & Confirmation Panel. On mobile (<1024px), tapping any open slot opens the Confirmation Panel as a smooth slide-up bottom sheet.)

## Do's and Don'ts
- Don't: Never draw a fake smartphone frame, device bezel, notch, Dynamic Island, or simulated phone status bar around the app—the browser viewport itself is the responsive app.
- Don't: Never hardcode any calendar year (such as 2024, 2025, 2026, or 2027) or calendar dates (such as May 14 or 03/22) anywhere in the UI, appointments, or charts—use only relative weekday and cycle labels (Today · Mon, Thu · 10:30 AM, Day 11 of 14, Tray 09 of 18).
- Don't: Never mention any real clear-aligner trademarks, orthodontic brands, dental chains, or competitor products.
- Don't: Never leave the first screen empty or behind a login wall—pre-populate the Care Hub, upcoming visits, aligner wear progress, and fee estimator with rich realistic fictional data on first load.
- Don't: Never include a backend, external API calls, analytics scripts, or CDN <link>/<script> tags (including Google Fonts CDN).
- Don't: Never ship source maps in production (build.sourcemap must be false) or copy src/ into dist/.
- Don't: Never hide full sections with clip-path or opacity:0 waiting for an IntersectionObserver—content must be visible immediately on load.
- Don't: Never cause horizontal page overflow on 390x844 mobile or cramped narrow columns on 1440x900 desktop.
- Don't: Never reference VibeFather inside clinic copy, sample emails, or variable defaults (only the optional subtle [CREDIT] link in the navigation rail footer).

## Motion
- Anatomical dental arch transitions: smoothly animate SVG tooth fill opacity, enamel glow filter, and focus guide arcs over 260ms cubic-bezier(0.22, 1, 0.36, 1) whenever a user clicks a tooth zone or treatment focus pill.
- Daily wear progress ring: stroke-dashoffset animates smoothly over 450ms ease-out when wear duration changes or mode switches between Wearing (Eucalyptus Teal #0E7C7B) and Meal Pause (Warm Apricot Coral #D96B43), with a subtle breathing pulse dot beside the live timer.
- View transitions and drawers: subtle 180ms translateY(6px) + opacity fade when switching between #/, #/book, #/aligner, and #/fees (content always visible by default without scroll-clipping traps); mobile booking drawer slides up with a 280ms spring ease.
- Tactile press detents: interactive slot pills, focus tabs, and checklist toggles scale to 0.98 on pointer press with crisp border/tint elevation on hover.
- Reduced motion compliance: wrap all keyframe pulses, ring sweeps, and slide transitions in @media (prefers-reduced-motion: reduce) so motion degrades instantly to crisp static state changes.

## Imagery
100% crisp code-drawn SVG architectural and anatomical clinical graphics plus Lucide icons—no external bitmap photography or stock assets. The visual centerpiece is a detailed dual-arch anatomical SVG dental map (16 upper and 16 lower sculpted tooth silhouettes arranged along natural parabolic curves with layered porcelain enamel gradients, gum-line contour, translucent aligner tray sheen overlay, and interactive zone hit targets). Specialist profiles use custom geometric mid-century clinical portrait medallions drawn cleanly in SVG with distinct warm terracotta, eucalyptus, and sand palettes rather than bare initials circles.

## Tone
Calm, reassuring, clinically precise, transparent, and tactile—like a Scandinavian architectural wellness clinic rather than a sterile hospital portal.

---
— Prompt by VibeFather · https://vibefather.ai/t/dental-aligner-clinic-booking-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
