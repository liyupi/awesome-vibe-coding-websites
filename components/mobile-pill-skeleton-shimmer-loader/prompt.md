# Mobile Pill Skeleton Shimmer Loader

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A standalone, zero-chrome mobile high-craft shimmer skeleton loader with smooth content crossfade for [BRAND], centered on a clean frosted-daylight (#F5F7FA) studio canvas. Displays a sleek mobile feed card and companion activity row seamlessly toggling or auto-cycling between silky diagonal light-sweep shimmer skeletons and populated crisp UI content with staggered opacity-blur reveal, inline Skeleton / Auto / Content toggle & Reload trigger, optional Web Audio glass chime, and compact fixed bottom-4 right-4 Controls & Code pill featuring Reload Demo and Speed controls.

- Audience: Frontend engineers, design-system teams, and mobile product designers crafting zero-CLS shimmer skeleton placeholders and tactile content reveal transitions.
- Goal: Present one singular, museum-grade reusable mobile shimmer-to-content card component centered with balanced breathing room and strict zero layout shift across 1440x900 desktop and 390x844 mobile.
- Tone: Calm workspace clarity, frosted daylight precision, airy minimalism, and silky optical motion.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: motion (MIT), lucide-react (ISC), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource-variable/inter (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' }.
  - Import @fontsource-variable/plus-jakarta-sans, @fontsource-variable/inter, and @fontsource-variable/jetbrains-mono directly in src/main.tsx.
  - Centralize configurable defaults ([BRAND], [CATEGORY_LABEL], [CARD_HEADLINE], [AUTHOR_NAME], [COMPANION_TITLE]), feed copy, speed presets (0.6x / 1.0x / 1.6x), shimmer styles, stage themes, and copyable TSX/CSS snippets inside src/content.ts.
  - Define the silky diagonal 28-degree pearl-glass light-sweep shimmer keyframes and reduced-motion fallbacks cleanly inside src/index.css.
  - Isolate pure Web Audio API soft tactile click and subtle frosted-glass reveal chime synthesis inside src/lib/sound.ts, initialized strictly after the first user gesture and silent when muted.
  - Build the pixel-matched skeleton-to-content crossfade slots in src/components/ShimmerFeedCard.tsx and the floating bottom-right Controls & Code pill (with Reload Demo & Speed controls) in src/components/StageControls.tsx.

## Variables
- [BRAND] — Fictional workspace or app name (default: "Looma Notes"). Invented calm-workspace app name displayed subtly in the feed card header.
- [CATEGORY_LABEL] — Feed category badge text (default: "Design System"). Concise 1–2 word pill label inside the populated hero feed card.
- [CARD_HEADLINE] — Populated feed card headline (default: "Optical Grid Tokens v4"). Crisp 3–5 word title revealed smoothly after the shimmer sweep completes.
- [AUTHOR_NAME] — Invented author name (default: "Elena Lindholm"). Fictional author name shown next to the geometric avatar badge in the populated card.
- [COMPANION_TITLE] — Secondary companion feed row title (default: "Component Audit Ready"). Short title for the secondary compact pill row that crossfades right after the main card.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-pill-skeleton-shimmer-loader in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Daylight Mist `#F5F7FA` — Pure zero-chrome studio canvas backdrop with airy calm neutrality
- Porcelain Glass `#FFFFFF` — Primary elevated mobile feed card and companion activity row surface
- Cool Bone Track `#E8EDF4` — Base pill skeleton fill tone calibrated for crisp daytime legibility without harsh grey weight
- Pearl Sweep Sheen `#F9FBFF` — Silky diagonal light-sweep shimmer specular band gliding across bone pills
- Hairline Frost `#E2E8F0` — 1px architectural card borders, segmented pill container strokes, and subtle dividers
- Deep Slate Ink `#0F172A` — High-contrast populated headline, active toggle label, and crisp primary icons
- Cobalt Focus `#2563EB` — Calm workspace primary accent for category pill, vector banner highlight, active progress beam, and interactive bookmark state
- Mint Verified `#10B981` — Ready-state live status indicator dot and companion audit check badge
- Muted Slate `#64748B` — Secondary excerpt text, author role metadata, and inactive toggle labels

### Typography
- Card headline, workspace micro-title & segmented toggle: Plus Jakarta Sans Variable (OFL), weights 500/600/700
- Feed excerpt, author name, companion copy & drawer controls: Inter Variable (OFL), weights 400/500/600
- Speed readouts, token counts, phase labels & code snippets: JetBrains Mono Variable (OFL), weights 400/500/600

### Layout & motion
- Spacing: Full-viewport centered zero-chrome studio stage (min-h-[100dvh] w-full flex items-center justify-center px-4 py-6 on 390px mobile, p-8 on 1440px desktop) with strict 0px horizontal overflow. Standalone component stack width w-full max-w-[396px] with compact vertical height (~540px–590px total) so the entire feed card + companion activity row stays centered with generous breathing room and zero clipping on both 1440x900 desktop and 390x844 mobile.
- Radius: Outer feed card chassis 24px (rounded-[24px]), companion activity pill card 20px (rounded-[20px]), vector cover tile 16px (rounded-[16px]), skeleton pill bars & category badges full pill (9999px), segmented mode control 12px (rounded-[12px]), corner Controls/Code pill full pill (9999px).
- Motion: Silky diagonal light-sweep shimmer animates a tilted 28-degree multi-stop translucent pearl gradient (#E8EDF4 -> #F9FBFF -> #E8EDF4) smoothly across every pill bone in phase-locked synchronization using GPU-accelerated transform translateX so all bones share one cohesive traveling beam of light
- Motion: Auto-Cycle default mode opens smoothly on a live shimmer sweep (~0.95s) before crossfading seamlessly into populated UI content via a 6-stage staggered opacity-blur reveal (opacity 0 -> 1, filter blur(6px) -> blur(0px), translateY 4px -> 0px with 55ms slot stagger across author bar, vector banner, headline, excerpt lines, footer chips, and companion row), holds populated content cleanly for 3.2s, and loops smoothly with a subtle hairline phase bar
- Motion: Every skeleton slot and populated slot occupies the exact same CSS grid cell (col-start-1 row-start-1) so transitioning between Shimmer and Content produces strictly 0px layout shift (CLS = 0)
- Motion: Segmented toggle inside the card header ('Skeleton' / 'Auto' / 'Content') uses a shared-layout Motion spring indicator (stiffness 520, damping 36) and clicking the inline Reload button spins its refresh icon 360deg while triggering an immediate fresh shimmer-to-reveal crossfade
- Motion: All shimmer sweeps, blur crossfades, and icon spins respect prefers-reduced-motion by using subtle static opacity breathing and crisp 120ms crossfades with zero blur filter thrash or translate movement
- Imagery: 100% pure code-drawn frosted-daylight UI surfaces, GPU-accelerated CSS diagonal shimmer pills, and a bespoke procedural inline SVG editorial geometric art banner inside the populated feed card (soft layered translucent cobalt/sky optical grids, concentric lens rings, and precision coordinate ticks). Zero raster photos or external URLs.

## Pages & Sections
### [BRAND] — Mobile Pill Skeleton Shimmer Loader (`index.html`)
1. **Zero-Chrome Frosted Daylight Studio Stage** — Pure uniform frosted daylight (#F5F7FA) studio canvas with a barely perceptible cool-sky ambient radial highlight behind the centered feed stack. Zero outer page title, zero navbar, zero marketing paragraphs, zero fake smartphone bezel or status bar, and zero page footer.
   Layout: Full-viewport centered flex canvas (`min-h-[100dvh] w-full flex items-center justify-center overflow-x-hidden px-4 py-6 sm:p-8`) displaying ONLY the standalone centered Mobile Pill Skeleton Shimmer Loader component (`w-full max-w-[396px]`, 0px horizontal overflow at 390x844 and 1440x900).
   Motion: Smooth 220ms stage background transition when switching canvas themes inside the Controls drawer.
2. **Inline Feed Micro-Header & Mode Switcher** — Compact top control bar nested cleanly above the primary feed card inside the centered `max-w-[396px]` component cluster. Displays the subtle [BRAND] ('Looma Notes') workspace status badge with a live pulsing dot (`Syncing...` in slate-cobalt during shimmer, `Synced` in Mint Verified `#10B981` when populated), a crisp 3-way segmented pill control (`Skeleton` / `Auto` / `Content`) with spring-gliding active white pill, and a tactile circular `Reload` button (44x44px touch target) that immediately replays the shimmer-to-content crossfade on tap.
   Layout: Horizontal flex row (`items-center justify-between gap-2 mb-3`) directly above the primary card inside the `max-w-[396px]` container, staying compact on 390px mobile without wrapping.
   Motion: Shared-layout spring pill glide on mode switch, 360-degree spring rotation on Reload tap, and optional subtle Web Audio glass click.
3. **Primary Shimmer-to-Content Feed Card & Companion Pill Row** — Two stacked frosted-daylight `#FFFFFF` cards with crisp `1px` `#E2E8F0` borders and soft daylight shadow, each built with strict zero-CLS CSS grid overlay (`col-start-1 row-start-1`) so every bone skeleton aligns pixel-for-pixel with its populated UI counterpart. Primary Card contains 5 choreographed stagger slots: (1) Author header row — 36px circular avatar bone vs. crisp monogram avatar badge + [AUTHOR_NAME] ('Elena Lindholm') + role tag ('Design Lead') + right-aligned [CATEGORY_LABEL] ('Design System') soft cobalt pill. (2) 16:8 visual cover frame — rounded-2xl diagonal shimmer bone vs. bespoke procedural geometric optical-grid SVG artwork in layered frosted sky & cobalt tones with crisp vector lens rings and tiny `v4.2` spec tag. (3) Headline bar — wide rounded-full bone vs. bold [CARD_HEADLINE] ('Optical Grid Tokens v4'). (4) Two-line excerpt — staggered 100% + 76% rounded-full bones vs. crisp two-line summary ('Calibrated spacing rhythm, glass depth elevation, and optical type balance for responsive mobile surfaces.'). (5) Interactive footer chip row — 3 pill bones vs. clickable Heart/Upvote pill (`48`, increments live with pop), Read-time chip (`4 min read`), and interactive Bookmark pill button (toggles active cobalt fill). Beneath the primary card sits the Companion Activity Pill Card (`rounded-[20px]`, 6th stagger slot): circular icon bone + two slim text bones + right pill bone smoothly crossfading into a Mint Verified check badge, [COMPANION_TITLE] ('Component Audit Ready'), subtle detail (`12 tokens verified`), and crisp chevron. Along the bottom edge of the primary card runs a whisper-thin 2px phase indicator line tracking Auto-Cycle progress smoothly.
   Layout: Vertical flex stack (`gap-3 w-full`) inside the centered `max-w-[396px]` component container; strict pixel-matched skeleton and content heights ensuring 0px vertical jump during crossfade.
   Motion: Phase-locked diagonal 28-degree pearl-glass shimmer sweep during loading; choreographed 6-slot staggered opacity (0 -> 1) + blur(6px -> 0px) + y(4px -> 0px) reveal on crossfade; subtle reverse fade back to shimmer on Reload or Auto-Cycle loop.
4. **Floating Corner Controls & Code Chrome** — Single compact dual-action floating pill (`Controls` and `Code`) pinned strictly at `fixed bottom-4 right-4 z-50` with the mandatory HTML attribute `data-vf-stage-chrome` on its outer wrapper and open drawers so thumbnail and preview captures automatically hide it while live visitors have full interactive access. Controls drawer offers: prominent `Reload Demo` trigger button, `Speed` segmented control (`0.6x Slow` / `1.0x Normal` / `1.6x Snappy`) scaling both shimmer sweep speed and stagger reveal timing live, `Shimmer Style` toggle (`Diagonal Sweep` / `Soft Pulse`), `Stage Surface` preset (`Daylight Mist #F5F7FA` / `Pure Porcelain #FFFFFF` / `Slate Dusk #0F172A`), `Tactile Audio` (`On` / `Muted`), Reset button, and the subtle [CREDIT] link (`Template by VibeFather` -> `https://vibefather.ai/t/mobile-pill-skeleton-shimmer-loader`) tucked strictly inside the Controls drawer footer. Code drawer offers clean tabbed `TSX` and `CSS` snippets synchronized with the active speed and shimmer style with one-click Copy.
   Layout: Outer wrapper strictly `fixed bottom-4 right-4 z-50` with `data-vf-stage-chrome`; upward-opening frosted popover drawers (`w-[320px]` for Controls, `w-[450px]` for Code, `max-w-[calc(100vw-32px)]`) with Escape and outside-click dismiss.
   Motion: 180ms spring popover expansion anchored at bottom-right.

## Assets
- icon: Lucide React (ISC license) icons for reload arrow, bookmark, heart, check badge, chevron, sound toggle, sliders, code, copy, and close controls.
- font: Self-hosted via @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource-variable/inter (OFL-1.1), and @fontsource-variable/jetbrains-mono (OFL-1.1) bundled directly into dist/.

## Don'ts
- Do NOT add any outer page title, navbar, hero description, marketing paragraphs, or page footer outside the centered standalone shimmer feed card component.
- Do NOT omit the data-vf-stage-chrome attribute on the fixed bottom-4 right-4 Controls/Code pill wrapper and its open drawers.
- Do NOT place any VibeFather branding or credit on the #F5F7FA studio canvas; place the optional [CREDIT] link strictly inside the Controls drawer footer.
- Do NOT draw a fake smartphone hardware frame, bezel, notch, Dynamic Island, or mobile OS status bar around the component.
- Do NOT allow any vertical layout jump (CLS) when transitioning between shimmer skeletons and populated UI content.
- Do NOT mention any real social apps, workspace SaaS products, news outlets, or competitor names anywhere in copy, comments, or code.
- Do NOT display any calendar dates, years, or clock timestamps anywhere on the card or UI.
- Do NOT load external fonts, images, CDN scripts, remote audio files, or backend APIs — bundle fonts via Fontsource, draw the cover art inline in SVG, and synthesize optional audio locally with Web Audio API.
- Do NOT emit source maps (`build.sourcemap: false`) and ensure strict 0px horizontal overflow at 390x844 mobile and 1440x900 desktop.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-pill-skeleton-shimmer-loader · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
