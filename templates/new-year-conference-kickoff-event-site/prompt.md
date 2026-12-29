# New Year Conference Kickoff Event Site

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a flagship annual industry New Year Kickoff Summit and executive conference website for [BRAND], hosted at [VENUE_NAME] in [CITY]. Styled in high-contrast editorial dark Swiss architecture with inkwell-obsidian surfaces, bone-white serif typography, signal-vermilion highlights, and champagne-brass executive accents, the site includes a kinetic architectural elevation hero with a live dynamic opening-keynote countdown calculated from new Date(), a filterable Day 1 & Day 2 multi-track agenda builder (AI Engineering, Product Design, Growth, Leadership) with persistent My Schedule bookmarking in localStorage, a speaker spotlight grid featuring bespoke Swiss-editorial geometric duotone portrait plates and slide-over session drawers, an interactive Early-Bird / Executive / Team Group Pass price calculator with automatic volume tiers and cost-breakdown visual, and an interactive architectural SVG venue hall floorplan. All data is centralized in a single src/content.ts file, with zero hardcoded calendar years or fixed calendar dates.

- Audience: Conference organizers, developer-relations teams, executive communities, and industry associations launching an annual kickoff summit or multi-track leadership conference.
- Goal: Convert visiting founders, engineers, and executives into registered pass holders while letting them curate a personal summit schedule, inspect keynote speakers, price team delegations, and explore venue halls before arriving.
- Tone: Authoritative, architectural, editorial, crisp, and curated — feels like a flagship Zurich or Tokyo design-and-engineering symposium rather than a generic corporate event landing page.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/instrument-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative static assets resolve cleanly on subpath hosting with zero source maps.
  - Import @fontsource/cormorant-garamond (500, 600, 700), @fontsource/instrument-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx and map serif, sans, and mono font families in tailwind.config.js.
  - Craft all visual artwork 100% locally in crisp inline SVG and Canvas React components (architectural isometric pavilion elevation & volumetric stage-light geometry in the hero, 5 distinct Swiss-editorial halftone/contour duotone speaker portrait plates, 6-hall architectural blueprint SVG floorplan with animated walking routes, and reactive pass cost breakdown bar) with zero external raster images or CDN links.
  - Centralize all variables ([BRAND], [EDITION_LABEL], [HEADLINE], [VENUE_NAME], [CITY], [CONTACT_EMAIL], [CREDIT]), tracks, 16 Day 1 & Day 2 agenda sessions, 5 keynote speaker profiles with bios and SVG portrait plate themes, 6 architectural venue floorplan halls with SVG geometry metadata, pass tiers, volume discount rules, add-on switches, and FAQ entries inside one typed src/content.ts file.
  - Implement the live opening-keynote countdown purely from new Date() relative to the visitor's current clock (computing a rolling target window of 14 days and 6 hours ahead, persisted in sessionStorage so the ticking seconds stay smooth across navigation) — zero hardcoded calendar years or fixed calendar dates.
  - Persist bookmarked 'My Schedule' session IDs and Pass Calculator configuration in localStorage keyed by [BRAND], keeping the Agenda Builder, Speaker Session Drawer, and Venue Hall Inspector synchronized in real time.

## Variables
- [BRAND] — Summit name (default: "Vanguard Summit"). Fictional annual conference name used in navigation, wordmark, hero, and document title.
- [EDITION_LABEL] — Evergreen edition kicker (default: "Annual Kickoff Edition · Two-Day Summit"). Seasonal summit label with zero hardcoded calendar years or dates.
- [HEADLINE] — Hero editorial headline (default: "Where Builders Set The Tempo For The Year Ahead"). Monumental display headline rendered in Cormorant Garamond.
- [VENUE_NAME] — Venue architecture name (default: "Harborline Pavilion"). Fictional architectural convention hall displayed in the hero and interactive SVG floorplan.
- [CITY] — Host city (default: "Seattle"). Host city shown in hero venue metadata and travel notes.
- [CONTACT_EMAIL] — Organizer concierge email (default: "delegates@vanguardsummit.example"). Fictional organizer email displayed in the footer and group registration modal.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/new-year-conference-kickoff-event-site in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/new-year-conference-kickoff-event-site?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/new-year-conference-kickoff-event-site · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
