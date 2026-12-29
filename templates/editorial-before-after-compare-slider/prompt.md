# Editorial Before-After Compare Slider

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform pure warm gallery alabaster solid canvas (#F4F2EC) with zero permanent headers, navbars, marketing paragraphs, sidebars, or footers. Presents a museum-grade framed 16:10 interactive before/after split comparison component housing 3 richly crafted, pixel-aligned bespoke SVG/HTML5 Canvas artwork pairs selectable via a restrained archival plate bar: (1) '[PAIR_ONE_TITLE]' (default active on load — crisp orthographic architectural drafting wireframe on slate blueprint vs sun-washed travertine courtyard pavilion with reflection pool); (2) '[PAIR_TWO_TITLE]' (flat desaturated cinema log-curve coastal beacon seascape vs warm golden-hour amber-ochre & deep cerulean film grade with fine procedural grain); and (3) '[PAIR_THREE_TITLE]' (bright midday alpine cedar-and-glass ridge house vs serene blue-hour indigo twilight elevation with glowing tungsten interiors). Features a silky 60fps spring-damped draggable hairline divider with frosted glass grip knob (starting at [INITIAL_SPLIT]%), live complementary percentage readout pills, pointer drag + click-to-jump + keyboard Left/Right arrow fine scrubbing, subtle gesture-gated Web Audio vernier tick sound, and a bottom-right floating Controls/Code/Mute pill tagged with data-vf-stage-chrome.

- Audience: Design engineers, creative directors, architects, photographers, and product teams showcasing visual transformations, color grading, rendering pipelines, or redesigns.
- Goal: Spotlight one museum-grade warm-alabaster editorial before/after comparison frame at realistic reusable UI dimensions, delivering gallery-caliber procedural artwork pairs, silky spring-damped scrubbing physics, keyboard precision, and copyable TSX code.
- Tone: Warm gallery editorial luxury — serene, architectural, tactile, and meticulously balanced.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: react (MIT), react-dom (MIT), lucide-react (ISC), tailwindcss (MIT), @tailwindcss/vite (MIT), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false, minify: 'esbuild' }.
  - Import self-hosted @fontsource/cormorant-garamond (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx with zero external CDN links.
  - Organize cleanly across modular files: src/content.ts, src/types/compare.ts, src/lib/compareAudio.ts, src/lib/codeExport.ts, src/hooks/useReducedMotion.ts, src/components/CompareArtworks.tsx, src/components/EditorialCompareSlider.tsx, src/components/StageCornerChrome.tsx, src/components/ControlsPopover.tsx, src/components/CodeDrawer.tsx, src/App.tsx, src/main.tsx, and src/index.css.
  - Pin the outer bottom-right floating corner chrome container (holding Sound mute toggle, Controls button/popover, and Code drawer trigger/slide-over) at fixed bottom-4 right-4 (16px inset) and ALWAYS add the exact HTML attribute data-vf-stage-chrome on that outer fixed wrapper so automated card thumbnails and hover videos cleanly hide corner chrome while keeping it 100% interactive in the live demo.
  - Craft all 3 bespoke artwork pairs in src/components/CompareArtworks.tsx as rich, museum-grade, pixel-exact aligned vector SVG / HiDPI Canvas compositions sharing identical architectural silhouettes, horizon lines, and spatial coordinates between Before and After layers so scrubbing creates a dramatic, crisp optical transformation: Pair 1 ('[PAIR_ONE_TITLE]'): orthographic blueprint CAD wireframe grid + construction arcs & elevation geometry on deep slate vs sun-washed travertine architectural pavilion with colonnade, cast afternoon shadows, sunlit cypresses, and shimmering reflection pool; Pair 2 ('[PAIR_TWO_TITLE]'): low-contrast desaturated flat log-curve coastal stone beacon, cliffs, and calm bay vs rich warm golden-hour amber-ochre and deep Prussian cerulean cinema film grade with subtle procedural film grain; Pair 3 ('[PAIR_THREE_TITLE]'): crisp midday alpine cedar-and-glass ridge house against clear azure sky vs luminous blue-hour indigo twilight elevation with warm tungsten window light glowing across the terrace and delicate starlight.
  - Implement silky 60fps spring-damped split physics in src/components/EditorialCompareSlider.tsx using requestAnimationFrame critically-damped interpolation (starting at [INITIAL_SPLIT]% = 48%): support pointer capture drag on both the frosted glass grip knob and anywhere on the 16:10 canvas, click-to-jump with spring glide, touch scrubbing without vertical scroll interference (touch-none on the split viewport), and full accessible keyboard scrubbing on the role='slider' handle (ArrowLeft/ArrowRight 1% step, Shift+Arrow 5% step, Home 5%, End 95%, Space automated gentle sweep); clip the Before plate cleanly with CSS clip-path: inset(0 calc(100% - X%) 0 0) for crisp GPU performance.
  - Render translucent frosted editorial readout pills in the upper-left and upper-right corners of the 16:10 viewport showing live complementary split percentages that always sum strictly to 100% (e.g. 'WIREFRAME · 48%' and 'RENDERED · 52%'), fading gently when the divider passes within 16% of either edge so pills never overlap the hairline.
  - Synthesize subtle procedural Web Audio vernier ticks in src/lib/compareAudio.ts (zero external audio files, initialized strictly inside direct user pointer/keyboard gestures): whisper-soft crisp mechanical vernier tick each time the scrubbed split crosses a 5% detent (with a slightly warmer precision detent at exact 50% center) plus a soft archival click when switching artwork plates, honoring the mute toggle inside data-vf-stage-chrome.
  - Keep src/components/EditorialCompareSlider.tsx, CompareArtworks.tsx, and compareAudio.ts cleanly decoupled from StageCornerChrome so the Code drawer exports a clean, self-contained, zero-CDN shadcn/Tailwind + React TypeScript snippet (EditorialCompareSlider.tsx) with 1-click Copy TSX.

## Variables
- [BRAND] — Fictional editorial studio name for document title and exported TSX comments (default: "Atelier Solis"). Short invented architecture or photography studio name (not rendered as a navbar).
- [PAIR_ONE_TITLE] — Title of the first bespoke artwork comparison pair (default: "Wireframe Grid vs Rendered Pavilion"). Concise before-vs-after pair label shown in the archival caption.
- [PAIR_TWO_TITLE] — Title of the second bespoke artwork comparison pair (default: "Log Flat vs Warm Film Grade"). Concise before-vs-after pair label for the color-grade showcase.
- [PAIR_THREE_TITLE] — Title of the third bespoke artwork comparison pair (default: "Daylight vs Twilight Elevation"). Concise before-vs-after pair label for the architectural lighting shift.
- [INITIAL_SPLIT] — Initial divider split percentage on load (15 to 85) (default: "48"). Slightly asymmetric default split for poised gallery composition.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/editorial-before-after-compare-slider in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Warm Gallery Alabaster `#F4F2EC` — Full-bleed 100dvh uniform solid studio backdrop canvas with zero gradients or textures
- Archival Rag Mat Ivory `#FAF9F5` — Museum-grade comparison frame card mount, archival switcher bar, and corner chrome surface
- Travertine Hairline Border `#E1DCD0` — Crisp 1px editorial gallery frame border, plate tab dividers, and chrome hairline
- Espresso Ink Primary `#1C1917` — Editorial serif plate title, active switcher tab ink, and primary readout numerals
- Warm Limestone Muted `#78716C` — Secondary plate numbering, keyboard scrub hint, and inactive switcher tab copy
- Blueprint Drafting Slate `#16202E` — Before-layer orthographic CAD drafting background for the Wireframe Grid plate
- Sunlit Travertine Ochre `#C89B63` — Warm Mediterranean stone, golden-hour film highlight, and luxury brass editorial accent
- Cypress Terrace Terracotta `#B86B4B` — Warm terracotta architectural warmth and cinematic shadow-to-highlight bridge
- Twilight Indigo Horizon `#1E2B48` — Blue-hour twilight elevation sky and deep cerulean film-grade ocean shadow
- Specular Glass Frost `#FFFFFF` — 1.5px pure white hairline divider, frosted glass circular grip knob rim, and translucent corner pills

### Typography
- Archival plate title & editorial caption header: Cormorant Garamond (OFL), weights 500/600/700
- Artwork pair switcher tabs, readout labels & Controls popover: Inter (OFL), weights 400/500/600
- Live split percentages, plate index codes, keyboard hints & TSX code: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Full-viewport 100dvh centered flexbox studio stage positioning ONE museum-framed 16:10 editorial before/after comparison component dead-center on uniform #F4F2EC with generous warm gallery alabaster whitespace on all sides. At 1440x900 desktop, the centered archival frame occupies realistic reusable gallery-UI proportions: width 740px (max-w-[740px]), 14px gallery mat padding framing a crisp 712x445px 16:10 split viewport, plus a refined 54px archival plate switcher strip beneath (total component height ~536px), ensuring effortless full-frame visibility with abundant gallery breathing room. At 390x844 mobile, the framed component scales cleanly within calc(100vw - 24px), preserving the exact 16:10 frame aspect ratio, >=44px touch-friendly frosted grip knob, cleanly wrapped 3-plate switcher pills, and strictly 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Radius: 22px museum archival outer mat frame, 14px recessed 16:10 artwork viewport, 9999px frosted optical-glass grip knob, live percentage readout pills, and artwork pair switcher pills, 9999px bottom-right corner chrome pill, 16px Controls popover, 14px left radius on Code drawer.
- Motion: Spring-damped 60fps hairline divider glide: dragging the frosted glass grip knob, clicking anywhere on the frame, or stepping with Left/Right arrow keys glides the hairline and Before/After clip mask with silky critically-damped inertia.
- Motion: Tactile frosted glass grip detent: hovering or grabbing the circular optical-glass knob expands it gently (1.0 -> 1.08x) with heightened rim glow and subtle chevron parting.
- Motion: Collision-aware corner readout pills: upper-left and upper-right translucent percentage pills update live in lockstep (always summing to 100%) and softly fade if the divider sweeps close to either edge.
- Motion: Graceful plate crossfade: switching between Wireframe Grid vs Rendered Pavilion, Log Flat vs Warm Film Grade, and Daylight vs Twilight Elevation crossfades the bespoke artwork plates smoothly over 260ms while preserving the active divider angle.
- Motion: User-gesture Web Audio vernier ticks: subtle mechanical detent micro-ticks sound across 5% scrub intervals with a delicate precision accent at exact 50% center, honoring mute and prefers-reduced-motion.
- Imagery: 3 completely original, museum-grade, pixel-aligned bespoke inline SVG / HiDPI Canvas artwork pairs in src/components/CompareArtworks.tsx (Wireframe Grid vs Rendered Pavilion, Log Flat vs Warm Film Grade, Daylight vs Twilight Elevation) plus Lucide minimal UI icons (zero external stock photos, zero third-party logos, zero external network assets).

## Pages & Sections
### [BRAND] — Editorial Before-After Compare Slider (`index.html`)
1. **Pure Warm Alabaster Studio Stage** — Full-viewport uniform warm gallery alabaster solid studio canvas (#F4F2EC) with zero top navbar, zero hero title or marketing copy, zero sidebars, and zero page footer. Centers ONE museum-framed 16:10 editorial before/after comparison component in the optical middle of the gallery canvas.
   Layout: min-h-[100dvh] w-full bg-[#F4F2EC] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.
   Motion: Static uniform pure solid #F4F2EC gallery backdrop with zero competing textures or gradients.
2. **16:10 Museum Split Viewport & Frosted Hairline Divider** — Refined 16:10 framed split comparison viewport nestled inside an archival warm-ivory gallery mount (#FAF9F5, 1px #E1DCD0 hairline border, soft museum shadow). Renders pixel-aligned Before and After plates of the active artwork pair ('[PAIR_ONE_TITLE]' active on load, switchable to '[PAIR_TWO_TITLE]' and '[PAIR_THREE_TITLE]') separated by a razor-crisp 1.5px pure white hairline divider starting at [INITIAL_SPLIT]% (48%) and centered with a 44px frosted optical-glass circular grip knob bearing delicate left/right chevron marks. Upper-left and upper-right frosted editorial pills display live complementary labels and percentages (e.g. 'WIREFRAME · 48%' and 'RENDERED · 52%'). Supports pointer drag, click-anywhere spring jump, touch scrub, and keyboard Left/Right fine scrubbing (1% step, Shift+Arrow 5%, Space gentle auto-sweep).
   Layout: Outer mount: w-full max-w-[740px] rounded-[22px] border border-[#E1DCD0] bg-[#FAF9F5] p-2.5 sm:p-3.5 shadow-[0_24px_60px_-20px_rgba(28,25,23,0.12),0_4px_14px_rgba(28,25,23,0.04)]. Inner viewport: relative aspect-[16/10] w-full rounded-[14px] overflow-hidden select-none touch-none bg-[#16202E].
   Motion: 60fps critically-damped spring interpolation on drag, jump, and arrow scrubbing; tactile 1.08x frosted knob hover/grab feedback; collision-aware readout pill fade.
3. **Archival Artwork Pair Switcher Bar** — Restrained gallery caption and plate switcher directly below the 16:10 viewport inside the archival mount. Left side displays the active plate index and full Cormorant Garamond editorial title ('01 · Wireframe Grid vs Rendered Pavilion') alongside three clean interactive pill selectors ('Pavilion Wireframe', 'Warm Film Grade', 'Twilight Elevation') that switch seamlessly between all 3 bespoke artwork pairs. Right side displays a crisp monospace split telemetry readout ('48% / 52%') with subtle '← / →' keyboard scrub hint.
   Layout: Mt-3 px-1 flex flex-col sm:flex-row sm:items-center justify-between gap-2.5.
   Motion: Smooth 220ms active plate pill transition, 260ms artwork plate crossfade, and subtle archival click sound.
4. **Corner Stage Chrome Pill (data-vf-stage-chrome)** — Pinned strictly to the outer bottom-right corner inside an outer fixed wrapper carrying the exact HTML attribute data-vf-stage-chrome. Renders ONE minimal warm-alabaster capsule pill (height 38px, 1px #E1DCD0 border, bg-[#FAF9F5]/95 backdrop-blur-md) containing three triggers separated by 1px dividers: (1) Sound mute/unmute icon button (Volume2/VolumeX synced to Web Audio vernier ticks); (2) 'Controls' button (SlidersHorizontal icon); and (3) 'Code' button (Code2 icon). Collapsed by default on load and automatically hidden in card thumbnails and hover preview videos via data-vf-stage-chrome.
   Layout: Outer wrapper carries data-vf-stage-chrome and pins fixed bottom-4 right-4 z-30.
   Motion: Crisp 140ms hover wash and press scale detent.
5. **Floating Controls Popover & Copyable TSX Code Drawer** — Both panels live inside the data-vf-stage-chrome wrapper and stay collapsed on initial load. Clicking 'Controls' opens a crisp warm-ivory popover above the corner pill offering: (1) Spring Damping feel ('Silky', 'Snappy', 'Direct'); (2) Percentage Pills visibility toggle ('Shown' / 'Hidden'); (3) Stage Canvas swatch ('Alabaster #F4F2EC', 'Warm Linen #EAE5DA', 'Gallery Dark #121210'); and (4) Quick Actions ('Auto Sweep' playing one graceful pendulum comparison sweep across the frame, and 'Reset 50%' centering the hairline smoothly). Clicking 'Code' opens a sleek right slide-over drawer displaying the clean, decoupled, self-contained, zero-CDN shadcn/Tailwind + React TypeScript snippet (EditorialCompareSlider.tsx) reflecting the active damping and pill settings, with a 1-click 'Copy TSX' button and instant 'Copied TSX' confirmation.
   Layout: Controls popover: fixed bottom-[64px] right-4 z-40 w-[296px] max-w-[calc(100vw-24px)] rounded-[16px] border border-[#E1DCD0] bg-[#FAF9F5]/96 backdrop-blur-xl p-4 shadow-[0_22px_54px_-14px_rgba(28,25,23,0.16)]. Code drawer: fixed right-0 top-0 bottom-0 z-50 w-full max-w-[540px] flex flex-col border-l border-[#292524] bg-[#141210] text-[#F5F2EB]; both close on Escape or outside click.
   Motion: Controls popover fades/scales cleanly over 180ms; Code drawer glides from right over 240ms.

## Assets
- icon: 3 completely original museum-grade bespoke vector/Canvas artwork pairs hand-crafted in src/components/CompareArtworks.tsx, plus lucide-react (ISC license) installed locally via npm for divider chevrons and stage chrome icons (ChevronLeft, ChevronRight, Volume2, VolumeX, SlidersHorizontal, Code2, Copy, Check, Play, RotateCcw, X).
- font: Self-hosted via @fontsource/cormorant-garamond (OFL-1.1), @fontsource/inter (OFL-1.1), and @fontsource/jetbrains-mono (OFL-1.1) imported in src/main.tsx; zero external CDN links.

## Don'ts
- Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at 16px inset via bottom-4 right-4).
- Do NOT render any permanent top navbar, page heading, marketing paragraph, sidebar, open toolbar, or page footer anywhere on the studio stage.
- Do NOT add background gradients, spotlights, paper noise overlays, or grids across the default #F4F2EC warm alabaster studio canvas; keep the outer studio backdrop strictly uniform pure solid #F4F2EC.
- Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Do NOT use external photographs, stock image URLs, or third-party film/camera/architecture brand names anywhere — render all 3 artwork pairs 100% locally via rich bespoke inline SVG / HiDPI Canvas code.
- Do NOT misalign Before and After plates: both halves of every artwork pair must share identical viewBox coordinates, horizon lines, and architectural silhouettes so sliding the hairline reveals a true seamless transformation.
- Do NOT display any calendar years or dates anywhere in visible UI copy or architectural plate captions.
- Do NOT include external CDN URLs, Google Fonts links, third-party script URLs, or external audio files anywhere in HTML, CSS, JS, or inside the Code drawer's exported TSX string.
- Do NOT initialize or play Web Audio before the first direct user pointer or keyboard gesture.
- Do NOT allow horizontal overflow at 390x844 mobile or 1440x900 desktop, and never gate initial visibility behind scroll or IntersectionObserver opacity-0.

---
— Prompt by VibeFather · https://vibefather.ai/t/editorial-before-after-compare-slider · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
