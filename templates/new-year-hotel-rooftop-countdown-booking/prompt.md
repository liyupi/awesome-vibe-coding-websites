# New Year Hotel Rooftop Booking Site

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A dark-luxury five-star hotel rooftop New Year Eve gala reservation flagship for [BRAND] at [HOTEL_NAME]. Features a live procedural Canvas2D nocturnal skyline and champagne-gold fireworks hero, an evergreen midnight gala countdown, a museum-grade interactive architectural SVG rooftop terrace floorplan with 14 clickable Front-Row Skyline Tables, Champagne Cabanas, and Fire-Pit Lounges showing live availability and dynamic fireworks sightline cones, an interactive multi-course tasting menu and vintage pairing add-on configurator, synthesized Web Audio crystal-chime tactile feedback with a mute toggle, localStorage booking persistence, an offline downloadable 2x PNG VIP QR table pass, and single-file src/content.ts customization with zero hardcoded calendar years or dates.

- Audience: Discerning luxury hotel guests, couples, executive hosts, and celebratory groups booking high-tier rooftop gala tables and private terrace cabanas for New Year Eve.
- Goal: Convert high-value hospitality guests by letting them visually inspect fireworks sightlines from specific rooftop tables, personalize their tasting menu and sommelier pairings with transparent live pricing, and receive an instant downloadable 2x PNG VIP QR table pass.
- Tone: Architectural five-star nocturnal hospitality — unhurried, tactile, candlelit, and crisp, like an engraved brass invitation paired with a private concierge desk.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so all assets resolve with relative paths and no source maps ship to dist/.
  - Import @fontsource/cormorant-garamond (weights 400, 500, 600, 700), @fontsource/plus-jakarta-sans (weights 400, 500, 600, 700), and @fontsource/jetbrains-mono (weights 400, 500, 600) in src/main.tsx and map them in tailwind.config.js to font-serif, font-sans, and font-mono.
  - Centralize every venue label, seating window, SVG rooftop table definition (coordinates, zone, capacity, sightline azimuth, availability, pricing), dietary tasting menu tracks, sommelier pairing add-ons, evening schedule, and concierge FAQs in one strongly-typed src/content.ts module for five-minute rebranding.
  - Implement a zero-dependency procedural Web Audio synthesizer in src/lib/sound.ts that initializes lazily on first user gesture and produces soft crystal-glass clinks, subtle brass-detent ticks, and a warm confirmation chord, controlled by a visible top-bar mute toggle.
  - Implement a zero-dependency deterministic geometric QR matrix generator and 1600x900 2x PNG Canvas2D VIP Table Pass exporter in src/lib/passExport.ts that awaits document.fonts.ready before drawing so self-hosted fonts render crisply offline with zero canvas taint.

## Variables
- [BRAND] — Rooftop lounge name (default: "The Aurelia Sky Lounge"). Fictional five-star rooftop bar or observatory lounge name.
- [HOTEL_NAME] — Parent luxury hotel name (default: "The Aurelia Grand Hotel"). Fictional five-star hotel hosting the rooftop gala.
- [CITY_VIEW] — Elevation and skyline orientation (default: "Harbor South Observatory · 48th Floor"). Short architectural location cue shown in hero and table pass.
- [GALA_TITLE] — Hero editorial headline (default: "Midnight Above the Harbor Lights"). 4–6 words, evergreen New Year Eve phrasing with zero calendar years.
- [PRIMARY_CTA] — Primary booking button copy (default: "Select Your Terrace Table"). Action-oriented concierge reservation CTA.
- [CURRENCY] — Currency symbol prefix (default: "$"). Displayed before per-guest and table pricing (e.g. $, €, £, CHF ).
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/new-year-hotel-rooftop-booking-site in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/new-year-hotel-rooftop-countdown-booking?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/new-year-hotel-rooftop-countdown-booking · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
