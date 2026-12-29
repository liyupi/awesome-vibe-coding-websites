# Pet Grooming Spa Booking Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An interactive mobile-first pet grooming spa, bath package, and daycare booking mini-app for [BRAND] ([STUDIO_DISTRICT]). Runs edge-to-edge as a native mini-program on mobile (<=640px) and inside a sleek architectural framed interactive mobile stage with scenario controls on desktop (1440x900). Features switchable multi-pet profile cards with custom geometric SVG pet portraits, a coat-type and spa add-on package configurator, named groomer and time-slot booking with confirmation bottom sheets, and an interactive 5-step live grooming progress tracker.

- Audience: Urban pet parents booking recurring baths, coat trims, and calm half-day daycare sessions for dogs and cats from their phones.
- Goal: Let pet owners select a pet, configure a coat-matched spa package and add-ons, reserve a groomer slot in under a minute, and track every step from bath to pickup with localStorage persistence.
- Tone: Warm, reassuring, joyful, and craft-forward consumer hospitality with crystal-clear pricing and tactile mini-program polish.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/bricolage-grotesque (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so all assets resolve relatively under static CDN subpaths.
  - Import @fontsource/bricolage-grotesque (600, 700, 800), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (500, 600) in src/main.tsx with zero external font links.
  - Centralize all brand variables, pet profiles, coat multipliers, spa packages, add-on treatments, groomers, relative time slots, and 5-step grooming logs in src/content.ts so swapping variables updates every view cleanly.
  - Persist user-added pets, active booking drafts, confirmed appointments, and live 5-step tracker stage progress in localStorage under a key derived from the brand slug, with a one-tap Reset Demo State action in the desktop stage panel.
  - Implement hash-based client routing (#/, #/book, #/tracker, #/pets) synced with the 4-item bottom tab bar inside the mobile app shell so both direct loads and tab switches work offline without 404s.

## Variables
- [BRAND] — Studio brand name (default: "Paws & Loom"). Fictional pet grooming spa and daycare studio name.
- [STUDIO_DISTRICT] — Neighborhood studio branch (default: "Meadowbrook Studio"). Short studio branch label displayed in the top mini-program bar.
- [PRIMARY_CTA] — Primary booking button label (default: "Book Spa Visit"). Action-oriented CTA on the featured hero package card.
- [DAYCARE_TIER] — Signature daycare lounge name (default: "Botanical Play Lounge"). Fictional half-day / full-day pet daycare tier name.
- [SUPPORT_PHONE] — Studio concierge phone (default: "(503) 555-0194"). Fictional studio reception phone number shown in the pickup pass and help sheet.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/pet-grooming-spa-booking-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/pet-grooming-spa-booking-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/pet-grooming-spa-booking-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
