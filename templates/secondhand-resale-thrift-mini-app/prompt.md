# Secondhand Resale Thrift Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a mobile-first curated pre-loved fashion, analog film camera, and designer object resale mini-app operating from [CURATOR_HUB], curated by [LEAD_CURATOR], offering [PAYOUT_RATE] consignment returns and [AUTH_BADGE] inspection guarantees. At viewports <=640px it renders 100% edge-to-edge as a native mobile mini-program with zero outer frame; on desktop (>640px) it presents a clean minimalist framed interactive mobile viewport alongside a synchronized editorial overview rail. All saved lots, live price-offer negotiations and counter-offers, authenticity inspection notes, and submitted seller payout consignment drafts persist to localStorage with zero backend calls.

- Audience: Design-conscious secondhand buyers hunting authenticated film cameras, archival outerwear, and studio objects, plus indie consignment shop owners and circular commerce founders.
- Goal: Let shoppers filter curated archival drops by condition grade, negotiate a realistic price offer via bottom sheet, verify six-point authenticity details, and estimate instant seller consignment payouts in seconds on mobile.
- Tone: Warm archival paper, understated editorial luxury, tactile print-catalog restraint, transparent and trustworthy.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/playfair-display (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative static asset paths resolve cleanly without source maps.
  - Import @fontsource/playfair-display (500, 600, 700, 400 italic), @fontsource/dm-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx and map them in tailwind.config.ts as serif, sans, and mono.
  - Centralize all brand variables ([BRAND], [CURATOR_HUB], [LEAD_CURATOR], [PAYOUT_RATE], [AUTH_BADGE]), 6 pre-populated curated archival resale lots across Apparel, Film Cameras, and Objects with bespoke SVG illustration identifiers, condition grades (Mint A+, Gently Worn A, Patina B+), 3 loupe hotspots and 6 authenticity checklist points per lot, and seller payout calculation tiers in src/content.ts.
  - Persist saved lot IDs, active and accepted price offers (including instant seller counter-offer simulations), expanded inspection checklists, and submitted seller consignment drafts in localStorage keyed by [BRAND].
  - Synchronize the 4 screens via hash routes (#/drops, #/inspect, #/sell, #/saved), defaulting cleanly to #/drops when opened with no hash.

## Variables
- [BRAND] — Curated resale mini-app name (default: "ReLoop Market"). Fictional archival secondhand resale brand shown in top bar, authenticity stamps, and receipts.
- [CURATOR_HUB] — Editorial studio district & drop tag (default: "Alder Alley · Curated Drop"). Short fictional atelier location label shown beneath the brand mark.
- [LEAD_CURATOR] — Lead authenticator & grader name (default: "Maren Solberg, Head Grader"). Fictional specialist name signing the authenticity inspection stamp.
- [PAYOUT_RATE] — Headline seller consignment payout (default: "80% Seller Payout"). Headline payout split shown on the seller estimator and consignment receipt.
- [AUTH_BADGE] — Authentication guarantee label (default: "6-Point Verified"). Short trust badge displayed on lot inspection headers and offer sheets.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/secondhand-resale-thrift-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/secondhand-resale-thrift-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/secondhand-resale-thrift-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
