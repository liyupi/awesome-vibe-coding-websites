# Digital Loyalty Stamp Wallet Mini App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A tactile, mobile-first artisan cafe and neighborhood retail loyalty stamp card and rewards wallet mini-app for the fictional collective [BRAND]. Built on a textured cream cardstock aesthetic with deep forest emerald and burnished brass stamps, it renders edge to edge on mobile (<= 640px) and sits inside a sleek neutral architectural mobile showcase stage alongside live scenario controls on desktop (>= 641px).

- Audience: Independent coffee roasters, craft bakeries, multi-shop neighborhood collectives, and mobile product teams prototyping retail loyalty mini-apps.
- Goal: Turn routine shop visits into a joyful tactile ritual with instant ink-stamp physics, clear tier progression, effortless perk redemptions, and a fast counter-ready member barcode pass.
- Tone: Warm, neighborly, tactile, artisanal, and grounded — like a freshly inked letterpress card handed across an oak espresso bar.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure Vite with base: './' and build.sourcemap: false so all static assets load reliably via relative paths.
  - Import self-hosted @fontsource/fraunces (500, 600, 700), @fontsource/dm-sans (400, 500, 600, 700), and @fontsource/ibm-plex-mono (400, 500, 600) in src/main.tsx with zero CDN stylesheet requests.
  - Centralize all editable collective copy, shop names, stamp motifs, reward catalog items, tier rules, initial ledger rows, and desktop scenario definitions in src/content.ts.
  - Persist stamp slots, points balance, redeemed vouchers, completed card count, and visit ledger entries in localStorage under a sanitized [BRAND] key, with a one-tap reset option.
  - Create a Web Audio API sound module (src/lib/sound.ts) that initializes only after the first pointer gesture, synthesizing a soft damped rubber-stamp thud, warm brass harmonic chime, crisp paper-ticket snap, and gentle counter scanner tone, gated by a visible top-bar sound toggle.
  - Synchronize the 4 bottom tabs with hash routes (#/, #/rewards, #/pass, #/ledger) so deep hash navigation and tab taps stay in lockstep.

## Variables
- [BRAND] — Collective or cafe brand name (default: "Kindred Rewards"). Fictional cafe collective or craft retail rewards program name
- [TAGLINE] — Short subtitle (default: "Tactile neighborhood stamp card & craft member wallet"). Concise subtitle displayed in the desktop stage panel
- [MEMBER_NAME] — Member display name (default: "Owen Brooks"). Fictional member name printed on the loyalty card and barcode pass
- [MEMBER_ID] — Member pass code (default: "KDR-4829-07"). Alphanumeric code rendered into the SVG member barcode and pass footer
- [HOME_SHOP] — Primary neighborhood shop (default: "Cedar Press Roasters · Maple Row"). Fictional cafe or bakery location shown on the stamp card header
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/digital-loyalty-stamp-wallet-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/digital-loyalty-stamp-wallet-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/digital-loyalty-stamp-wallet-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
