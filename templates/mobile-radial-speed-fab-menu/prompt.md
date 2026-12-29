# Mobile Radial Speed FAB Menu

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure zero-chrome standalone Mobile Corner Quarter-Arc Speed-Dial FAB UI component for [BRAND] ('[BOARD_TITLE]', status '[ITEMS_META]') centered cleanly on a bright frosted-daylight studio canvas (#F5F7FA). Opens directly in its unmistakable expanded quarter-arc state where a tactile plus FAB rotates 45 degrees and fans 4 spring-staggered frosted quick actions ([PRIMARY_ACTION] / Voice / Note / Camera) along a smooth 90-degree arc with crisp floating labels, buoyant '[TOAST_PREFIX]' selection toast with Undo, and optional synthesized Web Audio spring pops — paired with ONE compact frosted-daylight Controls & Code pill strictly at fixed bottom-4 right-4 tagged with data-vf-stage-chrome.

- Audience: Mobile product designers, creative frontend engineers, and design-system builders crafting frosted-daylight glass micro-interactions and radial speed-dial menus in React and TypeScript.
- Goal: Deliver one singular, museum-grade frosted-daylight quarter-arc speed-dial FAB UI component at authentic mobile proportions with zero outer chrome, smooth trigonometric spring stagger physics, real action capture feedback, and copyable self-contained TSX/CSS snippets.
- Tone: Airy frosted daylight glass, tactile playful spring physics, crisp porcelain luminance, vibrant micro-accent tints, and joyful micro-interaction craft.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: motion (MIT), lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' } so static assets resolve cleanly on any subpath with zero source maps.
  - Import @fontsource/plus-jakarta-sans (400, 500, 600, 700) and @fontsource/jetbrains-mono (400, 500, 600) directly in src/main.tsx and map sans and mono in tailwind.config.ts.
  - Centralize all default variables ([BRAND], [BOARD_TITLE], [ITEMS_META], [PRIMARY_ACTION], [TOAST_PREFIX]), the 4 radial quick-action definitions (Scan, Voice, Note, Camera with distinct pastel-glass icon colors and realistic generated snippet templates), initial 3 daylight capture items (strictly relative age strings like '2m ago', '14m ago', '1h ago' — zero calendar dates/years), arc radius & spring presets, and clean copyable TSX & CSS snippets in src/content.ts.
  - Implement a zero-dependency Web Audio API playful spring-pop synthesizer in src/lib/fabAudio.ts that activates lazily after the first user gesture, honors mute state, and synthesizes a buoyant rising 4-note pentatonic glass bubble cascade when fanning open, a soft descending tuck sound on close, and a cheerful crisp chime when selecting an action.
  - Compute exact quarter-arc coordinates via clean trigonometry (`x = Math.cos(rad) * radius`, `y = Math.sin(rad) * radius`) across 4 evenly spaced angles (e.g. -95deg, -121deg, -148deg, -175deg for bottom-right anchor, and automatically mirrored cleanly for bottom-left anchor) so every 50px frosted action bubble and its floating pill label stays 100% inside the card bounds with zero overlap or edge clipping.
  - Guard all spring overshoot, subtle orbit dash transitions, and toast bounces cleanly under `@media (prefers-reduced-motion: reduce)`.

## Variables
- [BRAND] — Fictional quick-capture app brand (default: "PebblePad"). Friendly invented mobile utility brand displayed subtly in the preview card header.
- [BOARD_TITLE] — Capture workspace card heading (default: "Field Capture"). Short authentic title inside the frosted-daylight mobile card stage.
- [ITEMS_META] — Saved snippets count subtitle (default: "3 Saved Snippets · Synced"). Concise secondary status line under the card heading (updates dynamically when actions add items).
- [PRIMARY_ACTION] — First quick-action label on the arc (default: "Scan"). Label for the top-most radial quick-action bubble (paired with Voice, Note, Camera).
- [TOAST_PREFIX] — Selection toast prefix text (default: "Captured"). Crisp status prefix shown in the buoyant floating toast when any radial action is selected.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-radial-speed-fab-menu in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Porcelain Daylight Canvas `#F5F7FA` — Pure bright zero-chrome full-viewport studio canvas framing the standalone mobile component
- Frosted Cloud Card `#FFFFFF` — Elevated translucent daylight preview card surface (`bg-white/88 backdrop-blur-2xl`) and floating action labels
- Crisp Mist Hairline `#E2E8F0` — 1px architectural card borders, subtle snippet tile dividers, and frosted pill outlines
- Deep Slate Ink `#0F172A` — Primary card heading, floating radial action pill labels, and high-contrast WCAG AAA copy
- Cool Slate Secondary `#64748B` — Relative snippet ages ('2m ago'), card metadata, and subtle drawer hints
- Luminous Cobalt FAB `#4F46E5` — Primary rotating tactile plus/close FAB gradient core (`from-[#3B82F6] to-[#4F46E5]`) and focus rings
- Fresh Mint Scan `#10B981` — Scan action bubble icon accent and captured confirmation dot
- Playful Violet Voice `#8B5CF6` — Voice action bubble icon accent and mini SVG waveform indicator
- Sunlit Amber Note `#F59E0B` — Note action bubble icon accent and quick-note category pill
- Vibrant Coral Camera `#F43F5E` — Camera action bubble icon accent and playful photo shutter badge

### Typography
- Workspace heading, floating radial labels, snippet titles, buoyant action toast, and drawer controls: Plus Jakarta Sans (OFL), weights 400/500/600/700
- Relative snippet timestamps ('2m ago'), arc angle/radius telemetry in Controls, and TSX/CSS code viewer: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Optically centered pure bright zero-chrome studio stage (`min-h-[100dvh] w-full bg-[#F5F7FA] flex items-center justify-center p-4 py-8 overflow-x-hidden`) with zero outer navbar, hero headline, or visible footer. Standalone frosted-daylight mobile workspace card measures `w-[min(392px,calc(100vw-32px))] h-[584px] max-h-[82dvh] relative overflow-hidden` with 22px internal padding, 12px snippet card rhythm, a `60px` circular FAB anchored at `bottom-6 right-6`, and 4 radial `50px` frosted quick-action bubbles spaced gracefully at `132px` radius with zero overlap or viewport overflow at 390x844 mobile or 1440x900 desktop.
- Radius: 32px frosted daylight preview card (`rounded-[32px]`), 20px inner capture snippet tiles, full circle (`9999px`) primary FAB and 4 radial action orbs, full pill (`9999px`) floating labels, buoyant action toast, and bottom-right Controls/Code pill, and 18px upward popovers.
- Motion: Tapping the 60px cobalt FAB rotates its crisp Plus glyph 45 degrees (`rotate: 45`) over a bouncy spring (`stiffness: 420, damping: 24`) while smoothly fading in a luminous frosted-daylight scrim (`bg-[#F5F7FA]/58 backdrop-blur-[5px]`) and delicate dashed quarter-arc orbit guide.
- Motion: All 4 frosted quick-action bubbles ([PRIMARY_ACTION], Voice, Note, Camera) burst outward from the FAB origin along their trigonometric quarter-arc vectors with crisp 42ms stagger and playful overshoot spring physics (`stiffness: 380, damping: 22` in Playful Bounce mode, or `stiffness: 540, damping: 32` in Crisp Snappy mode).
- Motion: Each radial bubble's floating frosted pill label fades and slides 6px into crisp alignment cleanly beside its orb without colliding with adjacent labels or card borders.
- Motion: Selecting any radial action gives a tactile micro-pop, smoothly tucks all 4 bubbles back into the rotating FAB, prepends a realistic new entry into the live capture list with a fresh entrance transition, and floats a buoyant frosted confirmation toast with an interactive Undo trigger.
- Motion: All spring bounces, FAB rotations, scrim fades, and toast entrances honor `prefers-reduced-motion: reduce` with clean instant state transitions.
- Imagery: 100% pure code-drawn frosted-daylight glass geometry, bespoke [BRAND] playful rounded-pebble geometric SVG emblem, subtle dashed radial quarter-arc SVG orbit trace, minimalist inline voice-waveform SVG micro-graphic inside the voice snippet card, and crisp Lucide 1.85px stroke icons — zero external image URLs.

## Pages & Sections
### [BRAND] — Mobile Radial Speed FAB Menu (`index.html`)
1. **Zero-Chrome Frosted Daylight Studio Stage** — Pure bright porcelain daylight studio canvas (#F5F7FA) with an ultra-subtle sunlit sky-and-lilac ambient gradient strictly behind the centered card, presenting ONLY the standalone frosted-daylight capture card with its expanded corner quarter-arc speed-dial FAB and ONE compact detached Controls/Code pill at fixed bottom-4 right-4. Strictly NO outer navbar, NO page headline, NO explanatory copy, NO fake phone bezel/notch/status bar, and NO visible footer outside the Controls drawer.
   Layout: min-h-[100dvh] w-full overflow-x-hidden bg-[#F5F7FA] flex items-center justify-center p-4 py-8 relative.
   Motion: Quiet airy daylight backdrop letting the luminous cobalt FAB and frosted glass orbs pop effortlessly.
2. **Standalone Frosted Capture Card & Quarter-Arc Speed-Dial FAB** — A luminous frosted-daylight mobile card container (`w-[min(392px,calc(100vw-32px))] h-[584px] max-h-[82dvh] rounded-[32px] bg-white/88 backdrop-blur-2xl border border-[#E2E8F0] relative overflow-hidden`) structured cleanly into three integrated layers:
1. **Minimalist Daylight Capture Canvas**: Compact header displaying [BRAND]'s playful pebble SVG emblem, `[BOARD_TITLE]` (`Field Capture`), dynamic `[ITEMS_META]` counter, and a crisp status chip (`Quick Add`). Beneath sits a clean vertical stack of 3 realistic daylight capture snippet cards (1. `Studio Receipt · Paper Scan` with Mint tag & `2m ago`; 2. `Corridor Idea · Voice Note` with Violet tag, mini SVG waveform & `14m ago`; 3. `Palette Ratios · Quick Note` with Amber tag & `1h ago` — strictly zero calendar dates/years). New items added via the radial FAB appear cleanly at the top.
2. **Expanded Corner Quarter-Arc Speed-Dial FAB (Open by Default)**: Anchored cleanly at `bottom-6 right-6` (or `bottom-6 left-6` when mirrored via Controls). Opens active on first paint so visitors immediately see the fanned-out frosted glass arc over the translucent blurred backdrop scrim (`bg-[#F5F7FA]/55 backdrop-blur-[5px]`) and subtle dashed SVG orbit guide:
   - **Primary Tactile FAB (`60px`)**: Luminous cobalt-indigo circle (`bg-gradient-to-br from-[#3B82F6] to-[#4F46E5]`) with top specular rim; crisp `Plus` icon rotates smoothly `45deg` into a close `×` when open and toggles open/closed on click or `Escape`.
   - **4 Spring-Staggered Frosted Quick-Action Bubbles**: Fanned evenly along a smooth quarter-arc (`132px` default radius, zero edge clipping or label collision):
     - **[PRIMARY_ACTION]** (`ScanLine`, Fresh Mint `#10B981` tint) + crisp floating frosted pill label
     - **Voice** (`Mic`, Playful Violet `#8B5CF6` tint) + crisp floating frosted pill label
     - **Note** (`FilePenLine`, Sunlit Amber `#F59E0B` tint) + crisp floating frosted pill label
     - **Camera** (`Camera`, Vibrant Coral `#F43F5E` tint) + crisp floating frosted pill label
   Every bubble has >=48px touch diameter, soft frosted depth (`bg-white/92 backdrop-blur-xl border border-white shadow-[0_12px_28px_-8px_rgba(15,23,42,0.16)]`), hover elevation, and keyboard focus support.
3. **Buoyant Selected-Action Toast**: Tapping any of the 4 radial actions folds the arc smoothly, inserts a matching real snippet into the list, and floats a crisp white-glass confirmation pill near the top center of the card (e.g. `[TOAST_PREFIX] · Voice memo ready` with a subtle colored accent dot and interactive `Undo` button that removes the just-added entry cleanly).
   Layout: w-[min(392px,calc(100vw-32px))] h-[584px] max-h-[82dvh] rounded-[32px] bg-white/88 backdrop-blur-2xl border border-[#E2E8F0] shadow-[0_30px_76px_-26px_rgba(15,23,42,0.14),inset_0_1px_0_rgba(255,255,255,0.95)] p-5 flex flex-col relative overflow-hidden.
   Motion: 45-deg spring FAB rotation, 42ms staggered trigonometric quarter-arc radial fan with overshoot bounce, frosted scrim blur fade, and buoyant toast pop-in.
3. **Floating Corner Controls & Code Chrome** — ONE compact detached frosted-daylight floating pill fixed strictly at `bottom-4 right-4 z-50` (`bg-white/88 backdrop-blur-xl border border-[#CBD5E1]/90 text-[#0F172A] shadow-[0_12px_32px_-10px_rgba(15,23,42,0.16)]`) with the mandatory HTML attribute `data-vf-stage-chrome` on its outer wrapper AND open popovers so Smart Camera captures auto-hide all chrome and crop cleanly to the bright standalone component. Contains three crisp buttons: (1) Web Audio pop sound mute/unmute icon button; (2) `Controls` upward popover with Arc State toggle (`Expanded` / `Collapsed`), Corner Anchor switch (`Bottom-Right` / `Bottom-Left`), Arc Radius presets (`Compact` / `Balanced` / `Wide`), Spring Feel (`Playful` / `Snappy`), Floating Labels toggle (`Always` / `Hover`), `Reset`, and the single subtle muted `[CREDIT]` link (`"Template by VibeFather"` -> `https://vibefather.ai/t/mobile-radial-speed-fab-menu`) tucked strictly inside the bottom of the Controls drawer; and (3) `Code` upward popover with clean tabbed `TSX` and `CSS` source snippets for `RadialSpeedFabMenu` and a one-click `Copy` confirmation button.
   Layout: fixed bottom-4 right-4 z-50 flex flex-col items-end gap-2 with data-vf-stage-chrome. Popovers constrain to min(340px, calc(100vw - 32px)) for Controls and min(440px, calc(100vw - 32px)) for Code, max-h-[72dvh] overflow-y-auto, strict 0px horizontal overflow at 390x844 mobile.
   Motion: 160ms upward fade/scale pop-in anchored at bottom-right, dismissing via Escape or outside click.

## Assets
- font: Self-host Plus Jakarta Sans via @fontsource/plus-jakarta-sans (OFL-1.1) imported in src/main.tsx.
- font: Self-host JetBrains Mono via @fontsource/jetbrains-mono (OFL-1.1) imported in src/main.tsx.
- icon: Use lucide-react (ISC) for crisp 1.85px stroke icons (Plus, ScanLine, Mic, FilePenLine, Camera, Undo2, Sparkles, SlidersHorizontal, Code2, Volume2, VolumeX, Copy, Check, RotateCcw, X) alongside hand-coded SVG pebble logo, dashed quarter-arc orbit guide, and mini voice waveform.

## Don'ts
- Do NOT render any outer page navbar, hero heading, explanatory paragraph, marketing cards, or visible footer outside the standalone frosted-daylight card on the #F5F7FA canvas.
- Do NOT omit the data-vf-stage-chrome attribute on the fixed bottom-4 right-4 Controls/Code pill wrapper and its open drawers, and keep [CREDIT] ('Template by VibeFather') tucked strictly inside the bottom of the Controls drawer.
- Do NOT draw a commercial smartphone bezel, notch, Dynamic Island, or OS status bar around the component.
- Do NOT allow any of the 4 radial action bubbles or their floating pill labels to overlap each other or clip outside the card bounds on either 390x844 mobile or 1440x900 desktop.
- Do NOT use test-harness copy (e.g. 'FAB Demo', 'Action 1', 'Sample Item'); keep every label authentic to a real frosted-daylight quick-capture utility.
- Do NOT use any real OS, camera, scanner, or note app brand names anywhere in copy, code, or comments.
- Do NOT display any calendar years (e.g. 2024, 2025, 2026, 2027) or full calendar dates anywhere on screen — use only short relative ages like '2m ago', '14m ago', '1h ago'.
- Do NOT make external network requests, CDN font loads, or remote image/audio fetches; synthesize all playful spring pops purely via Web Audio API after user gesture and do not emit source maps in dist/.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-radial-speed-fab-menu · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
