# Hand-Drawn Sketch Poll Vote Card

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform warm cream notebook solid canvas (#FAF7F0) with zero permanent headers, navbars, hero copy, sidebars, or footers. Presents ONE organic hand-drawn SVG ink-border community poll card asking '[POLL_QUESTION]' across 4 fictional craft-tool options. Clicking any option animates a hand-drawn diagonal marker/crosshatch SVG fill bar with jittered ink strokes, smooth counting vote percentages, a celebratory hand-drawn checkmark doodle with tiny ink burst strokes, and gentle gesture-gated felt-tip pen scratch Web Audio SFX. Supports switching votes anytime or clicking Reset to clear the vote. Mute toggle, paper-finish/marker-style Controls popover, and copyable shadcn/Tailwind React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner pill marked with data-vf-stage-chrome.

- Audience: Indie makers, newsletter writers, creative communities, and frontend designers building warm hand-drawn interactive widgets in React and Tailwind CSS.
- Goal: Deliver an unmistakably tactile, human hand-drawn sketch poll card centered on a pure warm cream stage that opens alive showcasing an active crosshatch marker vote bar and checkmark doodle while inviting instant clicks to switch votes, watch percentages count live, hear soft felt-tip pen strokes, or reset cleanly.
- Tone: Warm, handcrafted, sketchbook-authentic, friendly, and playfully expressive — like black archival fineliner ink and pastel artist markers on heavy cream cotton paper.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: react (MIT), react-dom (MIT), lucide-react (ISC), tailwindcss (MIT), @fontsource/caveat (OFL-1.1), @fontsource/patrick-hand (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false }.
  - Import self-hosted @fontsource/caveat (600, 700), @fontsource/patrick-hand (400), and @fontsource/jetbrains-mono (500, 600) in src/main.tsx; never add external CDN font links.
  - Organize cleanly into modular files: src/content.ts, src/types/poll.ts, src/lib/sketchPaths.ts, src/lib/penAudio.ts, src/lib/exportTsx.ts, src/hooks/useReducedMotion.ts, src/components/SketchBorderSvg.tsx, src/components/SketchCheckDoodle.tsx, src/components/SketchPollOption.tsx, src/components/SketchPollVoteCard.tsx, src/components/StageCornerChrome.tsx, src/components/ControlsPopover.tsx, src/components/CodeDrawer.tsx, src/App.tsx, src/main.tsx, and src/index.css.
  - CRITICAL: Pin the outer bottom-right floating corner chrome container (holding the Mute toggle, Controls popover trigger, and Code drawer trigger) at fixed bottom-4 right-4 (16px inset) and ALWAYS place the exact HTML attribute data-vf-stage-chrome on that outer fixed wrapper so automated card thumbnails and preview videos cleanly hide corner chrome while keeping it 100% interactive in the live demo.
  - Keep the outer 100dvh studio backdrop strictly pure uniform solid #FAF7F0 with zero full-viewport notebook gridlines, margins, or textures touching the viewport edges.
  - Craft organic hand-drawn SVG ink outlines in src/components/SketchBorderSvg.tsx using deterministic gently wobbled double-pass cubic Bezier paths (2px primary ink #231F20 + faint offset 1px sketch pass at 0.32 opacity) for both the outer card and each poll option row, ensuring crisp scaling via vectorEffect='non-scaling-stroke'.
  - Pre-populate 4 fictional craft-tool poll options in src/content.ts with realistic baseline tallies and distinct artist-marker colors: 1) '[OPTION_ONE]' ('Spring Curve Sketchpad', Tangerine Marker #F2845C, 148 votes), 2) 'SVG Dither & Halftone Lab' (Sage Marker #72B896, 112 votes), 3) 'Tactile Web Audio Foley Kit' (Honey Marker #F2C14E, 89 votes), and 4) 'Hand-Lettered Sticker Maker' (Periwinkle Marker #8E9BE0, 53 votes). Open in the signature high-recognition voted state (option 1 selected) so the animated hand-drawn diagonal crosshatch marker fill bars, vote percentages, and celebratory checkmark doodle are immediately showcased on load; clicking any other option immediately switches the user's vote (+1 new, -1 old) with fresh marker fill animation, smooth rAF counting percentage transition, checkmark stroke-draw animation, and felt-tip pen scratch audio; clicking '[RESET_LABEL]' clears the user's vote cleanly to reveal the crisp unvoted sketchbook state.
  - Implement hand-drawn diagonal marker/crosshatch fill bars inside each option using an inline SVG clipped to the animated percentage width, combining a jittered pastel marker wash with SVG diagonal crosshatch pen strokes (supporting both 'Crosshatch' and 'Broad Marker' styles toggleable in Controls) and a celebratory hand-drawn checkmark doodle + 3 tiny radiating ink sparkle strokes animated via stroke-dashoffset in src/components/SketchCheckDoodle.tsx.
  - Synthesize gentle gesture-gated felt-tip pen scratch Web Audio SFX in src/lib/penAudio.ts (zero external audio files): a realistic soft 110ms felt-tip marker shading sweep (1.4 kHz–2.8 kHz bandpass-filtered white noise modulated by a gentle 2-stroke rhythmic amplitude curve) on vote/switch, a crisp 22ms dry-nib tick on checkmark completion, and a soft 65ms eraser brush swoosh on Reset — strictly gated after first user gesture and toggleable from data-vf-stage-chrome.
  - Keep SketchPollVoteCard.tsx and its SVG/audio helpers 100% decoupled from StageCornerChrome so the Code drawer's 1-click Copy TSX exports a clean standalone shadcn/Tailwind + React TypeScript snippet.

## Variables
- [BRAND] — Fictional Creative Community Name (default: "Paperclip Guild"). Invented maker community name used in page title and exported TSX header.
- [POLL_BADGE] — Hand-Lettered Top Stamp (default: "COMMUNITY POLL"). Short uppercase category stamp above the poll headline.
- [POLL_QUESTION] — Community Poll Question (default: "Which craft tool should we ship next?"). Primary hand-drawn display question heading inside the poll card.
- [OPTION_ONE] — First Fictional Poll Option (default: "Spring Curve Sketchpad"). Label for the first poll choice.
- [RESET_LABEL] — Reset Vote Link Label (default: "Reset vote"). Compact footer action allowing visitors to clear their vote and vote fresh.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/hand-drawn-sketch-poll-vote-card in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Warm Cream Notebook Stage `#FAF7F0` — Default uniform 100dvh pure solid studio backdrop
- Cotton Cardstock Cream `#FFFDF8` — Warm archival sketchbook poll card surface
- Archival Fineliner Ink `#231F20` — Hand-drawn SVG ink borders, display poll question, option text, and checkmark doodles (>15:1 contrast)
- Warm Pencil Graphite `#6B6258` — Secondary hints, total vote count, and subtle helper annotations (>5.5:1 contrast)
- Soft Paper Shadow `#E5DEC9` — Warm hand-offset paper shadow underneath the sketch card
- Tangerine Marker `#F2845C` — Option 1 diagonal crosshatch marker fill and celebratory sparkle accent
- Sage Leaf Marker `#72B896` — Option 2 diagonal crosshatch marker fill
- Honey Highlighter `#F2C14E` — Option 3 marker fill and hand-drawn underline accent beneath the top badge
- Dusty Periwinkle Marker `#8E9BE0` — Option 4 diagonal crosshatch marker fill
- Kraft Paper Finish `#F0E7D5` — Alternate warm studio canvas finish in Controls popover
- Chalkboard Ink Finish `#1C1E22` — Alternate dark chalkboard sketch studio finish in Controls popover

### Typography
- Hand-drawn poll question headline & celebratory accents: Caveat (OFL), weights 600/700
- Poll option labels, hints & friendly sketch buttons: Patrick Hand (OFL), weights 400
- Tabular vote percentages, vote counts & TSX code drawer: JetBrains Mono (OFL), weights 500/600

### Layout & motion
- Spacing: Full-bleed 100dvh centered flexbox studio stage placing ONE organic hand-drawn SVG poll card dead-center over generous #FAF7F0 cream whitespace. Desktop card width clamp(430px, 36vw, 500px) with 24px-28px internal padding, 12px vertical rhythm between the 4 roomy (>=54px tall) option rows, and a clean sketched footer bar. Mobile 390x844 spans calc(100vw - 28px) with 20px internal padding and strictly 0px horizontal overflow. Outer bottom-right chrome pill pins strictly at 16px inset (bottom-4 right-4).
- Radius: Organic hand-drawn SVG Bezier contours (approximately 14px–18px irregular sketchbook corners on outer card, 10px–12px hand-sketched corners on poll option boxes); 9999px sketched capsule on the bottom-right corner chrome pill; 14px sketched border on Controls popover.
- Motion: Hand-drawn diagonal marker/crosshatch fill reveal: clicking any option expands its SVG clipped diagonal marker/crosshatch fill cleanly over 420ms cubic-bezier(0.22, 1, 0.36, 1) with subtle sketchy stroke draw-in.
- Motion: Smooth counting vote percentages: vote totals and percentages interpolate smoothly over 360ms using requestAnimationFrame and tabular-nums whenever a vote is cast, switched, or reset.
- Motion: Celebratory hand-drawn checkmark doodle: selecting an option draws a lively ink checkmark and 3 tiny sparkle ticks via SVG stroke-dashoffset over 280ms.
- Motion: Tactile sketch option hover wobble: hovering any option lifts the hand-drawn box -1.5px with subtle warm ink shadow emphasis.
- Motion: Gesture-gated felt-tip pen scratch audio: soft synthesized Web Audio marker shading sweep on vote/switch and eraser swoosh on Reset, controlled from data-vf-stage-chrome.
- Motion: Reduced-motion compliance: under prefers-reduced-motion: reduce, marker fills, checkmark doodles, and percentage readouts update cleanly in 100ms without wobble.
- Imagery: 100% original code-drawn organic SVG ink borders, diagonal crosshatch marker fills, celebratory checkmark doodles, and corner pencil star accents — zero external textures, raster images, or URLs.

## Pages & Sections
### [BRAND] — Hand-Drawn Sketch Poll Vote Card (`index.html`)
1. **Pure Warm Cream Notebook Studio Stage** — Full-viewport uniform solid warm cream notebook canvas (#FAF7F0) with zero permanent navbar, zero hero copy, zero sidebar, zero footer, and zero VibeFather credit text. Centers the singular Hand-Drawn Sketch Poll Vote Card cleanly with generous studio margin.
   Layout: min-h-[100dvh] w-full bg-[#FAF7F0] flex items-center justify-center p-4 sm:p-8 overflow-x-hidden relative.
   Motion: Static pure uniform solid #FAF7F0 canvas with zero full-viewport gridlines or textures touching the perimeter.
2. **Organic SVG Ink-Border Poll Header** — Top section inside the organically wobbled SVG ink-bordered #FFFDF8 cardstock panel (cast over a soft offset #E5DEC9 warm paper shadow, accented with a tiny hand-drawn sparkle doodle in the top-right corner). Shows '[POLL_BADGE]' underlined by a warm honey (#F2C14E) hand-drawn highlighter stroke, followed by the large expressive Caveat poll question '[POLL_QUESTION]' and a friendly 1-line helper ('Tap an option to cast or switch your vote').
   Layout: px-6 pt-6 pb-4 flex flex-col gap-1.5 relative.
   Motion: Static hand-drawn ink presence with subtle organic warmth on load.
3. **4 Interactive Crosshatch Marker Poll Options** — Vertical stack of 4 tactile hand-drawn SVG-bordered option buttons: '[OPTION_ONE]' (Tangerine #F2845C, starts voted at 148 votes), 'SVG Dither & Halftone Lab' (Sage #72B896, 112 votes), 'Tactile Web Audio Foley Kit' (Honey #F2C14E, 89 votes), and 'Hand-Lettered Sticker Maker' (Periwinkle #8E9BE0, 53 votes). Each option renders a clipped inline SVG diagonal marker/crosshatch fill bar scaled to its live percentage, the friendly Patrick Hand option label, a celebratory animated SVG checkmark doodle + tiny ink sparkles beside the chosen option, and a crisp right-aligned JetBrains Mono tabular percentage + vote count ('37% · 148'). Clicking any other option immediately switches the vote, animates the crosshatch marker fill bars and counting percentages, draws the checkmark doodle on the new winner, and plays soft felt-tip pen scratch audio.
   Layout: px-6 py-2 flex flex-col gap-3; each option button min-h-[56px] relative overflow-hidden flex items-center justify-between px-4 py-3.
   Motion: 420ms diagonal marker/crosshatch fill sweep, 360ms counting percentage animation, 280ms checkmark doodle stroke-draw, and felt-tip pen scratch SFX.
4. **Sketched Footer Tally & Reset Vote Bar** — Bottom card strip separated by a hand-drawn horizontal dashed/wobbled SVG ink divider line. Left side displays live total votes in tabular JetBrains Mono ('402 votes cast' or '401 votes · Pick one' after reset); right side offers a crisp hand-underlined '[RESET_LABEL]' button (with RotateCcw micro-icon) that clears the current vote with a soft eraser brush swoosh so visitors can test fresh voting from scratch.
   Layout: px-6 pt-3 pb-5 flex items-center justify-between gap-3.
   Motion: Subtle pen-underline shift on hover and crisp state transition on reset.
5. **Corner Stage Chrome Pill, Controls & Copyable TSX Drawer (data-vf-stage-chrome)** — Pinned strictly to fixed bottom-4 right-4 (16px inset) inside an outer fixed wrapper carrying the exact HTML attribute data-vf-stage-chrome. Collapsed by default as ONE minimal hand-drawn ink-bordered cream pill (height 38px, 1.5px #231F20 border, bg-[#FFFDF8]/95 shadow-[2px_2px_0px_#231F20]) containing three triggers: Pen Audio Mute/Unmute toggle (Volume2/VolumeX), 'Controls' (SlidersHorizontal), and 'Code' (Code2). Clicking 'Controls' opens a warm sketched popover offering Studio Paper Finish ('Warm Cream #FAF7F0', 'Kraft Paper #F0E7D5', 'Chalkboard #1C1E22'), Marker Fill Style ('Diagonal Crosshatch' / 'Broad Highlighter'), and 'Reset Poll' button. Clicking 'Code' opens a right-edge slide-over drawer displaying a clean, copyable shadcn/Tailwind + React TypeScript snippet (SketchPollVoteCard.tsx) with 1-click Copy TSX.
   Layout: Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.
   Motion: 180ms sketchbook popover pop and 240ms Code drawer slide-over; Escape and outside-click dismiss.

## Assets
- icon: Bespoke inline hand-drawn SVG ink borders, diagonal crosshatch marker fills, checkmark doodles, and sparkle strokes drawn in code, plus lucide-react (ISC license) for corner chrome utility icons (Volume2, VolumeX, SlidersHorizontal, Code2, Copy, Check, RotateCcw, X).
- font: Self-hosted via @fontsource/caveat (OFL-1.1), @fontsource/patrick-hand (OFL-1.1), and @fontsource/jetbrains-mono (OFL-1.1) imported in src/main.tsx; zero CDN font links.

## Don'ts
- Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Do NOT render any permanent top navbar, page heading, marketing paragraph, multi-poll dashboard, sidebar, or page footer outside the centered sketch poll card.
- Do NOT draw full-viewport ruled notebook lines, dot grids, or paper textures reaching the outer #FAF7F0 studio backdrop perimeter; keep the outer studio backdrop strictly uniform solid #FAF7F0.
- Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Do NOT use real design-tool or software trademarks inside the poll options or copy.
- Do NOT display any calendar dates, poll deadlines, or years anywhere in UI copy.
- Do NOT load external raster paper images, CDN fonts, or external audio files; draw all ink borders and marker fills in inline SVG and synthesize felt-tip pen scratch audio via Web Audio API with Vite base: './' and build.sourcemap: false.
- Do NOT initialize or play Web Audio before the first user pointer or keyboard gesture.
- Do NOT allow horizontal overflow at 390x844 mobile or 1440x900 desktop, and never hide the poll card behind scroll or IntersectionObserver opacity-0 gating.
- Do NOT import demo chrome inside SketchPollVoteCard.tsx or the exported Copy TSX snippet.

---
— Prompt by VibeFather · https://vibefather.ai/t/hand-drawn-sketch-poll-vote-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
