# Mobile Expandable Order Timeline Card

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A standalone, zero-chrome compact-to-expanded mobile parcel tracking timeline card for [BRAND] centered on a crisp frosted daylight studio canvas (#F5F6F8). Pairs a collapsible transit summary header and glowing animated horizontal progress rail with a smoothly unfolding 5-milestone vertical courier timeline, one-tap tracking ID copy chip, live simulate-advance checkpoint button, and subtle optional Web Audio feedback.

- Audience: E-commerce product designers, mobile web engineers, and design-system teams crafting trustworthy post-purchase order tracking primitives.
- Goal: Showcase one reusable, calm-workspace expandable order tracking card at crisp studio scale with smooth collapse/expand springs, live milestone progression, clipboard copy confirmation, and instant code copy.
- Tone: Calm, structured, reassuring, crisp, and effortlessly scannable.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: motion (MIT), lucide-react (ISC), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' }.
  - Import @fontsource-variable/plus-jakarta-sans and @fontsource-variable/jetbrains-mono directly in src/main.tsx.
  - Centralize all configurable defaults (brand, item name, tracking ID, origin hub, destination city, 5 courier milestones with strictly relative elapsed timestamps, and accent themes) inside src/content.ts.
  - Isolate pure Web Audio API tactile tick, copy ping, and delivery completion chime synthesis inside src/lib/sound.ts unlocked strictly after the first user gesture.
  - Build the collapsible tracking card and 5-checkpoint timeline inside src/components/OrderTimelineCard.tsx and the floating Controls/Code pill inside src/components/StageControls.tsx.

## Variables
- [BRAND] — Courier service name (default: "Wayline"). Short invented parcel courier brand displayed in the card header.
- [ITEM_NAME] — Shipped item title (default: "Ceramic Pour-Over Set"). Concise fictional product description shown under the courier label.
- [TRACKING_ID] — Parcel tracking code (default: "WL-8492-KX7"). Alphanumeric fictional shipment code used in the one-tap copy chip.
- [ORIGIN_HUB] — Origin dispatch hub (default: "Portland Depot"). Fictional origin facility shown in the route strip and first milestone.
- [DESTINATION_CITY] — Destination area (default: "Seattle North"). Fictional delivery destination shown in the route strip and final milestone.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-expandable-order-timeline-card in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/mobile-expandable-order-timeline-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-expandable-order-timeline-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
