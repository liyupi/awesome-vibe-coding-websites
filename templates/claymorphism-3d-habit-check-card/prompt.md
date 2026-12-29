# Claymorphism 3D Habit Check Card

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform warm soft cream solid canvas (#FBF6F0) with zero permanent headers, navbars, hero marketing copy, sidebars, or footers. Presents ONE plush matte 3D sculpted clay daily-ritual habit checklist card with 32px rounded corners and authentic layered Claymorphism lighting (soft buoyant outer shadows + crisp top-left inner specular highlight + warm bottom-right inner shade). Contains 5 squishy clay toggle rows ('Morning Walk', 'Deep Sketch', 'Hydrate 2L', 'Read 20 Pages', 'Evening Stretch') opening at 3/5 completed by default, paired with an animated circular clay completion meter in the header that smoothly tracks 3/5 -> 5/5 and triggers a joyful celebratory spring bounce + subtle contained pastel confetti pop at 5/5, tactile pointer press-squish physics, and warm pentatonic marimba Web Audio chimes. Mute toggle, Controls popover (clay card tint, squish bounce physics preset, reset to 3/5), and a copyable shadcn/Tailwind + React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Consumer product designers, indie app makers, and frontend developers adding joyful tactile 3D Claymorphism cards and habit trackers to modern web and mobile apps.
- Goal: Deliver one irresistibly tactile matte 3D Claymorphism habit checklist card centered on a pure #FBF6F0 soft cream canvas where every toggle squishes like sculpted polymer clay, updates the 3D completion ring smoothly, and celebrates 5/5 with spring bounce and warm marimba acoustics.
- Tone: Plush matte 3D polymer clay, warm pastel optimism, tactile spring playfulness, and crisp accessible legibility.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: react (MIT), react-dom (MIT), lucide-react (ISC), tailwindcss (MIT), @tailwindcss/vite (MIT), @fontsource/nunito (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false }.
  - Import self-hosted @fontsource/nunito (600, 700, 800), @fontsource/plus-jakarta-sans (500, 600, 700), and @fontsource/jetbrains-mono (500) in src/main.tsx; zero external CDN links.
  - Structure into clean modular files: src/content.ts, src/types/habit.ts, src/lib/marimbaAudio.ts, src/lib/exportTsx.ts, src/hooks/useReducedMotion.ts, src/components/ClayProgressRing.tsx, src/components/ClayHabitRow.tsx, src/components/ClayHabitCheckCard.tsx, src/components/StageCornerChrome.tsx, src/components/ControlsPopover.tsx, src/components/CodeDrawer.tsx, src/App.tsx, src/main.tsx, and src/index.css.
  - CRITICAL: Pin the outer bottom-right floating corner chrome container (holding the Mute toggle, Controls trigger/popover, and Code drawer trigger/slide-over) at fixed bottom-4 right-4 (16px inset) and ALWAYS put the exact HTML attribute data-vf-stage-chrome on that outer fixed wrapper so thumbnails and hover videos cleanly hide corner chrome while keeping it 100% interactive in the live demo.
  - Keep the outer 100dvh studio canvas strictly pure uniform solid #FBF6F0 with zero viewport-wide gradients, floating background blobs, or edge vignettes.
  - Sculpt authentic matte 3D Claymorphism shadows on the 32px-rounded outer card (#FFFBF6): layered soft warm outer elevation (0 24px 48px -12px rgba(154,118,92,0.22), 0 8px 18px -6px rgba(154,118,92,0.12)) + top-left inner highlight (inset 6px 6px 14px rgba(255,255,255,0.92)) + bottom-right inner shade (inset -8px -10px 18px rgba(212,186,162,0.42)). Apply proportional clay shadow recipes to each 22px-rounded habit row, icon pillow, and circular checkbox.
  - Populate src/content.ts with the exact 5 daily rituals (opening at 3/5 completed on initial load): (1) 'Morning Walk' ('20 min outdoor pace', Mint #86DFB2, checked: true), (2) 'Deep Sketch' ('45 min studio block', Coral Peach #FF9F89, checked: true), (3) 'Hydrate 2L' ('8 glasses water', Sky Blue #8EC5FC, checked: true), (4) 'Read 20 Pages' ('Quiet chapter', Soft Lavender #C4B5FD, checked: false), and (5) 'Evening Stretch' ('15 min mobility', Butter Apricot #FCD34D, checked: false). Zero calendar years or dates.
  - Build src/components/ClayHabitRow.tsx with tactile press-squish physics: pointer-down compresses gently (scale(0.975, 0.955) with slightly deeper inner shade), pointer-up rebounds via buoyant spring easing cubic-bezier(0.34, 1.56, 0.64, 1), checked rows glow softly in their pastel clay wash with a puffed 3D checkmark badge and crisp strikethrough treatment.
  - Build src/components/ClayProgressRing.tsx as an 84px sculpted matte 3D circular clay meter in the card header with recessed inner clay well, thick rounded SVG progress stroke animating smoothly across 0/5..5/5, centered bold Nunito tabular ratio ('3/5'), and a celebratory spring overshoot bounce + 8 pastel clay micro-spark dots orbiting cleanly within the header bounds the moment completion reaches 5/5.
  - Include a subtle bottom footer strip inside the card showing live progress copy ('2 rituals left' -> '[COMPLETION_BADGE]') alongside a plump micro clay 'Reset 3/5' button when changed so users can replay the 3/5 -> 5/5 celebration effortlessly.
  - Build src/lib/marimbaAudio.ts using pure Web Audio API (zero external audio files, strictly gesture-gated on first user interaction): synthesize warm wooden marimba notes (sine fundamental + quiet 4x harmonic attack transient, 260ms warm decay) ascending along a C-major pentatonic scale (C5, D5, E5, G5, A5) when checking rows, a gentle lower mellow pop when unchecking, and a shimmering joyful C5-E5-G5-C6 marimba arpeggio chord when hitting 5/5.
  - Keep ClayHabitCheckCard.tsx cleanly decoupled from StageCornerChrome so the Code drawer exports a copy-ready standalone shadcn/Tailwind + React TypeScript snippet with full keyboard accessibility and 1-click Copy TSX.

## Variables
- [BRAND] — Fictional Wellness App Name (default: "Pebble Loom"). Invented friendly brand used in the document title and exported TSX header.
- [CARD_TITLE] — Habit Card Title (default: "Daily Rituals"). Warm rounded display title shown at the top-left of the clay card.
- [CARD_SUBTITLE] — Habit Card Subtitle (default: "Tap each clay tile to check off your day"). Short encouraging subtitle beneath the card title.
- [COMPLETION_BADGE] — 5/5 Celebratory Label (default: "All 5 rituals complete!"). Cheerful status label displayed when all 5 habit rows are checked.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/claymorphism-3d-habit-check-card in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Warm Soft Cream `#FBF6F0` — Default uniform 100dvh pure solid studio stage canvas
- Porcelain Clay Shell `#FFFBF6` — Centered 32px sculpted matte 3D clay card surface and corner chrome capsule
- Almond Clay Row `#F7EFE6` — Unchecked sculpted clay habit tile fill and recessed meter ring track
- Espresso Cocoa Ink `#2E241F` — Card headline, habit titles, and 3/5 circular progress counter (>12:1 contrast)
- Warm Chestnut Ink `#756256` — Habit duration hints, card subtitle, and footer counter (>5.2:1 contrast)
- Mint Polymer Clay `#7ED9A8` — Morning Walk active clay badge, progress ring fill, and 5/5 completion glow
- Coral Peach Clay `#FF9F89` — Deep Sketch active clay badge and warm confetti accent
- Sky Periwinkle Clay `#8EC5FC` — Hydrate 2L active clay badge and soft tactile highlight
- Soft Lavender Clay `#C4B5FD` — Read 20 Pages active clay badge and celebratory dot accent
- Butter Apricot Clay `#FCD34D` — Evening Stretch active clay badge and cheerful completion star accent

### Typography
- Card title, 3/5 completion counter & celebratory badge: Nunito (OFL), weights 600/700/800
- Habit row labels, duration hints & Controls UI: Plus Jakarta Sans (OFL), weights 500/600/700
- Completion percentage readout & TSX code snippet: JetBrains Mono (OFL), weights 500

### Layout & motion
- Spacing: Full-bleed 100dvh centered flexbox studio stage displaying ONE plush 3D clay habit card centered over generous #FBF6F0 soft cream whitespace. Desktop card width clamp(410px, 37vw, 480px) with 28px card padding, 12px vertical gap between the 5 sculpted habit rows, 14px row internal padding, >=54px touch target height per row, and an 84px circular clay completion ring in the header. Mobile 390x844 spans calc(100vw - 24px) with 20px card padding and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Radius: 32px plush matte outer clay card; 22px sculpted habit toggle tiles; 16px pastel icon cushions; 9999px circular completion meter well, check bubbles, celebratory badge, and bottom-right corner chrome capsule.
- Motion: Tactile press-squish physics: pointer-down compresses the clay row to scale(0.975, 0.955) in 90ms and rebounds with buoyant spring cubic-bezier(0.34, 1.56, 0.64, 1) over 340ms.
- Motion: Circular clay completion meter: 420ms cubic-bezier(0.34, 1.56, 0.64, 1) SVG stroke-dashoffset sweep with animated ratio counter and soft spring pop on every check.
- Motion: 5/5 celebratory spring bounce: reaching 5 of 5 triggers a joyful 560ms overshoot scale bounce on the clay ring alongside 8 radial pastel clay dots expanding and fading gracefully inside the card header.
- Motion: Reduced-motion compliance: under prefers-reduced-motion: reduce, squish bounce and confetti burst are disabled in favor of crisp instant checked states and clean ring updates.
- Imagery: 100% pure code layered CSS 3D claymorphism shading, rounded SVG completion arc and micro-confetti dots, and Lucide vector icons — zero raster images or external URLs.

## Pages & Sections
### [BRAND] — Claymorphism 3D Habit Check Card (`index.html`)
1. **Warm Soft Cream Studio Stage** — Full-viewport uniform solid warm soft cream canvas (#FBF6F0) with zero permanent navbar, zero marketing hero copy, zero sidebar, zero footer, and zero VibeFather credit text. Centers the singular plush 3D clay habit checklist card cleanly with abundant gallery margin.
   Layout: min-h-[100dvh] w-full bg-[#FBF6F0] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.
   Motion: Static uniform solid #FBF6F0 studio canvas with zero viewport-wide gradients or background blobs.
2. **Card Header & Animated Circular Clay Completion Meter** — Top band of the 32px sculpted matte clay card. Left side shows the bold Nunito title '[CARD_TITLE]', warm chestnut subtitle '[CARD_SUBTITLE]', and an inline status pill updating dynamically ('60% done' -> '[COMPLETION_BADGE]'). Right side displays the 84px sculpted circular clay completion ring with recessed clay well, thick pastel progress stroke, centered '3/5' counter, and celebratory spring bounce + pastel clay dot burst at 5/5.
   Layout: flex items-center justify-between gap-4 pb-5.
   Motion: 420ms spring progress arc sweep and 560ms celebratory bounce + confetti pop at 5/5.
3. **Five Squishy 3D Clay Habit Toggle Rows** — Vertical stack of 5 plump 22px-rounded sculpted clay toggle rows, opening with the first 3 checked (3/5): 'Morning Walk' (20 min outdoor pace, Mint Clay), 'Deep Sketch' (45 min studio block, Coral Peach Clay), 'Hydrate 2L' (8 glasses water, Sky Periwinkle Clay), 'Read 20 Pages' (Quiet chapter, Soft Lavender Clay), and 'Evening Stretch' (15 min mobility, Butter Apricot Clay). Each row pairs a 3D pastel clay icon pillow, bold label, subtle cadence hint, and right-aligned squishy circular clay check button.
   Layout: flex flex-col gap-3.
   Motion: Tactile 90ms press-squish compression + 340ms bouncy spring rebound and pentatonic marimba Web Audio chime.
4. **Compact Clay Card Footer Action Strip** — Subtle recessed bottom band inside the card displaying remaining habit count ('2 left for full bloom' -> '[COMPLETION_BADGE]') on the left and a quiet sculpted clay 'Reset 3/5' micro-button on the right so visitors can easily test and replay the 5/5 completion celebration.
   Layout: mt-5 pt-4 border-t border-[#EFE5DA] flex items-center justify-between gap-3.
   Motion: Crisp 180ms color and button press-squish transition.
5. **Corner Stage Chrome Pill, Controls & Copyable TSX Drawer (data-vf-stage-chrome)** — Pinned strictly to fixed bottom-4 right-4 (16px inset) inside an outer fixed wrapper carrying the exact HTML attribute data-vf-stage-chrome. Collapsed by default as ONE plush matte clay capsule pill (height 40px, bg-[#FFFBF6] with soft clay highlight/shade) containing three triggers: Marimba Mute/Unmute (Volume2/VolumeX), 'Controls' (SlidersHorizontal), and 'Code' (Code2). Clicking 'Controls' opens a soft clay popover letting users switch Card Clay Tint ('Warm Cream', 'Blush Shell', 'Mint Cloud'), Squish Feel ('Plush', 'Extra Bouncy'), and 'Reset 3/5'. Clicking 'Code' slides open a right-edge drawer displaying a clean, copyable shadcn/Tailwind + React TypeScript snippet (ClayHabitCheckCard.tsx) with 1-click Copy TSX.
   Layout: Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[64px] right-4 w-[296px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.
   Motion: 200ms spring popover reveal and 240ms Code drawer slide-over; Escape and outside-click dismiss.

## Assets
- icon: lucide-react (ISC license) installed via npm for the 5 habit icons and corner chrome (Footprints, PenTool, Droplets, BookOpen, Sparkles, Check, Volume2, VolumeX, SlidersHorizontal, Code2, Copy, RotateCcw, X).
- font: Self-hosted via @fontsource/nunito (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), and @fontsource/jetbrains-mono (OFL-1.1) imported in src/main.tsx; zero external CDN requests.

## Don'ts
- Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Do NOT render any permanent top navbar, marketing hero copy, sidebar, or page footer outside the centered clay habit card.
- Do NOT paint viewport-wide gradients, floating pastel blobs, or vignette shadows touching the perimeter of the #FBF6F0 warm soft cream stage; keep the outer viewport strictly uniform solid #FBF6F0.
- Do NOT use harsh dark outlines or glossy glass effects; preserve soft matte 3D sculpted polymer clay lighting (outer soft shadow + top-left inner highlight + bottom-right inner shade).
- Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Do NOT display any calendar years (e.g. 2024, 2025, 2026) or absolute calendar dates anywhere in UI copy.
- Do NOT use real habit-app brand names, mascot characters, or third-party trademarks.
- Do NOT load external audio files, CDN fonts, or external network requests; synthesize marimba chimes purely via gesture-gated Web Audio API and bundle fonts locally with Vite base: './' and build.sourcemap: false.
- Do NOT allow clipped celebratory dots or horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Do NOT import demo chrome inside ClayHabitCheckCard.tsx or the exported Copy TSX snippet.

---
— Prompt by VibeFather · https://vibefather.ai/t/claymorphism-3d-habit-check-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
