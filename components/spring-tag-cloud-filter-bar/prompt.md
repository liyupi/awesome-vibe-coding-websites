# Spring Tag Cloud Filter Bar

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform pure crisp white solid canvas (#FFFFFF) with zero permanent headers, navbars, hero marketing copy, sidebars, or footers. Presents ONE playful, ultra-crisp multi-select facet & tag filter card titled '[FILTER_TITLE]' ('[BRAND] · [CATALOG_TAG]') featuring the 10 tactile category chips ('All', 'Design Systems', '3D Shaders', '60fps Motion', 'Typography', 'Audio', 'CLI Tools', 'Glass', 'Bento', 'Tokens') with live tabular item-count badges, silky physical spring selection bounce (`cubic-bezier(0.34, 1.56, 0.64, 1)`), a sliding Match Mode segmented toggle ('Match Any' / 'Match All'), a live filtered compact result-chips preview tray underneath displaying matched fictional catalog items with category color dots, a tactile '[RESET_LABEL]' pill button, and subtle gesture-gated Web Audio pop clicks on every chip click and toggle. Pre-select '60fps Motion' and 'Glass' under 'Match Any' on load so the initial state showcases vibrant active chips, live count badges, active Reset pill, and 6 vivid filtered result chips immediately! Mute toggle, Controls popover (Density toggle, Preset Selections, Clear All), and copyable shadcn/Tailwind + React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Frontend developers, design-system maintainers, indie makers, and SaaS teams building playful multi-select facet filter bars and tag clouds in React and Tailwind CSS.
- Goal: Present one joyful, tactile multi-select spring tag filter card centered on a pure #FFFFFF white gallery stage where toggling any of 10 counted category chips, switching Match Any vs Match All, inspecting live filtered result chips, and clicking Reset feels crisp, springy, and immediately usable.
- Tone: Crisp white bento clarity, playful tactile spring physics, bright balanced category accents, and quiet software craft.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: react (MIT), react-dom (MIT), lucide-react (ISC), tailwindcss (MIT), @tailwindcss/vite (MIT), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false }.
  - Import self-hosted @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx; zero external CDN links.
  - Structure into clean modular files: src/content.ts, src/types/filter.ts, src/lib/popAudio.ts, src/lib/exportTsx.ts, src/hooks/useReducedMotion.ts, src/components/TagChip.tsx, src/components/ResultPreviewStrip.tsx, src/components/SpringTagCloudFilterBar.tsx, src/components/StageCornerChrome.tsx, src/components/ControlsPopover.tsx, src/components/CodeDrawer.tsx, src/App.tsx, src/main.tsx, and src/index.css.
  - CRITICAL: Pin the outer bottom-right floating corner chrome container (holding the Mute toggle, Controls trigger/popover, and Code drawer trigger/slide-over) at fixed bottom-4 right-4 (16px inset) and ALWAYS put the exact HTML attribute data-vf-stage-chrome on that outer fixed wrapper so thumbnails and hover videos cleanly hide corner chrome while keeping it 100% interactive in the live demo.
  - Keep the outer 100dvh studio canvas strictly pure uniform solid #FFFFFF with zero viewport-wide dot grids, edge gradients, or outer banners.
  - Populate src/content.ts with 14 original fictional creative modules/kits (zero real brands or calendar years!) tagged richly across all 9 topical facets so EVERY single chip has a realistic live item count (e.g., All: 14, Design Systems: 5, 3D Shaders: 3, 60fps Motion: 5, Typography: 4, Audio: 3, CLI Tools: 3, Glass: 4, Bento: 4, Tokens: 5), AND so intersections like ('60fps Motion' + 'Glass') work cleanly in BOTH 'Match Any' (7 items) and 'Match All' (2 items) without looking broken!
  - Render the 10 exact tactile category chips in order: 'All', 'Design Systems', '3D Shaders', '60fps Motion', 'Typography', 'Audio', 'CLI Tools', 'Glass', 'Bento', 'Tokens'. Each chip displays a tiny vibrant facet color dot (or crisp check mark when selected), label, and rounded tabular count pill. Clicking 'All' clears individual selections so all 14 items display; clicking any topic chip toggles it with a snappy spring bounce animation (`scale 0.92 -> 1.06 -> 1.0` over 320ms `cubic-bezier(0.34, 1.56, 0.64, 1)`) and crisp active tint (deep carbon ink `#111827` or signature category accent fill with crisp contrast >=4.5:1).
  - Initialize on first load with '60fps Motion' and 'Glass' pre-selected and matchMode = 'any' so visitors immediately see colorful active spring chips, live count badges, the active 'Match Any / Match All' sliding segmented pill, the enabled '[RESET_LABEL]' pill, and a vibrant row of matched compact result chips underneath.
  - Implement the 'Match Any / Match All' sliding segmented control in the card header with a smooth spring-eased sliding white indicator pill inside a `#F3F4F6` recessed track, plus an inline '[RESET_LABEL]' pill showing active count (e.g. 'Reset (2)') that smoothly resets back to 'All'.
  - Render the live filtered compact result chips tray (`ResultPreviewStrip.tsx`) directly inside the lower bento compartment (`#F9FAFB` soft well with `1px solid #ECEEF2` border): show 'Showing X of 14 items' tabular readout + compact pill-shaped result chips (each showing a tiny category color dot, fictional kit title such as 'Prism Blur Deck', 'Kinetic Spring Rail', 'Subtle Tape Synth', 'Bento Token Grid', and primary tag badge). Clicking a result chip highlights it briefly with a subtle micro-pulse. If a 'Match All' combination matches 0 items, display a charming crisp empty pill ('No items match every tag — switch to Match Any or Reset') with a 1-click button.
  - Build src/lib/popAudio.ts using pure Web Audio API (zero external audio files, strictly gesture-gated on first user interaction): synthesize a cheerful, super subtle upward bubble pop (quick pitch-swept sine 420Hz -> 680Hz, 28ms) when selecting a chip, a softer downward pop (520Hz -> 340Hz, 24ms) when deselecting, a crisp 16ms switch tick for Match Any/All, and a light two-note pluck on Reset.
  - Keep SpringTagCloudFilterBar.tsx cleanly decoupled from StageCornerChrome so the Code drawer exports a copy-ready standalone shadcn/Tailwind + React TypeScript snippet with 1-click Copy TSX.

