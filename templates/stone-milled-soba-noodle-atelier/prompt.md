# Stone-Milled Soba Noodle Atelier

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A tranquil real-photo artisanal Japanese soba noodle atelier website for [BRAND] in [CITY] ('[HARVEST_NOTE]', '[SEATING_BADGE]'). Pairs 4 authentic wabi-sabi culinary & stone-milling photographs with an interactive Buckwheat Ratio & Hydration Craft Lab, a curated Seasonal Tasting Counter Menu, and a localStorage Counter Seat Reservation Drawer.

- Audience: Culinary travelers, Michelin-curious diners, Japanese craft enthusiasts, and specialty restaurateurs.
- Goal: Convey the quiet precision of 18-RPM granite milling and hand-cut juwari soba while letting diners explore flour ratios, broth aging, and book one of 8 hinoki counter seats.
- Tone: Quiet Kyoto craft restraint — unbleached washi paper warmth, granite dust tactility, and crisp editorial minimalism.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Download all 4 hosted real photography plates from https://media.vibefather.ai/assets/786eec94-681b-4260-970b-96ae343dde64/ into public/images/ and reference via relative ./images/... paths.
  - Import @fontsource/cormorant-garamond (400, 500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Keep every tasting selection, dietary note, and counter seating booking cleanly persisted in localStorage with instant interactive feedback.

## Variables
- [BRAND] — Artisanal soba atelier name (default: "Kiri & Ishi"). Invented stone-milled soba craft counter
- [BRAND_SLUG] — Lowercase domain handle (default: "kiriandishi"). Used in atelier email address
- [CITY] — Atelier city & prefecture (default: "Nagano & Tokyo"). Soba millhouse location
- [HARVEST_NOTE] — Buckwheat harvest & stone-mill spec (default: "Highland Shin-Soba · Hand-Milled Daily at 16 RPM"). Hero craft subtitle
- [SEATING_BADGE] — Counter seating capacity pill (default: "8 Hinoki Counter Seats · 40 Bowls Daily"). Scarcity badge without calendar years
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/stone-milled-soba-noodle-atelier in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/stone-milled-soba-noodle-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/stone-milled-soba-noodle-atelier · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
