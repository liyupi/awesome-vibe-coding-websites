# Luxury New Year Gala RSVP Invitation

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a museum-grade, black-tie New Year gala electronic invitation and RSVP flagship website for [BRAND] hosting [EVENT_NAME] at [VENUE_NAME] in [HOST_CITY]. Combine warm obsidian print luxury, an interactive 3D gold-foil wax-seal envelope reveal (pre-opened in a gorgeous ceremonial resting state on arrival so the hero is immediately striking and interactively sealable/unsealable), a five-act evening programme timeline, a curated black-tie dress-code lookbook with original engraved SVG tailoring plates, a dual-mode architectural arrival map and ballroom floor plan, and a real-time RSVP registry that mints a genuine scannable offline QR guest pass with 2x Retina PNG download and print keepsake export. Centralize all editable event copy, schedules, lookbook items, venue zones, and menus in a single src/content.ts file for five-minute B2B brand swaps. Never display hardcoded calendar years or calendar dates anywhere.

- Audience: Invited VIP guests, corporate patrons, hospitality concierge teams, and luxury event agencies commissioning a bespoke New Year gala digital invitation.
- Goal: Deliver an unforgettable ceremonial first impression, communicate evening timing, dress code, and arrival logistics effortlessly, and convert guests to complete their RSVP and save a personalized scannable QR banquet pass.
- Tone: Ceremonial, hushed Parisian hospitality, poised editorial refinement, warm and unhurried.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), qrcode (MIT), @types/qrcode (MIT), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static hosting works under any subpath with zero source maps.
  - Import @fontsource/cormorant-garamond (400, 500, 600, 400-italic), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) directly in src/main.tsx.
  - Store all customizable gala data (house monogram, brand, edition label, venue details, five-act schedule, dress-code lookbook plates, floor-plan zones, tasting menus, seating wings, and default guest details) in a single well-typed src/content.ts file.
  - Synthesize subtle, tasteful acoustic Web Audio feedback (parchment flap whisper, crystal glass chime on seal/act switch, warm major-ninth chord on RSVP confirmation) in src/lib/sound.ts using zero external audio files; unlock only on user gesture and respect an always-visible Mute/Sound toggle in the top header.
  - Generate genuine scannable QR codes strictly offline via the qrcode npm package (generating matrix data for both the live SVG pass and the 2x Canvas PNG export renderer in src/lib/passExport.ts).
  - Include a dedicated @media print stylesheet in src/index.css that hides navigation, ambient canvases, and form inputs to output a crisp, centered single-page formal gala invitation and QR guest pass keepsake.

## Variables
- [BRAND] — Host house or organization name (default: "Maison Aurelia"). Displayed in the engraved monogram crest, hero masthead, guest pass header, and footer.
- [EVENT_NAME] — Gala edition title (default: "The Midnight Soirée"). Evergreen New Year gala title without any calendar year or specific calendar date.
- [VENUE_NAME] — Venue hall and street address (default: "Pavillon d'Or, 48 Promenade des Étoiles"). Invented venue address displayed in the hero ledger, venue map card, and QR pass.
- [HOST_CITY] — Host city (default: "Zurich"). City shown on the engraved invitation masthead and arrival card.
- [CONCIERGE_EMAIL] — Private concierge contact email (default: "concierge@maisonaurelia.example"). Fictional .example concierge email displayed in arrival notes and footer.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/luxury-new-year-gala-rsvp-invitation in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/luxury-new-year-gala-rsvp-invitation?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/luxury-new-year-gala-rsvp-invitation · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