## Variables
- [BRAND] — Fictional Resource Library Name (default: "Kite Shelf"). Invented design-engineering catalog name shown in the document title, eyebrow, and exported TSX header.
- [FILTER_TITLE] — Filter Card Heading (default: "Explore Components"). Concise Plus Jakarta Sans heading at the top-left of the filter card.
- [CATALOG_TAG] — Collection Counter Label (default: "14 CURATED KITS"). Compact monospace badge summarizing total items (zero calendar years).
- [RESET_LABEL] — Reset Pill Copy (default: "Reset"). Action button copy that clears selected category chips back to All.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/spring-tag-cloud-filter-bar in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Pure Crisp White `#FFFFFF` — Default uniform 100dvh pure solid studio stage canvas and elevated card face
- Soft Bento Well `#F8FAFC` — Lower live filtered result-chips tray and segmented Match Any/All track
- Cloud Chip Idle `#F3F4F6` — Unselected category chip background and subtle count pill well
- Crisp Hairline `#E5E7EB` — 1px bento card border, divider hairline, and unselected chip outline
- Carbon Ink Primary `#0F172A` — Card title, active 'All' chip fill, active Match mode text, and primary copy (>16:1 contrast)
- Slate Secondary `#64748B` — Item counter caption, inactive Match mode label, and idle count numbers (>4.7:1 contrast)
- Spring Indigo Accent `#4F46E5` — Signature active fill for Motion, Design Systems, and Tokens chips (white text >7:1 contrast)
- Prism Sky Accent `#0284C7` — Signature active fill for Glass, 3D Shaders, and CLI Tools chips
- Coral Pop Accent `#E11D48` — Signature active fill for Audio, Typography, and Bento chips
- Fresh Emerald Dot `#059669` — Live match counter pulse dot and verified active state accent

