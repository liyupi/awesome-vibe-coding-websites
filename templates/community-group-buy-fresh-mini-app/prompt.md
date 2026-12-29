# Community Group Buy Fresh Mini App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A vibrant, mobile-first neighborhood farm-fresh group-buy and pickup co-op mini-app for the fictional collective [BRAND]. Built in a warm humanist, tonal-expressive style using fresh orchard green and sunlit citrus accents on crisp white cards, it renders full-bleed edge to edge on mobile (<= 640px) and inside a sleek neutral architectural mobile showcase stage paired with live scenario controls on desktop (>= 641px).

- Audience: Local farm co-ops, neighborhood produce hubs, specialty grocers, and founders building community group-buying mobile apps.
- Goal: Make pooling neighborhood orders effortless by surfacing pickup stations, live flash countdowns, transparent wholesale unlock bars, a free-delivery basket meter, and a fast pickup verification QR pass.
- Tone: Warm, neighborly, fresh, energetic, and trustworthy — combining sunlit farmers-market vitality with crisp modern mobile commerce clarity.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/bricolage-grotesque (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure Vite with base: './' and build.sourcemap: false for clean relative-path static CDN deployment.
  - Import self-hosted @fontsource/bricolage-grotesque (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx with zero external CDN requests.
  - Keep all editable co-op copy, pickup stations, produce catalog, group pool states, free-delivery threshold, pickup pass details, and desktop scenarios centralized in src/content.ts.
  - Persist active pickup station, basket quantities, joined group pools, unlocked wholesale tiers, and pickup verification state in localStorage keyed by a sanitized [BRAND] slug, with one-click reset.
  - Implement a lightweight Web Audio API sound module (src/lib/sound.ts) initialized only after the first pointer gesture, synthesizing soft basket pops, upbeat two-note wholesale-unlock chimes, and a gentle pickup QR verification chime, controlled by a visible top-bar mute toggle.
  - Synchronize the 4 bottom navigation tabs with hash routes (#/, #/groups, #/basket, #/pickup) so direct hash loads and tab taps always stay aligned.

## Variables
- [BRAND] — Co-op brand name (default: "HarvestLoop"). Fictional neighborhood farm-fresh group-buy co-op name
- [TAGLINE] — Short subtitle (default: "Neighborhood farm crates, shared wholesale tiers & local pickup"). One-line summary shown in the desktop stage panel
- [STATION_NAME] — Default pickup hub (default: "Willow Court Garden Locker · 0.2 mi"). Fictional neighborhood pickup station name and distance
- [CAPTAIN_NAME] — Station captain name (default: "Nora Patel"). Fictional community pickup captain displayed on station & pickup cards
- [PICKUP_CODE] — Pickup verification code (default: "HL-6049"). Alphanumeric code encoded into the deterministic SVG pickup QR pass
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/community-group-buy-fresh-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/community-group-buy-fresh-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/community-group-buy-fresh-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
