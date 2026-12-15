# Event Seating Chart Floorplan Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A calm, warm-editorial hospitality Event Seating Chart & Venue Floorplan Studio for [BRAND] planning '[EVENT_NAME]' at '[VENUE_NAME]' ('[CAPACITY_NOTE]'). Designed in linen cream, deep botanical olive, warm terracotta, champagne gold, and charcoal ink, it opens with a thoughtfully arranged 96-guest banquet hall where every numbered seat shows color-coded guest group dots, dietary indicators, and clear hover tooltips. Planners drag/rotate/add venue elements (Round 8/10/12-seat tables, Long 12-seat Estate tables, Head Table, Stage, Dance Floor, Cocktail Bar, Buffet, Entrance), filter the 96-guest directory by Seated/Unseated, Group, or Dietary requirement, drag or click-assign any guest to any open chair, let the constraint-aware Smart Auto-Seat engine place remaining guests while honoring 'Seat Together' and flagging 'Keep Apart' conflicts in terracotta, inspect the live Kitchen Meal & Allergy Tally breakdown by table, switch 3 complete venue presets, undo/redo edits, and export crisp offline Table Map SVG/PNGs, CSV rosters, or cleanly formatted `@media print` Escort Cards & Table Kitchen Manifest PDFs.

- Audience: Event planners, wedding coordinators, conference organizers, boutique hotels, banquet venues, and hospitality teams.
- Goal: Turn stressful spreadsheet-based seating charts into a serene, tactile visual studio that catches seating conflicts and allergy counts automatically.
- Tone: Boutique hospitality elegance, crisp architectural floorplan clarity, effortless operational calm.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Bundle @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Build a clean floorplan + guest-constraint solver engine (src/engine/seating.ts) supporting table placement/rotation/capacity editing, guest-to-seat assignment & swap, live constraint validation (detecting 'Avoid' pairs at the same table or split 'Keep Together' couples/VIPs), Smart Auto-Seat grouping solver, and live Kitchen Meal/Allergy aggregation per table.
  - Populate 3 rich venue presets in src/content.ts with 80–96 realistic fictional guest names, RSVP statuses, 5 social/organizational groups, dietary preferences (Standard, Vegetarian, Vegan, Gluten-Free, Nut Allergy), and 4–6 pre-wired Keep-Together / Keep-Apart notes (strictly ZERO calendar dates anywhere): (1) Conservatory Gala (96 guests, 82 pre-seated + 14 awaiting seat), (2) Executive Summit Dinner (80 guests), (3) Courtyard Reception (88 guests).
  - Render the interactive zoomable/pannable SVG Venue Canvas with subtle meter grid, toggleable 1.5m Aisle Clearance rings around tables, crisp numbered chairs with group color fills + dietary pip indicators, Color-By mode switcher ('Guest Group' vs 'Dietary / Meal' vs 'RSVP Status'), and direct click/drag placement.
  - Include true offline exports: (1) high-DPI Venue Seating Map `.svg` and `.png` downloads, (2) Guest & Table `.csv` download, and (3) dedicated `@media print` stylesheet printing the Venue Map + Alphabetical Guest Escort List + Table-by-Table Kitchen Dietary Manifest cleanly with UI chrome hidden.
  - Respect prefers-reduced-motion and ensure zero console errors or horizontal overflow at 1440x900 and 390x844.

## Variables
- [BRAND] — Seating studio brand name (default: "TableCraft"). Invented hospitality seating platform name
- [EVENT_NAME] — Default event name (default: "Botanical Conservatory Gala"). Initial active gala/reception title
- [VENUE_NAME] — Hall or venue name (default: "Glasshouse Pavilion"). Floorplan room label
- [CAPACITY_NOTE] — Summary capacity badge (default: "96 Guests · 10 Tables"). Non-date capacity subtitle
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/event-seating-chart-floorplan-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/event-seating-chart-floorplan-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/event-seating-chart-floorplan-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
