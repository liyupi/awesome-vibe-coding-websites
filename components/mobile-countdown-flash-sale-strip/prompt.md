# Mobile Countdown Flash Sale Strip

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A standalone, zero-chrome dark mobile flash-sale countdown and stock scarcity strip component for [BRAND] centered on a pure obsidian studio canvas (#090A0E). Features 3D mechanical split-flap HH:MM:SS tabular countdown digits, an animated ember-to-amber stock-claimed meter with flame badge, a live buyer counter, a tactile Claim Deal button that increments live claims with pulse and Web Audio chime, and a floating bottom-right Controls & Code corner pill.

- Audience: E-commerce product designers, growth engineers, and mobile frontend teams crafting tactile limited-drop countdown banners.
- Goal: Showcase one reusable, high-craft mobile flash-sale countdown strip centered cleanly on a dark studio stage with smooth split-flap kinematics, live stock feedback, and instant code copy.
- Tone: Urgent yet refined, mechanical, warm-tactical, kinetic, and crisp.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: motion (MIT), lucide-react (ISC), @fontsource-variable/space-grotesk (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' }.
  - Import @fontsource-variable/space-grotesk and @fontsource-variable/jetbrains-mono directly in src/main.tsx.
  - Keep all editable defaults (brand, drop title, sale/original prices, initial stock, countdown duration, urgency presets) inside src/content.ts.
  - Isolate pure Web Audio API split-flap soft tick and Claim Deal tactile confirmation chime synthesis in src/lib/sound.ts unlocked only on user gesture.
  - Keep the standalone strip encapsulated in src/components/FlashSaleCountdownStrip.tsx and provide copyable TSX/CSS snippets in src/components/StageControls.tsx.

## Variables
- [BRAND] — Store or drop brand name (default: "Kestrel"). Short invented store or hardware studio brand shown in the strip badge.
- [DROP_TITLE] — Featured drop product name (default: "Carbon Keycap Kit"). Concise fictional product title for the flash drop (no real brand names).
- [SALE_PRICE] — Flash sale price (default: "$89"). Discounted flash drop price including currency symbol.
- [ORIGINAL_PRICE] — Original list price (default: "$149"). Struck-through regular price shown next to the flash price.
- [INITIAL_CLAIMED] — Initial claimed stock count (out of 100) (default: "82"). Integer between 10 and 96 setting the initial claimed percentage and buyer count.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-countdown-flash-sale-strip in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/mobile-countdown-flash-sale-strip?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-countdown-flash-sale-strip · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
