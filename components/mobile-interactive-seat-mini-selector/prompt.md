# Mobile Interactive Seat Mini Selector

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A standalone, zero-chrome dark mobile theater and rail seat matrix selector component for [BRAND] centered on an obsidian studio backdrop (#090A0E). Features a luminous curved SVG screen arc, interactive Standard, VIP Lounge, and Occupied seats with spring micro-pops and Web Audio feedback, animated selected seat code pills with one-tap removal, a live total price action bar with confirmation morph, and a floating bottom-right Controls & Code corner pill.

- Audience: Product designers, ticketing engineers, and mobile web developers looking for a refined, reusable dark-mode seat selection primitive.
- Goal: Present one singular, high-craft seat selection component at realistic mobile studio proportions with immediate interactive clarity, smooth spring states, and one-click code copy.
- Tone: Architectural, crisp, tactile, minimal, and focused.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: motion (MIT), lucide-react (ISC), @fontsource-variable/inter (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' }.
  - Import @fontsource-variable/inter and @fontsource-variable/jetbrains-mono directly in src/main.tsx.
  - Keep all editable defaults, venue seating definitions (theater 6x8 and rail 6x4), tier pricing, and labels centralized in src/content.ts.
  - Isolate pure Web Audio API seat select, VIP chime, deselect click, and occupied soft thud synthesis inside src/lib/sound.ts unlocked on first user gesture.
  - Keep the reusable selector cleanly encapsulated in src/components/SeatMiniSelector.tsx and mirror clean copyable TSX/CSS snippets in src/components/StageControls.tsx.

## Variables
- [BRAND] — Venue or transit brand name (default: "Lumenhall"). Short invented cinema, concert, or rail brand displayed cleanly in the component header.
- [EVENT_TITLE] — Screening or route title (default: "Nocturne in 70mm"). Fictional screening, performance, or transit route title (no calendar dates).
- [SESSION_TAG] — Session time & hall badge (default: "19:45 · Hall 04"). Time-of-day and room/coach tag without any calendar date or year.
- [STANDARD_PRICE] — Standard seat unit price (USD) (default: "16"). Whole-number dollar price per standard seat.
- [VIP_PRICE] — VIP seat unit price (USD) (default: "22"). Whole-number dollar price per VIP lounge seat.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-interactive-seat-mini-selector in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/mobile-interactive-seat-mini-selector?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-interactive-seat-mini-selector · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
