# Mobile Expandable Menu Category Pill

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A standalone, zero-chrome mobile horizontal category pill strip with an expandable frosted all-categories overlay grid for [BRAND], centered on a clean warm alabaster (#F7F3EC) studio canvas. Features a smoothly scrollable 7-category strip with a spring-animated sliding active pill/underline indicator, a right-pinned rotating chevron toggle button, an unfolded-by-default frosted-glass full-category picker grid with live synchronized item counters and availability filters, a compact blurred menu preview tray underneath, optional gesture-unlocked Web Audio tactile ticks, and a compact bottom-right Controls & Code pill.

- Audience: Mobile product designers, frontend engineers, and commerce UI teams building thumb-friendly sticky category filter bars with expandable full-grid category drawers.
- Goal: Present one singular, museum-grade reusable mobile menu category pill component at generous studio dimensions, opening in its signature expanded frosted overlay grid state while staying fluidly interactive across desktop and 390px mobile.
- Tone: Warm humanist, tactile paper craft, editorial minimal, crisp, and effortlessly responsive.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: motion (MIT), lucide-react (ISC), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource-variable/newsreader (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' }.
  - Import @fontsource-variable/plus-jakarta-sans, @fontsource-variable/newsreader, and @fontsource-variable/jetbrains-mono directly in src/main.tsx.
  - Centralize all configurable defaults ([BRAND], [MENU_TITLE], [DEFAULT_CATEGORY], [FILTER_HIGHLIGHT], [CURRENCY_SYMBOL]), the 7 categories with item rosters, availability flags, theme presets, and clean copyable TSX/CSS snippets inside src/content.ts.
  - Isolate pure Web Audio API soft tactile paper-click and frosted-unfold chime synthesis inside src/lib/sound.ts, initialized strictly on the first user gesture and muted-safe.
  - Build the horizontal category pill rail with spring sliding indicator and auto-centering scroll in src/components/CategoryPillStrip.tsx, the expandable frosted all-categories grid and compact underlying menu preview tray in src/components/ExpandableCategoryBar.tsx, and the floating bottom-right Controls/Code chrome in src/components/StageControls.tsx.

## Variables
- [BRAND] — Invented shop or cafe brand name (default: "Taro & Hearth"). Fictional bakery, cafe, or boutique retail name shown subtly in the component's micro-eyebrow.
- [MENU_TITLE] — Catalog or menu label (default: "Morning Bakehouse"). Concise 2-word heading paired with the live total items counter inside the compact header.
- [DEFAULT_CATEGORY] — Initially active category label (default: "Seasonal"). Name of the primary category highlighted on load across both the pill strip and expanded picker grid.
- [FILTER_HIGHLIGHT] — Curated quick-filter chip label (default: "Baker Picks"). Label for the curated availability filter chip inside the expanded overlay grid.
- [CURRENCY_SYMBOL] — Menu item price currency symbol (default: "$"). Currency symbol used for prices inside the compact menu preview rows beneath the frosted overlay.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-expandable-menu-category-pill in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/mobile-expandable-menu-category-pill?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-expandable-menu-category-pill · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
