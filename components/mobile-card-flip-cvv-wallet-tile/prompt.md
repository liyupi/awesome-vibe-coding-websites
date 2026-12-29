# Mobile Card Flip CVV Wallet Tile

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure zero-chrome standalone Mobile 3D Flip Virtual Metal Card UI component for [BRAND] ([CARD_TIER], cardholder [CARDHOLDER], ending in [LAST_FOUR], allowance [SPEND_LIMIT]) centered cleanly on an obsidian studio canvas (#090B10). Features a silky 180-degree 3D perspective flip between a pointer-reactive holographic specular metal front and a satin magnetic-stripe CVV back, an eye toggle to reveal or mask card digits and CVV, an optical freeze-card ice-frost glass overlay, and one-tap copy confirmation feedback — paired with ONE compact dark-glass Controls & Code pill strictly at fixed bottom-4 right-4 tagged with data-vf-stage-chrome.

- Audience: Fintech product designers, design engineers, and mobile frontend teams building luxury virtual card vaults, 3D perspective flip interactions, and tactile payment UI primitives.
- Goal: Present one singular, museum-grade luxury dark-glass 3D flip virtual metal card wallet tile at authentic mobile card proportions with zero outer chrome, smooth holographic specular lighting, crisp freeze-frost physics, and copyable self-contained TSX/CSS snippets.
- Tone: Quiet private-wealth luxury, brushed obsidian titanium, subtle champagne palladium specular highlights, smoked architectural glass, and crisp tactile feedback.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' } so assets resolve cleanly under any subpath without source maps.
  - Import @fontsource/plus-jakarta-sans (400, 500, 600, 700) and @fontsource/jetbrains-mono (400, 500, 600, 700) in src/main.tsx and map sans and mono in tailwind.config.ts.
  - Centralize all default variables ([BRAND], [CARD_TIER], [CARDHOLDER], [LAST_FOUR], [SPEND_LIMIT]), synthetic fictional card credentials (16-digit PAN built cleanly around [LAST_FOUR], 3-digit CVV '842', validity code '08/31', virtual monthly spend '$6,420'), 3 luxury metal finish themes ('Obsidian Titanium', 'Champagne Brass', 'Midnight Sapphire'), and clean copyable TSX & CSS snippets inside src/content.ts.
  - Implement a zero-dependency Web Audio API tactile micro-sound module in src/lib/cardAudio.ts that activates lazily after the first user gesture, honors mute state, and synthesizes a soft satin whoosh on 180-deg card flip, a crisp glass detent click on Reveal/Copy, and a cool crystalline shimmer chime on Freeze/Unfreeze.
  - Implement true 3D CSS perspective flipping (`perspective: 1200px`, `transform-style: preserve-3d`, `backface-visibility: hidden`) with spring-eased `rotateY(180deg)` plus subtle pointer-tracked 3D tilt (`±8deg`) and dynamic radial/conic holographic specular foil reflection (`mix-blend-overlay` / `mix-blend-screen`) across the front and back card surfaces.
  - Guard all continuous specular sweeps, 3D tilt physics, and frost shimmer transitions cleanly under `@media (prefers-reduced-motion: reduce)`.

## Variables
- [BRAND] — Fictional private wealth issuer (default: "Vespera Reserve"). Invented luxury financial brand laser-etched onto the metal card and wallet tile header.
- [CARD_TIER] — Virtual card tier label (default: "Virtual Titanium"). Short material or tier descriptor shown in the compact header and card back.
- [CARDHOLDER] — Fictional cardholder name (default: "CLAIRE VANCE"). All-caps fictional member name engraved on the bottom-left of the card front.
- [LAST_FOUR] — Last 4 digits of virtual card (default: "7412"). Synthetic 4-digit card suffix visible in masked mode and appended to the full virtual number when revealed.
- [SPEND_LIMIT] — Monthly virtual card allowance (default: "$25,000"). Concise dollar allowance cap displayed in the subtle spend telemetry bar.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-card-flip-cvv-wallet-tile in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/mobile-card-flip-cvv-wallet-tile?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-card-flip-cvv-wallet-tile · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
