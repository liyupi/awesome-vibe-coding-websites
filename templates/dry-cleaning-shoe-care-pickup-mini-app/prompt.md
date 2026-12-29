# Dry Cleaning Shoe Care Pickup Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a mobile-first doorstep dry-cleaning, tailored garment pressing, and suede sneaker restoration mini-app serving [DISTRICT] with [TURNAROUND] turnaround, courier lead [COURIER_LEAD], and [MIN_ORDER] doorstep pickup. At viewports <=640px it renders 100% edge-to-edge as a native mobile mini-program with zero outer chrome; on desktop (>640px) it pairs a clean minimalist architectural mobile viewport shell with a synchronized live studio overview rail. Itemized care selections, interactive SVG stain-tag pin notes, pickup window bookings, and live wash-to-delivery tracking all persist to localStorage with zero external API calls.

- Audience: Urban professionals booking doorstep dry cleaning and sneaker care, boutique garment ateliers digitizing intake and stain notes, and local-service product founders.
- Goal: Let customers assemble an itemized garment and shoe care bag, pin exact stain locations on an interactive silhouette, pick a doorstep courier window, and follow wash-to-delivery progress in under a minute.
- Tone: Serene, airy frosted daylight, calm workspace clarity, tactile fabric-atelier warmth, minimal and reassuring.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure base: './' and build: { sourcemap: false } in vite.config.ts so static assets resolve via relative paths without source maps.
  - Import @fontsource/plus-jakarta-sans (500, 600, 700, 800), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (500, 600, 700) in src/main.tsx and map them as display, sans, and mono in tailwind.config.ts.
  - Centralize all brand variables ([BRAND], [DISTRICT], [TURNAROUND], [COURIER_LEAD], [MIN_ORDER]), the 7-item garment and sneaker care catalog (Coats & Tailoring, Silk & Knits, Sneaker Lab), 3 pre-populated stain pins with normalized x/y SVG coordinates, relative courier pickup windows, and active 5-stage tracker order data in src/content.ts.
  - Persist care bag item quantities, express turnaround toggle, custom stain-tag pins and fabric notes, scheduled pickup window and preferences, and active tracker stage in localStorage keyed by [BRAND].
  - Synchronize the 4 screens via hash routes (#/care, #/stains, #/pickup, #/track), defaulting cleanly to #/care when opened with no hash.

## Variables
- [BRAND] — Garment & sneaker care brand (default: "PressLoop"). Fictional doorstep dry-cleaning and shoe-care studio brand shown in header, RFID tag, and pickup receipts.
- [DISTRICT] — Service neighborhood & courier hub (default: "Harbor North · Studio 04"). Short fictional neighborhood zone label shown in the sticky top bar and pickup summary.
- [TURNAROUND] — Standard turnaround badge (default: "24h Turnaround"). Compact turnaround pill displayed on the top bar and care matrix header.
- [COURIER_LEAD] — Assigned neighborhood courier name (default: "Owen Sato"). Fictional local courier lead displayed on pickup confirmation and live tracker cards.
- [MIN_ORDER] — Free doorstep pickup threshold (default: "$25 Free Pickup"). Transparent minimum order badge shown in the care bag summary bar.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/dry-cleaning-shoe-care-pickup-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/dry-cleaning-shoe-care-pickup-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/dry-cleaning-shoe-care-pickup-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
