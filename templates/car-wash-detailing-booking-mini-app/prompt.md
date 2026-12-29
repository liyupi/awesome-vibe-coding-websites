# Car Wash Detailing Booking Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A mobile-first car wash, ceramic coating, and mobile detailing booking mini-program for [BRAND], a precision automotive care studio in [CITY]. On mobile viewports (<=640px) the interface renders edge-to-edge as a native mini-app with zero horizontal overflow; on desktop (>640px) it presents a sleek unbranded architectural framed mobile viewport alongside an interactive quick-scenario showcase panel.

- Audience: Car owners, detailing enthusiasts, and local automotive studio operators who want fast bay scheduling, transparent vehicle-class pricing, real-time wash-bay telemetry, and frictionless QR membership check-in.
- Goal: Let drivers pick their vehicle body class, compare wash and ceramic tiers, reserve a bay time slot, inspect live wash-bay telemetry on an interactive canvas, and present a digital wash-pass QR code with full localStorage state persistence.
- Tone: Industrial, precision-engineered, tactile, confident, and uncluttered—like an automotive telemetry instrument cluster built for daily mobile booking.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so all bundled assets load over relative static paths with zero source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) directly in src/main.tsx.
  - Centralize all brand copy, studio bay metadata, vehicle classes, service tiers, add-ons, time slots, live telemetry stages, and pass tiers inside src/content.ts so changing variables cleanly rewrites the entire app.
  - Persist bookings, active wash-bay simulation stage, selected vehicle, saved garage vehicles, and membership credits in localStorage under a namespace derived from [BRAND] slug, with a one-click reset inside the desktop scenario panel.
  - Include crisp CSS spring transitions and prefers-reduced-motion media queries that disable continuous canvas animation and transition delays cleanly.

## Variables
- [BRAND] — Studio brand name (default: "LusterBay Auto"). Fictional car wash or detailing studio name.
- [CITY] — Studio district & city (default: "Harbor District, Portland"). Fictional neighborhood and city shown in the bay header.
- [FLAGSHIP_TIER] — Signature ceramic package name (default: "9H Ceramic Shield"). Top-tier detailing or coating service name.
- [PASS_NAME] — Membership pass tier name (default: "Obsidian Club Pass"). Recurring monthly wash pass label.
- [BAY_COUNT] — Active wash bays (default: "6 Precision Bays"). Facility capacity indicator shown in telemetry strips.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/car-wash-detailing-booking-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/car-wash-detailing-booking-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/car-wash-detailing-booking-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
