# Mobile Home Cleaning Service Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A mobile-first home deep-cleaning and appliance care booking, live hourly price calculator, and room-by-room service checklist mini-program for [BRAND] serving [SERVICE_ZONE]. On mobile viewports (<=640px) the interface runs edge-to-edge as a native mini-app with zero horizontal overflow; on desktop (>640px) it presents a bright frosted architectural framed mobile viewport paired with an interactive quick-scenario showcase deck.

- Audience: Apartment residents, busy families, property hosts, and boutique eco-cleaning operators who want transparent room-and-appliance pricing, verified specialist selection, and real-time room checklist accountability.
- Goal: Let homeowners configure room counts and deep-clean add-ons on an interactive SVG apartment floorplan, compute instant hourly fees and team size, pick a vetted cleaner, book a relative arrival window, and check off live room inspection tasks persisted in localStorage.
- Tone: Crisp, sunlit, modular, trustworthy, and calmly organized—like freshly laundered morning linen translated into an effortless pocket home-care planner.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static assets resolve over relative paths with zero source maps.
  - Import @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) directly inside src/main.tsx.
  - Centralize all service copy, zone metadata, cleaning tiers, room pricing rates, appliance add-ons, vetted specialist profiles, room checklists, and saved homes inside src/content.ts so variable swaps rewrite every screen cleanly.
  - Persist room counts, toggled add-ons, selected cleaner, confirmed bookings, room-by-room checklist progress, and saved home profiles in localStorage under a namespace derived from [BRAND], with a one-click reset inside the desktop showcase panel.
  - Apply translucent frosted porcelain surfaces (backdrop-blur-md) with crisp 1px borders, strict WCAG AA contrast, and full prefers-reduced-motion support that pauses continuous canvas shimmer gracefully.

## Variables
- [BRAND] — Home cleaning brand name (default: "NeatNest Care"). Fictional residential deep-cleaning or home-care service name.
- [SERVICE_ZONE] — Service district & city (default: "Midtown & Westside, Austin"). Fictional service area and city shown in the top bar.
- [FLAGSHIP_PACKAGE] — Featured deep-clean tier name (default: "Deep Reset Clean"). Highlighted comprehensive home cleaning tier.
- [ECO_STANDARD] — Eco equipment & supply standard (default: "Plant-Based HEPA Kit"). Equipment and non-toxic supply standard displayed in trust strips.
- [CREW_AVAILABILITY] — Active local cleaning teams (default: "8 Vetted Teams"). Daily team capacity label shown in live availability headers.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-home-cleaning-service-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/mobile-home-cleaning-service-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-home-cleaning-service-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
