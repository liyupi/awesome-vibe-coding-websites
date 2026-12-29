# Barber Grooming Chair Booking Mini App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An interactive mobile-first classic barbershop and master stylist appointment booking mini-program for [BRAND] in [NEIGHBORHOOD]. Delivers a native edge-to-edge mobile shell on <=640px viewports and a sleek neutral framed interactive mobile showcase paired with scenario controls on desktop (1440x900). Features multi-service haircut and beard bundling with automatic duration and price savings, master barber portfolio cards with live chair availability dots, a tactile relative-day and time-slot booking grid, a warm-paper perforated appointment reminder pass, and an 8-stamp loyalty cut counter backed by localStorage.

- Audience: Independent barbershops, craft grooming parlors, boutique salons, and indie builders shipping local-service booking mini-programs and mobile web apps.
- Goal: Create an unmistakable editorial dark-and-warm-paper grooming mini-app where every booking flow—service bundling, barber selection, time-slot picking, reminder toggles, and loyalty check-in stamps—works end to end on first click with zero external assets.
- Tone: Refined, warm, heritage craft grooming — unhurried editorial serif elegance paired with crisp modern booking precision.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts.
  - Import @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) locally in src/main.tsx.
  - Centralize brand variables ([BRAND], [BRAND_SLUG], [NEIGHBORHOOD], [MEMBER_NAME], [SHOP_ADDRESS]), 6 grooming services, 4 fictional master barbers with chair schedules, pre-populated active appointment, and initial 6/8 loyalty card data in src/content.ts.
  - Create src/components/GroomingArt.tsx containing bespoke code-drawn SVG illustrations: the crossed straight-razor & alder-leaf brand crest, 4 distinct editorial chiaroscuro SVG master barber medallions (tailored craft profiles, zero plain initials circles), 3 SVG grooming contour diagrams (Scissor Taper, Executive Part, Sculpted Beard), embossed loyalty wax-seal stamp art, and a geometric SVG check-in pass code.
  - Create src/utils/sound.ts using the Web Audio API to synthesize soft, muted mechanical shear snips, warm paper ticket ticks, and a leather stamp thud after the first user gesture, controlled by a visible Mute/Unmute toggle.
  - Persist selected bundle, confirmed bookings, reminder preferences, loyalty stamp count, redeemable voucher state, and member grooming notes in localStorage under [BRAND_SLUG]_booking_v1 with a one-click Reset Demo action.

## Variables
- [BRAND] — Barbershop name (default: "Alder & Blade"). Fictional craft barbershop name displayed in the masthead and appointment ticket.
- [BRAND_SLUG] — Storage & app slug (default: "alder-blade"). Lowercase identifier used for localStorage keys and pass codes.
- [NEIGHBORHOOD] — Shop district (default: "West End Arcade"). Fictional neighborhood or quarter shown beneath the barbershop title.
- [MEMBER_NAME] — Guest profile name (default: "Daniel Brooks"). Fictional returning client name printed on the booking pass and loyalty card.
- [SHOP_ADDRESS] — Shop street address (default: "412 Foundry Row, Unit 3"). Invented street address printed on the warm-paper appointment reminder ticket.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/barber-grooming-chair-booking-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/barber-grooming-chair-booking-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/barber-grooming-chair-booking-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
