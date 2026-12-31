# Escape Room Mystery Booking Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an atmospheric dark cinematic luxury booking and squad-matchmaking mobile-first web app for [BRAND], a theatrical real-life mystery escape room venue in [DISTRICT], [CITY] directed by game master [DIRECTOR]. Customers inspect five curated immersive story rooms with an interactive procedural 4-axis telemetry radar (Logic, Tension, Immersion, Physicality), reserve relative session slots or join open-squad seats in real time, customize and download a digital mystery invite pass with a procedural SVG QR code, browse and log escape time leaderboard records, and manage bookings via localStorage—rendered natively across mobile, tablet, and desktop with zero fake phone frames.

- Audience: Mystery enthusiasts, date-night duos, solo puzzle solvers seeking open squads, and small groups booking immersive escape theater sessions in [CITY].
- Goal: Immerse visitors in nocturnal theatrical luxury while making chamber difficulty comparison, open-squad seat joining, and digital QR invite pass sharing effortless on any screen.
- Tone: Nocturnal, suspenseful, gilded-dossier luxury—resembling a private Victorian-meets-Art-Deco mystery society playbook with crisp tabular telemetry and responsive theatrical mechanics.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cinzel (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so all static assets resolve cleanly via relative paths.
  - Import self-hosted Fontsource CSS in src/main.tsx: @fontsource/cinzel (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600). Zero CDN fonts.
  - Centralize all chamber lore, 4-axis radar telemetry scores, session schedules, open-squad matchmaking lobbies, specialist roles, leaderboard records, and pre-populated seed bookings inside one cleanly typed src/content.ts file parameterized by the template variables.
  - Create a dedicated src/storage.ts persistence module wrapping localStorage with safe JSON fallback and rich pre-populated seed data (1 active digital mystery pass, 5 live open-squad lobbies, and 10 leaderboard escape runs) so every route opens richly populated.
  - Create a pure-code src/sound.ts module synthesizing soft mechanical lock-tumbler clicks and muted brass confirmation chimes via the Web Audio API (initialized lazily only after user gesture, toggled via a visible sound button in the top bar/rail, zero external audio files).
  - Use hash-based client routing (#/, #/squads, #/pass, #/records) synchronized with window.location.hash; default empty or unknown hashes to #/.
  - Implement all visual anchors purely in code: procedural SVG architectural chamber poster illustrations, an interactive 4-axis SVG radar chart with comparison overlay, a deterministic 21x21 SVG QR matrix generator, and local HTML Canvas PNG pass export with zero external image requests.

## Variables
- [BRAND] — Escape theater name (default: "Cipher Chamber"). Fictional mystery escape room theater name displayed across the masthead, rail, and metallic invite passes.
- [CITY] — Theater city (default: "Chicago"). City where the mystery theater operates.
- [DISTRICT] — Theater district (default: "West Loop Vaults"). Invented street or underground vault district shown on lobby check-in directions and invite passes.
- [DIRECTOR] — Narrative game master (default: "Julian Vance"). Fictional creative director credited on chamber dossiers and venue notes.
- [CURRENCY] — Display currency code (default: "USD"). Three-letter currency code (USD, EUR, GBP) paired with per-investigator session pricing.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/escape-room-mystery-booking-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/escape-room-mystery-booking-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/escape-room-mystery-booking-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
