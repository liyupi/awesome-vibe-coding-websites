# Pilates Yoga Studio Booking Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An interactive mobile-first reformer pilates and boutique yoga class booking mini-app for [BRAND] at [STUDIO_LOCATION], featuring [STUDIO_ROOM] for member [MEMBER_NAME]. Guests browse a weekly horizontal day strip, pick exact numbered reformer beds on an architectural SVG studio floorplan, toggle priority waitlists, explore instructor specialties, manage a class-pack credit wallet, and check in with an animated QR studio pass.

- Audience: Boutique wellness studio members booking weekly reformer and yoga sessions on mobile phones, plus studio founders and product designers reviewing the complete booking and check-in experience on desktop.
- Goal: Deliver a calm, unhurried luxury booking experience with visual reformer bed picking, transparent credit pack management, effortless waitlist controls, and an instant studio check-in pass backed entirely by deterministic client-side state.
- Tone: Serene, tactile, refined, and architectural — like an alabaster plaster wellness sanctuary paired with an editorial print lookbook.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static hosting under any subpath emits clean minified bundles with zero source maps.
  - Import @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Define alabaster & sage tokens, gentle easing curves (--ease-calm: cubic-bezier(0.22, 1, 0.36, 1)), QR light-sweep keyframes, and prefers-reduced-motion rules in src/index.css.
  - Centralize studio branding, weekly Mon–Sun class schedule, 10-carriage studio floorplan definitions, 4 instructor profiles, credit pack tiers, initial reservation, and desktop scenario presets in src/content.ts.
  - Persist booked classes, chosen reformer carriage IDs, waitlist priority/auto-enroll switches, credit wallet balance, credit activity log, grip-sock add-ons, and checked-in state in localStorage under a brand-derived key, with a Reset Studio option.
  - Synchronize hash routes (#/, #/instructors, #/wallet, #/pass) with React state so tab navigation and desktop scenario presets update the URL cleanly.

## Variables
- [BRAND] — Studio name (default: "Solstice Movement"). Fictional boutique pilates and yoga studio name shown in the header, floorplan, and check-in pass.
- [STUDIO_LOCATION] — Studio address (default: "248 Mercer Loft, SoHo"). Invented street address displayed on the schedule header and digital studio pass.
- [STUDIO_ROOM] — Primary studio room (default: "Sunlit Room A · Reformer"). Room title shown atop the interactive reformer floorplan picker.
- [MEMBER_NAME] — Member name (default: "Camille Laurent"). Fictional member name displayed on the credit wallet card and check-in QR pass.
- [CURRENCY] — Currency symbol (default: "$"). Currency prefix used on class pack prices and studio add-ons.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/pilates-yoga-studio-booking-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/pilates-yoga-studio-booking-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/pilates-yoga-studio-booking-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
