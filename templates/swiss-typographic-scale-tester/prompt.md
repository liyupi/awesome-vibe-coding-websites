# Swiss Typographic Scale Tester

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform pure Swiss alabaster solid canvas (#F5F4F0) with zero permanent headers, navbars, hero marketing copy, sidebars, or footers. Presents ONE sharp-cornered (0–2px) Swiss typography hierarchy inspector card featuring an interactive Base Font Size slider ('14px'–'20px', default '16px') and a 4-option Modular Scale ratio selector ('1.125 Minor', '1.250 Major', '1.333 Fourth', '1.618 Golden', default '1.250 Major'), live stacked Display / H1 / H2 / Body / Caption specimens styled in high-contrast grotesque Swiss typography with signal-vermilion (#E03C28) tabular pixel/rem badges and calculated line-heights, plus a crisp 1-click 'Copy CSS' button exporting `:root` CSS Custom Properties (`--text-display` through `--text-caption`) with instant copied confirmation. Controls popover (Font Weight preset, Root Rem Base 16px/10px, Live Specimen Text toggle, Reset) and copyable shadcn/Tailwind + React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Designers, design-systems engineers, and typography-obsessed frontend developers inspecting modular type ratios and generating CSS Custom Properties in React and Tailwind CSS.
- Goal: Deliver one razor-sharp International Typographic Style modular scale inspector centered on a pure #F5F4F0 Swiss alabaster stage where scrubbing the 14px–20px base slider, toggling 1.125/1.250/1.333/1.618 ratios, reading vermilion px/rem badges, and copying clean `:root` CSS tokens feels effortless and unmistakably Swiss.
- Tone: International Typographic Style discipline, austere hairline grids, sharp 0–2px architectural geometry, and signal-vermilion mathematical clarity.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: react (MIT), react-dom (MIT), lucide-react (ISC), tailwindcss (MIT), @tailwindcss/vite (MIT), @fontsource/inter (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false }.
  - Import self-hosted @fontsource/inter (400, 500, 600, 700, 800) and @fontsource/ibm-plex-mono (400, 500, 600) in src/main.tsx; zero external CDN links.
  - Structure into clean modular files: src/content.ts, src/types/typeScale.ts, src/lib/scaleMath.ts, src/lib/exportTsx.ts, src/hooks/useReducedMotion.ts, src/components/ScaleControlBar.tsx, src/components/SpecimenRow.tsx, src/components/SwissTypeScaleCard.tsx, src/components/StageCornerChrome.tsx, src/components/ControlsPopover.tsx, src/components/CodeDrawer.tsx, src/App.tsx, src/main.tsx, and src/index.css.
  - CRITICAL: Pin the outer bottom-right floating corner chrome container (holding the Controls trigger/popover and Code drawer trigger/slide-over) at fixed bottom-4 right-4 (16px inset) and ALWAYS put the exact HTML attribute data-vf-stage-chrome on that outer fixed wrapper so thumbnails and hover videos cleanly hide corner chrome while keeping it 100% interactive in the live demo.
  - Keep the outer 100dvh studio canvas strictly pure uniform solid #F5F4F0 with zero viewport-wide grid lines, noise overlays, gradients, or vignettes touching the edges.
  - Enforce strict Swiss 0–2px architectural corner radii (`rounded-[2px]` or `rounded-none`) across the main inspector card, ratio buttons, vermilion px/rem badges, slider thumb, and Copy CSS button — ZERO bubbly rounded-2xl SaaS cards!
  - Implement deterministic modular scale math in src/lib/scaleMath.ts: baseSize in [14..20] (integer steps, default 16px) and 4 exact ratios: '1.125 Minor' (1.125), '1.250 Major' (1.25, default active), '1.333 Fourth' (1.333), and '1.618 Golden' (1.618). Compute 5 stacked levels cleanly from `baseSize * Math.pow(ratio, step)`: Display (step +3, tight tracking -0.035em, lineHeight 1.05, visually clamped cleanly inside its container width so even 1.618 Golden at 20px never overflows horizontally!), H1 (step +2, tracking -0.025em, lineHeight 1.12), H2 (step +1, tracking -0.015em, lineHeight 1.22), Body (step 0, tracking 0em, lineHeight 1.55), and Caption (step -1, tracking +0.02em, lineHeight 1.45). Note: display exact true mathematical `px` and `rem` values in the signal-vermilion `#E03C28` badges (e.g. `31.3px / 1.95rem`), and guard visual overflow via clean `truncate` or `overflow-hidden` so extreme Golden 20px specimens stay razor-sharp inside the grid with 0px horizontal scroll!
  - Each specimen row sits on a crisp Swiss grid separated by 1px `#141413`/15 rules: left column shows level tag ('DISPLAY', 'H1', 'H2', 'BODY', 'CAPTION') + signal-vermilion `#E03C28` crisp rectangular px/rem badge (`px` + `rem`) + compact line-height/tracking note; right column renders the live grotesque specimen ('[SAMPLE_HEADLINE]' for Display, concise editorial Swiss lines for H1/H2/Body/Caption) that updates smoothly in real time as the slider drags or ratio switches.
  - Include a prominent crisp 1-click 'Copy CSS' button (`bg-[#141413] text-[#FAFAF8] hover:bg-[#E03C28]`) in the card header/footer bar that copies valid `:root` CSS Custom Properties (`--vf-type-base`, `--vf-type-ratio`, `--text-display`, `--text-h1`, `--text-h2`, `--text-body`, `--text-caption` with `rem` values and `px` comments) to clipboard and switches crisply to 'Copied CSS' with a vermilion check indicator for 2.2s, plus an inline collapsible 2-line preview pill showing the live `--text-display` / `--text-h1` tokens.
  - Keep SwissTypeScaleCard.tsx cleanly decoupled from StageCornerChrome so the Code drawer exports a copy-ready standalone shadcn/Tailwind + React TypeScript snippet with 1-click Copy TSX.

## Variables
- [BRAND] — Fictional Swiss Design Studio Name (default: "Helvetik Studio"). Invented Swiss typographic lab name shown in the document title, card eyebrow, and exported TSX header.
- [CARD_TITLE] — Inspector Card Heading (default: "Typographic Scale"). Flush-left grotesque heading at the top-left of the Swiss inspector card.
- [SPEC_CODE] — Grid System Reference Tag (default: "GRID / RATIO-01"). Compact monospace Swiss specification tag (zero calendar years).
- [SAMPLE_HEADLINE] — Display Specimen Phrase (default: "Form follows grid"). Concise 3–4 word grotesque headline rendered at the top Display scale tier.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/swiss-typographic-scale-tester in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Swiss Alabaster Canvas `#F5F4F0` — Default uniform 100dvh pure solid studio stage canvas
- Drafting Paper White `#FDFCF9` — Sharp-cornered Swiss inspector card shell and corner chrome bar
- Muted Grid Well `#ECEAE3` — Segmented modular scale selector tray and slider track recess
- Architectural Ink `#141413` — All specimen typography, card heading, active scale button, and Copy CSS CTA (>16:1 contrast)
- Graphite Metadata `#57554F` — Line-height metrics, ratio descriptions, and inactive scale buttons (>6.5:1 contrast)
- Rule Hairline `#D4D1C7` — 1px Swiss architectural grid borders and horizontal specimen dividers
- Signal Vermilion `#E03C28` — Signature Swiss px/rem badges, slider active fill/thumb, active step marker, and CTA hover accent
- Vermilion Paper Wash `#FCEAE7` — Soft architectural badge background tint behind high-contrast vermilion px/rem pills

### Typography
- Card title, modular scale labels & all live grotesque specimens (Display/H1/H2/Body/Caption): Inter (OFL), weights 400/500/600/700/800
- Vermilion px/rem badges, ratio numbers (1.125-1.618), CSS Custom Properties & TSX code: IBM Plex Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Full-bleed 100dvh centered flexbox studio stage presenting ONE sharp-cornered Swiss typography hierarchy inspector card over generous #F5F4F0 alabaster whitespace. Desktop card width clamp(620px, 56vw, 760px) with strict 0-2px architectural border, 24px internal frame padding, split control header (Base Font Size 14px-20px slider + 4-button Modular Scale selector), 5 cleanly hairlined specimen rows with 168px left spec rail and fluid right specimen column, and crisp bottom Copy CSS Custom Properties action bar with >=44px button height. Mobile 390x844 spans calc(100vw - 24px) with stacked spec badges above each specimen line and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Radius: Strict International Typographic Style 0px–2px crisp architectural corners across card shell (2px), ratio selector buttons (2px), vermilion px/rem badges (2px), range slider thumb (0px square block), Copy CSS button (2px), and corner chrome bar (2px).
- Motion: Live scale recalibration: scrubbing the 14px–20px Base Font Size slider updates every specimen size, line-height, and signal-vermilion px/rem readout smoothly with zero jitter.
- Motion: Ratio step transition: switching across 1.125 Minor, 1.250 Major, 1.333 Fourth, and 1.618 Golden animates specimen font-size over 180ms cubic-bezier(0.2, 0, 0, 1) with crisp architectural precision.
- Motion: Copy CSS confirmation: clicking Copy CSS flips sharply to a vermilion-accented 'Copied :root CSS' confirmation state for 2.2s.
- Motion: Reduced-motion compliance: under prefers-reduced-motion: reduce, ratio transitions apply instantaneously with zero animation delay.
- Imagery: 100% pure code Swiss typographic grid, crisp hairline rules, live mathematical scale specimens, and Lucide vector icons — zero external images or CDN requests.

## Pages & Sections
### [BRAND] — Swiss Typographic Scale Tester (`index.html`)
1. **Swiss Alabaster Pure Studio Stage** — Full-viewport uniform solid Swiss alabaster canvas (#F5F4F0) with zero permanent navbar, zero marketing hero copy, zero sidebar, zero footer, and zero VibeFather credit text. Centers the singular sharp-cornered Swiss Typographic Scale Tester cleanly with generous gallery whitespace.
   Layout: min-h-[100dvh] w-full bg-[#F5F4F0] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.
   Motion: Static uniform solid #F5F4F0 Swiss alabaster canvas with zero edge grid lines or vignettes.
2. **Swiss Grid Header & Modular Ratio Control Strip** — Sharp-bordered top control zone inside the #FDFCF9 card. Upper row sets '[CARD_TITLE]' flush-left beside '[BRAND] / [SPEC_CODE]' and a live ratio formula tag (e.g., '16px × 1.250ⁿ') on the right. Directly below sits a clean 2-column Swiss workbench bar: left houses the interactive 'Base Font Size' slider (`14px`–`20px`) with crisp vermilion numeric readout (`16px`); right houses the 4 sharp-cornered Modular Scale ratio buttons ('1.125 Minor', '1.250 Major', '1.333 Fourth', '1.618 Golden').
   Layout: pb-5 border-b border-[#141413]/20 flex flex-col gap-4.
   Motion: Instant 1:1 slider feedback and crisp 140ms ink-invert active state on scale ratio buttons.
3. **Stacked Display to Caption Live Specimen Matrix** — Five crisp architectural rows separated by 1px `#D4D1C7` hairlines for Display (`step +3`), H1 (`step +2`), H2 (`step +1`), Body (`step 0`), and Caption (`step -1`). Each row pairs a structured left metadata rail — bold tier label, signature signal-vermilion `#E03C28` rectangular `px / rem` badge (e.g., `31.3px · 1.95rem`), and subtle line-height readout — with the flush-left live grotesque specimen on the right ('[SAMPLE_HEADLINE]' for Display, concise authentic typographic lines for H1, H2, Body, and Caption).
   Layout: divide-y divide-[#D4D1C7] w-full overflow-hidden.
   Motion: 180ms precision typographic size transition when toggling modular scale presets.
4. **One-Click Copy CSS Custom Properties Bar** — Austere bottom footer strip inside the Swiss card displaying a compact monospace preview of live `:root` custom properties (`--text-display: 1.953rem; --text-h1: 1.563rem; ...`) on the left paired with the prominent sharp-cornered 'Copy CSS Variables' primary button (switching to vermilion-checked 'Copied CSS' on click) and a quiet Reset trigger on the right.
   Layout: pt-4 mt-2 border-t border-[#141413]/20 flex items-center justify-between gap-3 flex-wrap.
   Motion: 140ms crisp ink-to-vermilion hover shift and instant copied confirmation feedback.
5. **Corner Stage Chrome Bar, Controls & Copyable TSX Drawer (data-vf-stage-chrome)** — Pinned strictly to fixed bottom-4 right-4 (16px inset) inside an outer fixed wrapper carrying the exact HTML attribute data-vf-stage-chrome. Collapsed by default as ONE sharp 2px architectural Swiss chrome bar (height 38px, border-[#141413]/20, bg-[#FDFCF9]/95) containing two crisp triggers: 'Controls' (SlidersHorizontal) and 'Code' (Code2). Clicking 'Controls' opens a clean sharp-cornered popover letting users switch Specimen Weight ('Bold 700' / 'Medium 500'), Rem Base ('16px' / '10px'), and 'Reset Scale'. Clicking 'Code' slides open a right-edge drawer displaying a clean, copyable shadcn/Tailwind + React TypeScript snippet (SwissTypeScaleCard.tsx) with 1-click Copy TSX.
   Layout: Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.
   Motion: 160ms sharp opacity-translate popover reveal and 220ms Code drawer slide-over; Escape and outside-click dismiss.

## Assets
- icon: lucide-react (ISC license) installed via npm for Copy CSS, confirmation check, reset, and corner chrome (Copy, Check, RotateCcw, SlidersHorizontal, Code2, X).
- font: Self-hosted via @fontsource/inter (OFL-1.1) and @fontsource/ibm-plex-mono (OFL-1.1) imported in src/main.tsx; zero external font requests.

## Don'ts
- Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Do NOT render any permanent top navbar, marketing hero copy, sidebar, or page footer outside the centered Swiss Typographic Scale Tester card.
- Do NOT paint viewport-wide grid lines, noise borders, or vignette gradients touching the perimeter of the #F5F4F0 Swiss alabaster canvas; keep the outer viewport strictly uniform solid #F5F4F0.
- Do NOT use soft pill or rounded-2xl SaaS styling on this Swiss component; enforce crisp 0px–2px architectural corners throughout.
- Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Do NOT display any calendar years (e.g. 2024, 2025, 2026) or dates anywhere in specimen lines or metadata.
- Do NOT allow 1.618 Golden at 20px base font size to cause horizontal overflow or broken wrapping at 1440x900 desktop or 390x844 mobile (always clip/contain extreme display specimen widths cleanly while keeping mathematical px/rem badges exact).
- Do NOT load external fonts, images, or CDN scripts; self-host all fonts locally with Vite base: './' and build.sourcemap: false.
- Do NOT import demo chrome inside SwissTypeScaleCard.tsx or the exported Copy TSX snippet.

---
— Prompt by VibeFather · https://vibefather.ai/t/swiss-typographic-scale-tester · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
