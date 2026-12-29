# Indie Film Festival Seat Booking Site

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An avant-garde international independent film festival website designed in a dark Runway Lookbook aesthetic. Combines moody 35mm cinema photography, a filterable 4-venue screening timetable, a real interactive orchestra-and-balcony theater seat-map selector, and an instant collectible perforated ticket pass preview.

- Audience: Cinephiles, festival passholders, independent filmmakers, film critics, and cultural audiences booking screenings.
- Goal: Deliver museum-grade cinema-journal editorial impact while enabling visitors to filter 4 venues, pick exact auditorium seats, and preview collectible digital ticket stubs seamlessly.
- Tone: Cinematic, intellectual, sharp, and atmospheric—like a European 35mm repertory catalog printed on dark ink stock.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/syne (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts for portable static hosting.
  - Import @fontsource/syne (600, 700, 800), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx and map them in tailwind.config.ts.
  - Store all fictional film selections, directors, 4 venue specs, screening times, default occupied seat matrices, FAQs, and local image paths in src/content.ts.
  - Persist reserved ticket stubs and occupied seat updates per screening in localStorage under a key derived from [BRAND], pre-selecting the opening-night screening and 2 sample seats on initial visit so the seat map and collectible pass look immediately alive.

## Variables
- [BRAND] — Film festival name (default: "Kino Nocturne Festival"). Fictional avant-garde independent film festival name
- [CITY] — Host city and venues note (default: "Vienna · Four Venues"). Shown in masthead and collectible ticket stub
- [TAGLINE] — Festival curatorial subtitle (default: "Four days of 35mm world premieres, nocturnal essays, and archival restorations screened strictly on celluloid and 4K DCP."). Concise curatorial statement
- [EDITION] — Edition label (no calendar year) (default: "Edition VII · Autumn Cycle"). Season or Roman numeral edition without calendar year
- [PRIMARY_CTA] — Primary hero CTA (default: "Select Screening & Seats"). Scrolls smoothly to the 4-venue timetable and seat map
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/indie-film-festival-seat-booking-site in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/indie-film-festival-seat-booking-site?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/indie-film-festival-seat-booking-site · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