### Typography
- Filter card title & chip labels: Plus Jakarta Sans (OFL), weights 500/600/700
- Result chips, Match Any/All toggle & Controls UI: Inter (OFL), weights 400/500/600
- Tabular item count badges, collection tag & TSX code: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Full-bleed 100dvh centered flexbox studio stage presenting ONE crisp bento multi-select filter card over generous #FFFFFF white gallery space. Desktop card width clamp(540px, 48vw, 660px) with 24px outer padding, balanced top bar (heading + Match Any/All segmented pill + Reset button), generous 10-chip spring tag cloud (8px gap, 36px chip height), and compact lower live filtered result-chips well (16px padding, smooth wrap). Mobile 390x844 spans calc(100vw - 24px) with cleanly wrapping chips, stacked header toggle, >=40px tap targets, and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Radius: 24px outer bento filter card with 1px crisp `#E5E7EB` hairline and whisper-soft ambient gallery shadow (`0 16px 40px -16px rgba(15,23,42,0.08)`); 16px recessed lower result-chips well; 9999px pill category chips, count badges, Match Any/All segmented switch, Reset pill, compact result chips, and corner chrome capsule.
- Motion: Spring chip selection bounce: clicking any of the 10 category chips plays a snappy 320ms spring overshoot (`scale 0.92 -> 1.06 -> 1.0` with `cubic-bezier(0.34, 1.56, 0.64, 1)`) paired with a gentle upward or downward Web Audio bubble pop.
- Motion: Sliding Match Any / Match All pill: 240ms spring-eased horizontal thumb glide inside the segmented control track.
- Motion: Live filtered result chips stagger: matched compact result chips scale and fade gently (`180ms ease-out`) when filters update, keeping card height calm and composed.
- Motion: Reduced-motion compliance: under prefers-reduced-motion: reduce, chip bounce and pill glides snap cleanly to their target states with zero bounce overshoot.
- Imagery: 100% pure code tactile CSS chips, live tabular count badges, semantic facet color dots, and Lucide vector icons — zero external images, audio files, or CDN links.

