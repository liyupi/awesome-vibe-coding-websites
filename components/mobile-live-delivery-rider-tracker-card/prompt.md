# Mobile Live Delivery Rider Tracker Card

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure zero-chrome standalone UI component stage presenting the [BRAND] Mobile Live Delivery Rider Tracker Card centered on a clean cool daylight studio backdrop (#F5F7FA). The sculpted frosted-white card pairs an animated architectural SVG street-map header—featuring light cartographic blocks, a glowing emerald (#10B981) traversed route stroke, smoothly moving and rotating courier marker, and floating frosted ETA pulse pill—with 4 clickable fulfillment milestones (Confirmed, Preparing, On the Way, Arrived), a courier identity strip for [COURIER_NAME] with interactive Message quick-replies and simulated masked Call micro-actions, and an inline live progress scrubber with Simulate Play/Pause toggle. All extra playground triggers, copyable TSX code, and optional credit live strictly inside a compact fixed bottom-4 right-4 pill tagged with data-vf-stage-chrome.

- Audience: Consumer logistics teams, mobile frontend developers, and product designers crafting live order status cards, map telemetry markers, and calm post-purchase tracking interfaces.
- Goal: Deliver an immediately interactive, museum-grade live delivery rider tracking card primitive with smooth SVG path interpolation, live ETA pulse telemetry, clickable 4-step fulfillment milestones, inline courier contact micro-interactions, and copyable React + Tailwind TSX code.
- Tone: Frosted daylight clarity, calm workspace precision, reassuring emerald logistics telemetry.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so static CDN subpath deployments work cleanly with zero source maps.
  - Import @fontsource-variable/plus-jakarta-sans and @fontsource/jetbrains-mono in src/main.tsx; configure Tailwind fontFamily sans and mono with font-variant-numeric: tabular-nums on ETA minutes, distance, and scrubber percentage.
  - Centralize [BRAND], [MERCHANT_NAME], [COURIER_NAME], [ORDER_SUMMARY], street-map SVG geometry coordinates, the 4 milestone definitions (Confirmed, Preparing, On the Way, Arrived), quick-reply message chips, route accent presets, and copyable TSX snippet in src/content.ts.
  - Compute the courier marker's exact (x, y) coordinates and heading angle mathematically along the piecewise cubic Bezier SVG route curve (or via SVGPathElement.getPointAtLength with clean fallback) so scrubbing and live auto-simulation glide at 60fps without layout thrashing.
  - Implement a lightweight procedural Web Audio synthesizer in src/lib/audio.ts (lazy AudioContext unlocked on first user gesture) producing quiet milestone ticks, soft quick-reply send pops, a brief relay dial tone blip, and a calm two-tone arrival chime when progress reaches 100%.
  - Set document <title> to '[BRAND] — Mobile Live Delivery Rider Tracker Card' and include an inline emerald route pin SVG favicon in index.html.

## Variables
- [BRAND] — Fictional delivery service brand name (default: "Veloce Drop"). Fictional local courier or consumer app brand used in the page title, accessible aria labels, and exported TSX code.
- [MERCHANT_NAME] — Fictional origin merchant or kitchen name (default: "Kanso Kitchen"). Fictional shop or kitchen name displayed beneath the live status heading and on the map origin pin tooltip.
- [COURIER_NAME] — Fictional courier display name (default: "Devon Reyes"). Fictional rider name shown in the courier info strip and inline Message/Call micro-action feedback.
- [ORDER_SUMMARY] — Compact order item summary (default: "3 items · Warm Bowl Set"). Short order description placed next to [MERCHANT_NAME] inside the card header.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-live-delivery-rider-tracker-card in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/mobile-live-delivery-rider-tracker-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-live-delivery-rider-tracker-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
