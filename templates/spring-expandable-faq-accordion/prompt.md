# Spring Expandable FAQ Accordion

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform warm archival paper solid canvas (#F6F3EC) with zero permanent headers, navbars, hero marketing copy, sidebars, or footers. Presents ONE refined editorial SaaS FAQ accordion card containing 5 thoughtful, concrete product questions (with item 01 expanded on initial load), silky spring height interpolation (measured physics-driven or smooth spring-eased height expansion without content jump), crisp rotating geometric plus/minus hairline indicators, an animated terracotta active left accent rule on expanded rows, a compact inline keyword filter input with clear button, and a synchronized 'Expand All / Collapse All' toggle inside the card header, paired with subtle gesture-gated Web Audio paper-click feedback. Mute toggle, Controls popover (single vs multi expand mode, spring feel preset, reset), and copyable shadcn/Tailwind + React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Product designers, SaaS founders, and frontend engineers adding a calm, high-conversion editorial FAQ accordion with tactile spring physics to pricing and landing pages.
- Goal: Deliver one gallery-grade warm archival SaaS FAQ accordion centered on a pure #F6F3EC paper stage where opening the first question immediately communicates editorial restraint, silky spring height interpolation, crisp geometric plus/minus rotation, terracotta active left rule, inline filtering, and quiet paper-click audio.
- Tone: Warm archival paper, quiet Swiss-editorial typography, restrained literary craft, and tactile spring clarity.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: react (MIT), react-dom (MIT), lucide-react (ISC), tailwindcss (MIT), @tailwindcss/vite (MIT), @fontsource/fraunces (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false }.
  - Import self-hosted @fontsource/fraunces (400, 500, 600), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx; zero external CDN links.
  - Structure into clean modular files: src/content.ts, src/types/faq.ts, src/lib/paperAudio.ts, src/lib/exportTsx.ts, src/hooks/useReducedMotion.ts, src/components/SpringHeight.tsx, src/components/PlusMinusGlyph.tsx, src/components/SpringFaqAccordion.tsx, src/components/StageCornerChrome.tsx, src/components/ControlsPopover.tsx, src/components/CodeDrawer.tsx, src/App.tsx, src/main.tsx, and src/index.css.
  - CRITICAL: Pin the outer bottom-right floating corner chrome container (holding the Mute toggle, Controls trigger/popover, and Code drawer trigger/slide-over) at fixed bottom-4 right-4 (16px inset) and ALWAYS put the exact HTML attribute data-vf-stage-chrome on that outer fixed wrapper so thumbnails and hover videos cleanly hide corner chrome while keeping it 100% interactive in the live demo.
  - Keep the outer 100dvh studio backdrop strictly pure uniform solid #F6F3EC with zero viewport-wide radial gradients, paper noise borders touching edges, or vignette shadows!
  - Populate src/content.ts with 5 thoughtful, concrete SaaS FAQ entries for [BRAND] (indexed 01 through 05, each with id, indexLabel, categoryTag, question, answer, and keywords): 01 Seat & usage billing without surprise overages, 02 Granular workspace roles & SSO handoff, 03 Zero-downtime data export & portability, 04 Custom domain & versioned publish environments, and 05 Uptime guarantees & direct engineering support (referencing [SUPPORT_EMAIL]). Ensure ZERO calendar years (no 2024/2025/2026) anywhere.
  - Open strictly with item 01 expanded on initial load (openIds = ['faq-1']) in multi-expand mode by default so clicking additional rows smoothly opens them alongside or lets the user toggle 'Expand All' / 'Collapse All' seamlessly (and switch to single-open mode via Controls).
  - Build src/components/SpringHeight.tsx using real requestAnimationFrame damped harmonic spring physics (stiffness/damping driven by preset: 'Silk' default k=240/d=26, 'Snappy' k=380/d=32, 'Editorial' k=150/d=22) measuring inner content height via ResizeObserver so height interpolates silkily with subtle physical settle, zero text clipping, and immediate snap under prefers-reduced-motion.
  - Build src/components/PlusMinusGlyph.tsx as a crisp geometric 20px SVG two-bar cross indicator where the horizontal bar remains anchored and the vertical bar rotates cleanly 90deg and scales smoothly into the horizontal bar (crisp plus-to-minus morph, 1.5px strokes, terracotta tint when open).
  - Render an active left accent rule (3px rounded vertical bar in warm terracotta #B84A27) inside each accordion row that animates smoothly from scaleY(0) to scaleY(1) along the left edge when expanded, paired with a warm #F8F5EE subtle expanded row wash.
  - Place a compact, refined card header toolbar directly inside the matte ivory card: editorial serif heading '[CARD_TITLE]' + subtle '[CARD_SUBTITLE]' + live open/matched counter pill ('1 of 5 open') on top, followed by an inline single-row control strip containing the compact search/filter input ('[FILTER_PLACEHOLDER]' with magnifying glass icon, instant live matching against questions, answers, and tags, and an X clear button when non-empty) alongside the crisp 'Expand All' / 'Collapse All' toggle button.
  - Include a graceful inline empty-filter state inside the card body when a query matches zero questions, with a one-click 'Clear filter' button to restore all 5 items.
  - Build src/lib/paperAudio.ts using pure Web Audio API (zero external audio files, strictly gesture-gated on first user click/key): synthesize an ultra-soft archival paper-click (tiny 18ms filtered pink/white noise burst at 2.4kHz bandpass + delicate 520Hz damped micro-tap on expand, slightly warmer 390Hz muted settle on collapse, and a quiet crisp double-leaf rustle on Expand All / Collapse All).
  - Keep SpringFaqAccordion.tsx cleanly decoupled from StageCornerChrome so the Code drawer exports a copy-ready standalone shadcn/Tailwind + React TypeScript snippet with full keyboard accessibility (Enter/Space/ArrowUp/ArrowDown/Home/End across accordion triggers).

## Variables
- [BRAND] — Fictional SaaS Product Name (default: "Vellum Cloud"). Invented editorial SaaS platform used in the document title, FAQ answers, and exported TSX header.
- [CARD_TITLE] — Accordion Card Heading (default: "Frequently Asked Questions"). Editorial serif heading displayed at the top-left of the centered FAQ card.
- [CARD_SUBTITLE] — Card Header Subtitle (default: "Pricing clarity, workspace permissions, and data portability"). Concise subtitle positioned directly beneath the card heading.
- [FILTER_PLACEHOLDER] — Inline Filter Input Placeholder (default: "Filter questions..."). Compact placeholder text inside the inline FAQ search input.
- [SUPPORT_EMAIL] — Fictional Support Address (default: "hello@vellumcloud.example"). Fictional support contact email mentioned in the final FAQ answer.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/spring-expandable-faq-accordion in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Warm Archival Paper `#F6F3EC` — Default uniform 100dvh pure solid studio stage canvas
- Matte Ivory Folio `#FCFBF8` — Centered editorial FAQ accordion card surface and corner chrome capsule
- Soft Linen Wash `#F7F3EA` — Subtle expanded row background tint, inline filter well, and toggle hover fill
- Warm Limestone Rule `#E4DDD0` — 1px outer card border, internal row hairlines, and filter input border
- Espresso Editorial Ink `#1E1B18` — Fraunces card heading, accordion question titles, and active controls (>14:1 contrast)
- Muted Umber Ink `#5E574E` — Expanded answer body prose, card subtitle, and secondary metadata (>6.2:1 contrast)
- Burnt Sienna Accent `#B84A27` — Active left accent rule, open plus/minus geometric indicator, focus ring, and matched query highlight
- Terracotta Blush Tint `#F3E4DC` — Soft highlight badge fill for category tags on expanded rows and matched term accents
- Archival Stone Index `#8B8276` — Monospace 01-05 row numbers, inactive glyph strokes, and search icon
- Botanical Sage Confirm `#2E6F56` — Copied TSX confirmation state and live audio-active indicator dot

### Typography
- Card title & expressive editorial numerals: Fraunces (OFL), weights 400/500/600
- FAQ questions, answer prose, filter input & Controls UI: Inter (OFL), weights 400/500/600
- 01-05 row indices, open-count telemetry, category badges & TSX code: JetBrains Mono (OFL), weights 400/500

### Layout & motion
- Spacing: Full-bleed 100dvh centered flexbox studio stage displaying ONE editorial FAQ card centered over abundant #F6F3EC warm paper whitespace. Desktop card width clamp(540px, 46vw, 660px) with 28px header padding, 20px horizontal / 18px vertical row padding, 12px inline filter-to-toggle toolbar gap, and >=44px touch targets on every accordion trigger, filter clear button, and bulk toggle. Mobile 390x844 spans calc(100vw - 24px) with 18px card padding, stacked filter + Expand All toolbar if needed, and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Radius: 20px matte ivory outer card shell with 1px warm limestone hairline and gentle warm ambient elevation shadow; 12px inline filter input and Expand All button; 6px category tags; 9999px active left accent bar caps, open-count pill, and bottom-right corner chrome capsule.
- Motion: Spring height interpolation: requestAnimationFrame damped harmonic spring (default Silk k=240, d=26) smoothly expanding and collapsing each answer panel with synchronized opacity/translateY settle (8px to 0px) and zero clipped descendants.
- Motion: Rotating geometric plus/minus glyph: 260ms cubic-bezier(0.22, 1, 0.36, 1) 90deg vertical-bar rotation and scale contraction into a crisp minus stroke, tinting smoothly from #8B8276 to #B84A27.
- Motion: Active left accent rule: 240ms cubic-bezier(0.22, 1, 0.36, 1) scaleY(0 -> 1) reveal anchored at the row center alongside a 200ms soft linen row wash transition.
- Motion: Bulk Expand All / Collapse All cascade: staggered 35ms per-row spring cascade so all 5 rows unfold like archival pages rather than snapping mechanically.
- Motion: Reduced-motion compliance: under prefers-reduced-motion: reduce, spring height, accent rule, and plus/minus indicator switch immediately with clean opacity updates.
- Imagery: 100% pure code editorial typography, crisp geometric SVG plus/minus hairline glyph, warm archival CSS depth, and Lucide vector icons — zero raster images, external fonts, or remote network URLs.

## Pages & Sections
### [BRAND] — Spring Expandable FAQ Accordion (`index.html`)
1. **Warm Archival Paper Studio Stage** — Full-viewport uniform solid warm archival paper canvas (#F6F3EC) with zero permanent navbar, zero marketing hero copy, zero sidebar, zero footer, and zero VibeFather credit text. Centers the singular Spring Expandable FAQ Accordion card gracefully with generous gallery whitespace.
   Layout: min-h-[100dvh] w-full bg-[#F6F3EC] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.
   Motion: Static uniform solid #F6F3EC studio canvas with zero viewport-wide gradients or edge vignettes.
2. **Editorial Card Header, Inline Filter & Bulk Toggle** — Top interior band of the centered #FCFBF8 matte ivory card. Upper row pairs the Fraunces serif heading '[CARD_TITLE]' and muted umber '[CARD_SUBTITLE]' on the left with a crisp monospace status pill ('1 / 5 open') on the right. Directly below sits a single-row compact toolbar combining an inline live filter input ('[FILTER_PLACEHOLDER]' with search icon and instant clear X button) and the tactile 'Expand All' / 'Collapse All' toggle button that flips dynamically once all visible rows are open.
   Layout: px-5 pt-6 pb-4 sm:px-7 sm:pt-7 sm:pb-5 border-b border-[#E4DDD0]; toolbar mt-4 flex flex-col sm:flex-row items-stretch sm:items-center gap-2.5.
   Motion: Crisp focus ring transition (#B84A27/30) on filter input and subtle scale(0.98) press detent on Expand All / Collapse All.
3. **5-Item Spring Accordion List with Active Left Accent Rule** — Five editorial SaaS FAQ rows separated by fine #E4DDD0 hairlines, with item 01 expanded by default on initial load: (01) 'How does seat-based billing handle seasonal team changes?', (02) 'Can we enforce SSO and role-scoped review approvals?', (03) 'How clean is full workspace export if we ever migrate?', (04) 'Do staging previews support password gates and custom domains?', and (05) 'What uptime guarantee and direct support response do we receive?' (referencing [SUPPORT_EMAIL]). Each row displays a JetBrains Mono index (01–05), crisp question title, subtle topic badge, and the rotating geometric plus/minus indicator on the right. Expanded rows show a 3px burnt sienna (#B84A27) left accent rule, warm #F7F3EA tint, and silky spring-interpolated answer prose.
   Layout: divide-y divide-[#E4DDD0]; each row relative pl-5 pr-5 sm:pl-7 sm:pr-7 transition-colors with left 3px vertical accent bar inset-y-3 left-0 rounded-r-full.
   Motion: requestAnimationFrame harmonic spring height interpolation, 260ms rotating geometric plus/minus morph, 240ms left accent bar scaleY reveal, and subtle gesture-gated Web Audio paper-click on toggle.
4. **Corner Stage Chrome Pill, Controls & Copyable TSX Drawer (data-vf-stage-chrome)** — Pinned strictly to fixed bottom-4 right-4 (16px inset) inside an outer fixed wrapper carrying the exact HTML attribute data-vf-stage-chrome. Collapsed by default as ONE minimal matte ivory capsule pill (height 38px, border #E4DDD0, bg-[#FCFBF8]/95 backdrop-blur-md) containing three triggers: Paper-Click Mute/Unmute (Volume2/VolumeX), 'Controls' (SlidersHorizontal), and 'Code' (Code2). Clicking 'Controls' opens a compact archival popover letting users switch Expansion Mode ('Multi-open' vs 'Single-open'), Spring Feel ('Silk', 'Snappy', 'Editorial'), and 'Reset Default'. Clicking 'Code' opens a right-edge slide-over drawer displaying a clean, copyable shadcn/Tailwind + React TypeScript snippet (SpringFaqAccordion.tsx) with 1-click Copy TSX.
   Layout: Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.
   Motion: 180ms popover scale-fade and 240ms Code drawer slide-over; Escape and outside-click dismiss.

## Assets
- icon: lucide-react (ISC license) installed via npm for filter search, clear, expand/collapse all, and corner chrome (Search, X, ChevronsUpDown, ChevronsDownUp, SlidersHorizontal, Volume2, VolumeX, Code2, Copy, Check, RotateCcw).
- font: Self-hosted via @fontsource/fraunces (OFL-1.1), @fontsource/inter (OFL-1.1), and @fontsource/jetbrains-mono (OFL-1.1) imported in src/main.tsx; zero external font requests.

## Don'ts
- Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Do NOT render any permanent top navbar, marketing hero copy, sidebar, or page footer outside the centered FAQ accordion card.
- Do NOT paint viewport-wide radial gradients, textured noise edges, or dark vignettes touching the perimeter of the #F6F3EC warm archival paper stage; keep the outer viewport strictly uniform solid #F6F3EC.
- Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Do NOT display any calendar years (e.g. 2024, 2025, 2026) or absolute calendar dates anywhere in UI copy or FAQ answers.
- Do NOT use real SaaS brand names, third-party trademarks, or copied FAQ wording.
- Do NOT load external audio files, CDN fonts, or external network requests; synthesize paper-click micro-sounds purely via gesture-gated Web Audio API and bundle fonts locally with Vite base: './' and build.sourcemap: false.
- Do NOT allow clipped expanded prose, jerky height jumps, or horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Do NOT import demo chrome inside SpringFaqAccordion.tsx or the exported Copy TSX snippet.

---
— Prompt by VibeFather · https://vibefather.ai/t/spring-expandable-faq-accordion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