## Pages & Sections
### [BRAND] — Spring Tag Cloud Filter Bar (`index.html`)
1. **Pure Crisp White Studio Stage** — Full-viewport uniform solid pure white canvas (#FFFFFF) with zero permanent navbar, zero marketing hero copy, zero sidebar, zero footer, and zero VibeFather credit text. Centers the singular Spring Tag Cloud Filter Bar with generous minimalist whitespace.
   Layout: min-h-[100dvh] w-full bg-[#FFFFFF] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.
   Motion: Static uniform solid #FFFFFF backdrop with zero background patterns or outer shadows reaching edges.
2. **Bento Header, Match Mode Switch & Reset Pill** — Upper bar inside the filter card pairing '[FILTER_TITLE]' and '[BRAND] · [CATALOG_TAG]' on the left with the interactive sliding 'Match Any' / 'Match All' segmented toggle and crisp '[RESET_LABEL]' pill button (showing active tag count and subtle rotate icon) on the right.
   Layout: flex flex-wrap items-center justify-between gap-3 pb-4 border-b border-[#F1F5F9].
   Motion: 240ms spring-eased segmented thumb glide and subtle Reset pill enable/disable transition.
3. **Ten-Chip Interactive Spring Tag Cloud** — Centerpiece multi-select tag cloud displaying all 10 tactile chips with live tabular item-count badges: 'All', 'Design Systems', '3D Shaders', '60fps Motion', 'Typography', 'Audio', 'CLI Tools', 'Glass', 'Bento', and 'Tokens'. Opens with '60fps Motion' and 'Glass' selected so vibrant active chips, crisp check marks, and live counts shine immediately on first view.
   Layout: my-5 flex flex-wrap gap-2.
   Motion: 320ms physical spring scale bounce on every click plus subtle gesture-gated Web Audio pop clicks.
4. **Live Filtered Compact Result Chips Preview** — Soft recessed lower bento well (`#F8FAFC`, `border-[#ECEEF2]`) displaying a live header readout (green status dot + 'Showing X of 14 kits' + active logic badge) above compact, color-coded result chips for every matched fictional creative kit (e.g. 'Liquid Glass Deck', 'Spring Physics Rail', 'Refractive Audio Bar', 'Shader Mesh Studio', 'Bento Token Kit'), plus a graceful one-click recovery state if 'Match All' narrows to 0 matches.
   Layout: rounded-[16px] bg-[#F8FAFC] border border-[#E5E7EB]/80 p-4 flex flex-col gap-3.
   Motion: 180ms smooth opacity + scale reveal for filtered result chips and live tabular counter update.
5. **Corner Stage Chrome Pill, Controls & Copyable TSX Drawer (data-vf-stage-chrome)** — Pinned strictly to fixed bottom-4 right-4 (16px inset) inside an outer fixed wrapper carrying the exact HTML attribute data-vf-stage-chrome. Collapsed by default as ONE minimal crisp white capsule pill (height 38px, border #E5E7EB, bg-[#FFFFFF]/95 backdrop-blur-md shadow-sm) containing three triggers: Audio Mute/Unmute (Volume2/VolumeX), 'Controls' (SlidersHorizontal), and 'Code' (Code2). Clicking 'Controls' opens a tidy popover letting users toggle 'Show Count Badges', apply quick filter presets ('Visual Craft', 'Audio & Shaders', 'All Items'), or switch 'Compact / Comfortable' chip sizing. Clicking 'Code' slides open a right-edge drawer displaying a clean, copyable shadcn/Tailwind + React TypeScript snippet (SpringTagCloudFilterBar.tsx) with 1-click Copy TSX.
   Layout: Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.
   Motion: 180ms popover scale-fade and 240ms Code drawer slide-over; Escape and outside-click dismiss.

## Assets
- icon: lucide-react (ISC license) installed via npm for check marks, reset, filter cues, mute, and corner chrome (Check, RotateCcw, Sparkles, Layers, Volume2, VolumeX, SlidersHorizontal, Code2, Copy, X).
- font: Self-hosted via @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), and @fontsource/jetbrains-mono (OFL-1.1) imported in src/main.tsx; zero external font requests.

## Don'ts
- Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Do NOT render any permanent top navbar, directory search header, marketing hero copy, sidebar, or page footer outside the centered Spring Tag Cloud Filter Bar.
- Do NOT add background dot grids, subtle textures, or outer shadows reaching the viewport edges; keep the outer 100dvh studio canvas strictly uniform solid #FFFFFF.
- Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Do NOT display any calendar years (e.g. 2024, 2025, 2026) or dates anywhere on the card or sample items.
- Do NOT mention real design libraries or commercial tools (no Figma, Framer, Linear, Stripe, Vercel, Radix, Shadcn trademark in sample kit names).
- Do NOT load external audio files, images, CDN fonts, or external network requests; synthesize pop clicks strictly via gesture-gated Web Audio API with Vite base: './' and build.sourcemap: false.
- Do NOT allow horizontal overflow or clipped chips at 390x844 mobile or 1440x900 desktop.
- Do NOT import demo chrome inside SpringTagCloudFilterBar.tsx or the exported Copy TSX snippet.

---
— Prompt by VibeFather · https://vibefather.ai/t/spring-tag-cloud-filter-bar · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
