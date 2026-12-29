# Wabi-Sabi Tea Steep Timer Card

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform unbleached washi paper solid canvas (#F3EFE6) with zero permanent headers, navbars, hero marketing copy, sidebars, or footers. Presents ONE tranquil ceramic & ink-wash gongfu tea steep timer widget rendered on warm stoneware (#FAF7F0) with delicate kiln-clay hairlines (#DDD5C7), 4 selectable leaf presets ('Sencha 75°C', 'Gyokuro 60°C', 'Oolong 92°C', 'Hojicha 95°C'), an interactive Infusion stepper ('1st' / '2nd' / '3rd' steep automatically recalibrating steep seconds per leaf), a poetic hand-brushed circular SVG progress ring in kiln charcoal (#23201D) and moss green (#5C6B57) with a subtle kiln-terracotta seal badge, calm Play/Pause and Reset controls, and a gentle gesture-gated Web Audio ceramic singing-bowl bell chime upon steep completion. Mute toggle, Controls popover (Timer Pace 1x Real-Time vs 5x Studio Preview, Temperature °C/°F, Ring Ink Tone, Reset), and a copyable shadcn/Tailwind + React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Designers, indie makers, and mindful consumer app teams seeking an authentic Wabi-Sabi organic timer widget with brushed SVG craft and calming synthesized acoustics.
- Goal: Deliver one meditative ceramic & ink-wash gongfu tea timer centered on a pure #F3EFE6 unbleached washi stage where switching leaves or infusions, watching the hand-brushed moss/charcoal ring unwind, and hearing the ceramic bowl bell feels calm, organic, and museum-worthy.
- Tone: Wabi-Sabi organic imperfection, serene Japanese ma negative space, unbleached handmade paper warmth, and unhurried ceramic craft.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: react (MIT), react-dom (MIT), lucide-react (ISC), tailwindcss (MIT), @tailwindcss/vite (MIT), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false }.
  - Import self-hosted @fontsource/cormorant-garamond (400, 500, 600), @fontsource/dm-sans (400, 500, 600), and @fontsource/ibm-plex-mono (400, 500) in src/main.tsx; zero external CDN links.
  - Structure into clean modular files: src/content.ts, src/types/tea.ts, src/lib/ceramicAudio.ts, src/lib/exportTsx.ts, src/hooks/useReducedMotion.ts, src/components/BrushProgressRing.tsx, src/components/WabiSabiTeaTimerCard.tsx, src/components/StageCornerChrome.tsx, src/components/ControlsPopover.tsx, src/components/CodeDrawer.tsx, src/App.tsx, src/main.tsx, and src/index.css.
  - CRITICAL: Pin the outer bottom-right floating corner chrome container (holding the Mute toggle, Controls trigger/popover, and Code drawer trigger/slide-over) at fixed bottom-4 right-4 (16px inset) and ALWAYS put the exact HTML attribute data-vf-stage-chrome on that outer fixed wrapper so thumbnails and hover videos cleanly hide corner chrome while keeping it 100% interactive in the live demo.
  - Keep the outer 100dvh studio canvas strictly pure uniform solid #F3EFE6 with zero viewport-wide paper grain borders, radial stains, or dark vignettes touching edges.
  - Populate src/content.ts with the exact 4 authentic gongfu tea leaf presets: (1) 'Sencha' (75°C / 167°F, steeps: [45, 20, 55]s, tastingNote: 'Steamed pine needle & sweet spring broth'), (2) 'Gyokuro' (60°C / 140°F, steeps: [90, 30, 75]s, tastingNote: 'Shade-grown velvet umami & dew moss'), (3) 'Oolong' (92°C / 198°F, steeps: [40, 50, 70]s, tastingNote: 'Charcoal orchid & warm orchard stone'), and (4) 'Hojicha' (95°C / 203°F, steeps: [30, 45, 60]s, tastingNote: 'Toasted cedar ember & dry cocoa husk'). Open with 'Sencha' and '1st' steep selected on initial load.
  - Build src/components/BrushProgressRing.tsx as a 224px calligraphic Enso-inspired circular SVG progress ring: soft raw-clay background track (#E5DEC9) overlaid by a double-layered hand-brushed progress stroke in kiln charcoal (#23201D) and serene moss green (#5C6B57) using a subtle localized SVG feTurbulence + feDisplacementMap organic brush edge filter (bounded strictly to the ring element) and gentle brush-stroke taper. When paused at full time on initial load, display the complete poetic brushed ring at 100% so the organic ink-wash aesthetic shines immediately; as the timer runs, the brushed stroke unwinds smoothly via requestAnimationFrame / high-resolution interval.
  - Inside the ring center, display the tranquil Cormorant Garamond tabular countdown ('00:45'), selected leaf + water temperature ('Sencha · 75°C'), a miniature kiln-clay terracotta seal stamp ('1ST' / '2ND' / '3RD'), and a serene completion message ('[COMPLETE_NOTE]') when countdown reaches 00:00.
  - Provide an intuitive 3-step Infusion Stepper ('1st' / '2nd' / '3rd') directly beneath the ring that automatically switches the duration to that leaf's exact steep curve (e.g. Sencha 1st 45s -> 2nd 20s -> 3rd 55s), plus calm tactile 'Begin Steep' / 'Pause', 'Reset', and subtle 'Bell' chime preview triggers inside the card.
  - Build src/lib/ceramicAudio.ts using pure Web Audio API (zero external audio files, strictly gesture-gated on first user interaction): synthesize a serene ceramic singing-bowl bell chime (fundamental 528Hz sine + warm inharmonic overtone 1058Hz + airy shimmer 1589Hz with soft 18ms mallet onset and tranquil 2.6s exponential decay) on steep completion or bell tap, plus quiet dry bamboo clicks (340Hz damped 22ms pulse) on preset/infusion changes.
  - Keep WabiSabiTeaTimerCard.tsx cleanly decoupled from StageCornerChrome so the Code drawer exports a copy-ready standalone shadcn/Tailwind + React TypeScript snippet with full keyboard accessibility and 1-click Copy TSX.

## Variables
- [BRAND] — Fictional Ceramic Tea House Name (default: "Kiri Kiln"). Invented stoneware studio name used in the document title and exported TSX comment header.
- [CARD_TITLE] — Timer Card Heading (default: "Gongfu Steep Timer"). Serene editorial serif heading displayed at the top-left of the stoneware card.
- [VESSEL_NOTE] — Teaware Ratio Caption (default: "150 ml kyusu · 5g leaf"). Subtle monospace vessel & leaf weight notation in the card header.
- [COMPLETE_NOTE] — Steep Completion Message (default: "Ready to pour"). Calm status note displayed inside the ink ring once the steep completes.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/wabi-sabi-tea-steep-timer-card in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Unbleached Washi Paper `#F3EFE6` — Default uniform 100dvh pure solid studio stage canvas
- Warm Stoneware Glaze `#FAF7F0` — Centered ceramic tea timer card body and corner chrome capsule
- Raw Clay Well `#EFE9DC` — Leaf preset bar recess, inactive infusion pills, and soft hover washes
- Kiln Ash Hairline `#DDD5C7` — 1px organic card border, subtle dividers, and inactive brushed ring track
- Kiln Charcoal Ink `#23201D` — Primary Cormorant Garamond countdown, card title, outer ink-wash stroke, and primary Play button (>14:1 contrast)
- Weathered Stone Ink `#6B645A` — Leaf aroma captions, vessel ratio, and inactive preset labels (>5.6:1 contrast)
- Kyoto Moss Green `#5C6B57` — Primary hand-brushed circular SVG progress ring wash, active leaf preset indicator, and serene running pulse
- Moss Mist Tint `#E8ECE5` — Soft botanical highlight behind active leaf preset and running status pill
- Fired Clay Terracotta `#9A5B3E` — Miniature infusion hanko seal badge (1ST/2ND/3RD) and completion glow accent
- Dry Reed Accent `#B4A894` — Subtle circular compass tick marks and secondary icon strokes

### Typography
- Card heading, serene countdown numerals & leaf tasting notes: Cormorant Garamond (OFL), weights 400/500/600
- Leaf preset labels, Play/Pause buttons & Controls UI: DM Sans (OFL), weights 400/500/600
- Water temperatures, steep durations, infusion steps & TSX code: IBM Plex Mono (OFL), weights 400/500

### Layout & motion
- Spacing: Full-bleed 100dvh centered flexbox studio stage displaying ONE serene stoneware tea timer card over generous #F3EFE6 unbleached washi negative space. Desktop card width clamp(420px, 38vw, 490px) with 28px card padding, 4-column compact leaf preset selector, centered 224px hand-brushed SVG progress ring with generous breathing margin (24px vertical), 3-step infusion bar, and calm bottom action row with >=44px touch targets. Mobile 390x844 spans calc(100vw - 24px) with 20px card padding and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Radius: 24px organic stoneware card shell with delicate 1px kiln-ash hairline and whisper-soft warm elevation shadow; 14px recessed leaf preset tray and infusion bar; 10px preset buttons; 9999px Play/Pause ceramic pill and bottom-right corner chrome capsule.
- Motion: Hand-brushed SVG progress ring: smooth continuous stroke-dashoffset unwinding synced to elapsed steep time with subtle organic ink-wash edge displacement.
- Motion: Leaf preset & infusion transitions: unhurried 260ms cubic-bezier(0.22, 1, 0.36, 1) stoneware pill glide and serene opacity cross-fade on tasting notes and duration.
- Motion: Steep completion breath: upon reaching 00:00, a tranquil 1.4s moss-green ceramic ripple expands gently once from the ring perimeter paired with the Web Audio singing-bowl bell.
- Motion: Reduced-motion compliance: under prefers-reduced-motion: reduce, ripple animations are disabled and ring progress updates cleanly on each second tick.
- Imagery: 100% pure code hand-brushed calligraphic SVG progress ring with localized organic ink filter, miniature clay seal glyph, and Lucide vector icons — zero raster images or external URLs.

## Pages & Sections
### [BRAND] — Wabi-Sabi Tea Steep Timer Card (`index.html`)
1. **Unbleached Washi Paper Studio Stage** — Full-viewport uniform solid unbleached washi paper canvas (#F3EFE6) with zero permanent navbar, zero marketing hero copy, zero sidebar, zero footer, and zero VibeFather credit text. Centers the singular stoneware gongfu tea timer card with generous Japanese ma whitespace.
   Layout: min-h-[100dvh] w-full bg-[#F3EFE6] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.
   Motion: Static uniform solid #F3EFE6 studio canvas with zero edge textures or vignettes.
2. **Ceramic Header & Four Leaf Presets** — Top interior band of the #FAF7F0 stoneware card. Header row pairs Cormorant Garamond serif heading '[CARD_TITLE]' on the left with monospace '[VESSEL_NOTE]' on the right. Directly beneath sits a 4-column stoneware leaf selector bar: 'Sencha' (75°C, active by default), 'Gyokuro' (60°C), 'Oolong' (92°C), and 'Hojicha' (95°C). Each preset displays leaf name and temperature and updates the active steep curve and tasting note immediately.
   Layout: pb-4 border-b border-[#E7E0D3]; leaf selector mt-4 grid grid-cols-4 gap-1.5 p-1 bg-[#EFE9DC] rounded-[14px].
   Motion: 260ms unhurried active moss-tint pill transition and gentle bamboo tap sound.
3. **Poetic Hand-Brushed Circular SVG Progress Ring** — Centered 224px circular Enso-inspired hand-brushed SVG ring layered in kiln charcoal (#23201D) and Kyoto moss green (#5C6B57) over a raw-clay track (#E5DEC9). Centered inside the ring are the miniature terracotta infusion seal ('1ST' / '2ND' / '3RD'), large Cormorant Garamond tabular countdown ('00:45'), active leaf temperature caption ('Sencha · 75°C'), and calm italic tasting note beneath the ring.
   Layout: my-6 flex flex-col items-center justify-center gap-3.
   Motion: Smooth continuous brushed ring progress unwinding and single tranquil moss ripple on 00:00 completion.
4. **Infusion Stepper & Calm Steep Controls** — Segmented 3-step Infusion bar ('1st · 45s', '2nd · 20s', '3rd · 55s' — dynamically reflecting the selected leaf's exact steep schedule) directly above the quiet action row: kiln-charcoal primary 'Begin Steep' / 'Pause' pill button, subtle stoneware 'Reset' button, and a delicate 'Bell' chime icon button so users can preview the ceramic singing-bowl acoustic at any time.
   Layout: flex flex-col gap-3.5 pt-4 border-t border-[#E7E0D3].
   Motion: 200ms gentle tactile button settle and Web Audio singing-bowl bell resonance.
5. **Corner Stage Chrome Pill, Controls & Copyable TSX Drawer (data-vf-stage-chrome)** — Pinned strictly to fixed bottom-4 right-4 (16px inset) inside an outer fixed wrapper carrying the exact HTML attribute data-vf-stage-chrome. Collapsed by default as ONE quiet stoneware capsule pill (height 38px, border #DDD5C7, bg-[#FAF7F0]/95 backdrop-blur-md) containing three triggers: Chime Mute/Unmute (Volume2/VolumeX), 'Controls' (SlidersHorizontal), and 'Code' (Code2). Clicking 'Controls' opens a calm popover letting users switch Timer Pace ('1x Real-Time' vs '5x Preview'), Temperature Unit ('°C' vs '°F'), and 'Reset Default'. Clicking 'Code' slides open a right-edge drawer displaying a clean, copyable shadcn/Tailwind + React TypeScript snippet (WabiSabiTeaTimerCard.tsx) with 1-click Copy TSX.
   Layout: Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.
   Motion: 200ms tranquil popover fade-scale and 260ms Code drawer slide-over; Escape and outside-click dismiss.

## Assets
- icon: lucide-react (ISC license) installed via npm for Play/Pause, Reset, Bell preview, and corner chrome (Play, Pause, RotateCcw, Bell, Leaf, Volume2, VolumeX, SlidersHorizontal, Code2, Copy, Check, X).
- font: Self-hosted via @fontsource/cormorant-garamond (OFL-1.1), @fontsource/dm-sans (OFL-1.1), and @fontsource/ibm-plex-mono (OFL-1.1) imported in src/main.tsx; zero external CDN requests.

## Don'ts
- Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Do NOT render any permanent top navbar, marketing hero copy, sidebar, or page footer outside the centered stoneware tea timer card.
- Do NOT paint viewport-wide paper grain borders, ink splatters, or dark vignettes touching the perimeter of the #F3EFE6 unbleached washi stage; keep the outer viewport strictly uniform solid #F3EFE6.
- Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Do NOT display any calendar years (e.g. 2024, 2025, 2026) or absolute calendar dates anywhere in UI copy.
- Do NOT use real tea house trademarks, commercial teaware names, or copied meditation copy.
- Do NOT load external audio files, CDN fonts, or external network requests; synthesize ceramic bowl bells purely via gesture-gated Web Audio API and bundle fonts locally with Vite base: './' and build.sourcemap: false.
- Do NOT allow clipped SVG filter edges or horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Do NOT import demo chrome inside WabiSabiTeaTimerCard.tsx or the exported Copy TSX snippet.

---
— Prompt by VibeFather · https://vibefather.ai/t/wabi-sabi-tea-steep-timer-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
