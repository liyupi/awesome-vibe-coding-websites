# Private Cinema Lounge Booking Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A dark luxury, high-conversion boutique private cinema lounge booking and in-room concessions mini-app for [BRAND] in [CITY]. Features a true three-breakpoint responsive shell (mobile bottom tab bar and bottom sheets under 768px; tablet/desktop left navigation rail and persistent booking summary panel at 768px and above), curated themed private screening suites with live relative-day time-slot availability, an attachable fictional independent film catalog, an interactive craft popcorn and zero-proof mocktail ordering cart, and persistent digital QR check-in passes stored in localStorage.

- Audience: Couples planning date nights, film enthusiasts hosting small group screenings, and hospitality founders operating private screening lounges or boutique micro-cinemas.
- Goal: Let guests browse private acoustic screening suites, lock in an open time slot, optionally attach a curated film and in-room craft snacks, and receive an immediate digital QR check-in ticket with full state persistence.
- Tone: Intimate, tactile, quiet-luxury hospitality — concise cinema concierge copy with crisp acoustic and culinary details, never loud or promotional.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build.sourcemap: false so all static assets load cleanly from any subpath.
  - Import @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Define Tailwind theme colors, font families (serif: Cormorant Garamond, sans: Plus Jakarta Sans, mono: JetBrains Mono), and subtle brass glow utilities in tailwind.config.ts.
  - Centralize all brand variables, suite data, room acoustic floorplan specs, fictional independent films, craft concessions menu, relative day labels, and initial seeded bookings in a single src/content.ts file.
  - Implement browser persistence inside src/lib/storage.ts using versioned localStorage keys (vrs_bookings_v1, vrs_cart_v1, vrs_draft_v1) with safe JSON fallback so first load always renders rich pre-populated data.
  - Implement optional tactile micro-audio inside src/lib/sound.ts using the Web Audio API (soft damped wooden click and subtle warm brass confirmation chord) that unlocks strictly on first user gesture and respects a visible mute/unmute toggle.
  - Use hash-based client routing (#/suites, #/films, #/snacks, #/passes) defaulting cleanly to #/suites so index.html works identically when opened directly or refreshed on any view.

## Variables
- [BRAND] — Lounge brand name (default: "Velvet Reel Suites"). Fictional name of the private cinema lounge; used in the header crest, ticket passes, and page title.
- [CITY] — Neighborhood & city (default: "West Village, New York"). Displayed in the location badge, concierge drawer, and pass venue line.
- [TAGLINE] — Editorial hero tagline (default: "Private 4K laser screening rooms with curated cinema & craft concessions"). Short one-line positioning statement shown in the Suites hero banner.
- [ADDRESS] — Lounge street address (default: "418 Bleecker Court, Suite B"). Fictional venue street address displayed on digital check-in passes and navigation rail.
- [CONCIERGE_PHONE] — Concierge phone number (default: "(212) 555-0194"). Fictional 555 concierge contact line shown in pass details and arrival notes.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/private-cinema-lounge-booking-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/private-cinema-lounge-booking-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/private-cinema-lounge-booking-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
