# Go-Kart Racing Track Pass Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a mobile-first indoor electric go-kart track heat booking and live telemetry lap-timer mini-program at [ARENA_BAY], featuring [KART_CLASS] karts from [HEAT_PRICE] per 12-lap heat and a benchmark [TRACK_RECORD] circuit record. At viewports <=640px it renders 100% edge-to-edge as a native mobile mini-program with zero outer bezel; on desktop (>640px) it presents a clean minimalist dark architectural mobile viewport showcase beside a synchronized pitwall telemetry overview rail. Core workflows include an interactive vector SVG circuit map with tappable corner speed telemetry and live simulated lap timer, a relative heat session slot picker with grid seat availability, a personal-best vs track-record sector delta leaderboard, and a helmet-size preset & group race pass builder generating a deterministic SVG QR check-in ticket — all persisted to localStorage with zero backend calls and zero calendar dates.

- Audience: Weekend racers and friend groups booking indoor electric kart heats, motorsport venues modernizing mobile pit check-in, and dark tactical-esports UI builders.
- Goal: Let drivers inspect corner speeds on the circuit map, compare sector splits against the track record, choose a heat slot and helmet size, and issue a group race pass in under a minute.
- Tone: Tactical esports race control meets electric volt fintech: carbon-obsidian precision, razor-sharp tabular telemetry, neon lime speed signals, zero clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so all relative static asset paths work cleanly without source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (500, 600, 700) in src/main.tsx and map them in tailwind.config.ts as display, sans, and mono.
  - Centralize all brand variables ([BRAND], [ARENA_BAY], [HEAT_PRICE], [TRACK_RECORD], [KART_CLASS]), 7 indoor circuit apex corners with SVG coordinates and corner speed/G-force/braking telemetry, 6 relative heat booking windows across Pro 48V and Sprint 36V classes, 8 fictional leaderboard drivers with 3-sector split times, 5 helmet-size presets (XS-XL), and 3 race pass tiers in src/content.ts.
  - Persist active corner selection, simulated lap history & personal best time, selected kart class, chosen relative heat slot, squad driver count (1-6), helmet-size preset, gear add-ons, pass tier, and confirmed digital group race pass in localStorage keyed by [BRAND].
  - Synchronize the 4 screens via hash routes (#/track, #/heats, #/timing, #/pass), defaulting cleanly to #/track when opened with no hash.

## Variables
- [BRAND] — Electric go-kart venue name (default: "ApexKart"). Fictional indoor electric go-kart circuit brand shown in top bar, desktop rail, and race pass.
- [ARENA_BAY] — Track hall & pit bay label (default: "Hangar 04 · North Grid"). Short fictional indoor circuit hall label shown in the sticky header and group pass.
- [HEAT_PRICE] — Single 12-lap heat price (default: "$28"). Base single-heat driver rate used in heat cards and group race pass pricing math.
- [TRACK_RECORD] — All-time indoor lap record (default: "34.190s"). Benchmark fastest lap displayed in the header chip and personal-best delta leaderboard.
- [KART_CLASS] — Flagship electric kart tier (default: "48V Volt Pro"). Primary high-torque electric kart specification featured in the track telemetry and heat picker.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/go-kart-racing-track-pass-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/go-kart-racing-track-pass-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/go-kart-racing-track-pass-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
