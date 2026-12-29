# Boutique Cinema Snack & Seat Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A mobile-first boutique cinema showtime picker, curved auditorium seat map, in-seat craft concession ordering flow, and interactive tearable digital ticket stub for [BRAND] in [DISTRICT]. Renders as an edge-to-edge native mobile shell at 640px and below, and inside a sleek unbranded architectural mobile showcase frame with synced live telemetry on desktop.

- Audience: Independent cinema operators, film festival programmers, product designers prototyping high-craft mobile booking flows, and cultural screening venues.
- Goal: Let guests browse Tonight's curated film slate, pick optimal seats beneath a curved auditorium screen arc, bundle in-seat craft snacks with instant combo savings, and tear an interactive digital admission stub persisted locally.
- Tone: Nocturnal editorial cinema meets crisp tactical instrumentation — intimate, unhurried, precise, and tactile.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static hosting under any subpath works cleanly with zero source maps.
  - Import @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) locally in src/main.tsx.
  - Centralize all cinema branding, film slate, auditorium seat map layout, snack menu items, combo offers, and default ticket passes in src/content.ts so changing variables updates the full app cleanly.
  - Implement a lightweight Web Audio synthesizer utility in src/utils/audio.ts (lazy AudioContext unlocked on first user gesture, crisp muted mechanical click for seat selection, warm chime for snack combo add, soft paper-rip noise burst for ticket tearing, plus a persistent mute/unmute toggle).
  - Persist selected seats, snack cart, active showtime, audio preference, and booked ticket passes to localStorage under a brand-namespaced key.

## Variables
- [BRAND] — Cinema name (default: "Lumen Cinema"). Fictional boutique cinema or screening house name.
- [DISTRICT] — Neighborhood or venue district (default: "Harbor Arts Quarter"). Invented urban district shown in the header and ticket pass.
- [SCREEN_FORMAT] — Signature projection format (default: "Acoustic Arc 35mm"). Invented acoustic or projection format label (never a real trademark).
- [MEMBER_TIER] — Loyalty pass tier name (default: "Nocturne Pass"). Fictional membership badge displayed on the ticket stub.
- [HERO_FILM] — Featured screening title (default: "Glass Meridian"). Invented feature film title pre-selected on initial load.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/boutique-cinema-snack-seat-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/boutique-cinema-snack-seat-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/boutique-cinema-snack-seat-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
