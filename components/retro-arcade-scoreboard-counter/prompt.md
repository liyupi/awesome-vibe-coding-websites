# Retro Arcade Scoreboard Counter

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform pure twilight arcade solid canvas (#110E1F) with zero permanent headers, navbars, hero marketing copy, sidebars, or footers. Presents ONE stepped-pixel retro arcade high-score & live combo counter widget featuring glowing segmented amber (#FBBF24) and electric cyan (#22D3EE) score digits with smooth rolling climb, a live combo multiplier meter, three chunky tactile arcade push buttons ('SCORE +250', 'COMBO ×4', 'BONUS') that fire crisp stepped-pixel spark bursts + floating pixel score popups, an interactive 3-letter arcade initials selector initialized to '[DEFAULT_INITIALS]' (click arrows to cycle A–Z per character slot), a live top-3 fictional leaderboard strip that dynamically sorts and highlights the player's rank as they overtake high scores, and authentic gesture-gated 8-bit chiptune Web Audio effects. Mute toggle, Controls popover (Scanline Micro-Texture inside bezel, Spark Burst toggle, Reset High Score), and copyable shadcn/Tailwind + React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Creative developers, indie game makers, and product designers crafting playful pixel-art score counters, gamified widgets, and chiptune Web Audio micro-interactions in React and Tailwind CSS.
- Goal: Deliver one unmistakable, joy-inducing stepped-pixel retro arcade scoreboard centered on a pure #110E1F twilight stage where smashing SCORE +250, COMBO ×4, and BONUS triggers glowing amber/cyan digit roll, pixel spark bursts, live top-3 leaderboard overtakes, custom 3-letter initials, and authentic 8-bit chiptune blips.
- Tone: Crisp stepped-pixel arcade nostalgia, electric amber-and-cyan twilight contrast, tactile mechanical push-button snap, and playful 8-bit craft.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: react (MIT), react-dom (MIT), lucide-react (ISC), tailwindcss (MIT), @tailwindcss/vite (MIT), @fontsource/silkscreen (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1), @fontsource/inter (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false }.
  - Import self-hosted @fontsource/silkscreen (400, 700), @fontsource/jetbrains-mono (400, 600, 700), and @fontsource/inter (400, 500, 600) in src/main.tsx; zero external CDN links.
  - Structure into clean modular files: src/content.ts, src/types/arcade.ts, src/lib/chiptuneAudio.ts, src/lib/exportTsx.ts, src/hooks/useReducedMotion.ts, src/components/SegmentedScoreDisplay.tsx, src/components/PixelSparkLayer.tsx, src/components/InitialsSelector.tsx, src/components/RetroArcadeScoreboard.tsx, src/components/StageCornerChrome.tsx, src/components/ControlsPopover.tsx, src/components/CodeDrawer.tsx, src/App.tsx, src/main.tsx, and src/index.css.
  - CRITICAL: Pin the outer bottom-right floating corner chrome container (holding the Mute toggle, Controls trigger/popover, and Code drawer trigger/slide-over) at fixed bottom-4 right-4 (16px inset) and ALWAYS put the exact HTML attribute data-vf-stage-chrome on that outer fixed wrapper so thumbnails and hover videos cleanly hide corner chrome while keeping it 100% interactive in the live demo.
  - CRITICAL: Keep the outer 100dvh studio viewport strictly pure uniform solid #110E1F with zero viewport-wide scanlines, ambient halo spills, or vignette edges! Any subtle CRT scanline texture MUST remain strictly clipped inside the recessed scoreboard screen bezel (`overflow-hidden`).
  - Craft authentic stepped-pixel visual geometry: crisp 2px pixel-step borders, hard offset drop shadows (`shadow-[0_4px_0_#...]`) that physically depress (`translate-y-[3px] shadow-[0_1px_0_#...]`) when pressing the 3 arcade push buttons, and zero blurry SaaS gradients.
  - Build src/components/SegmentedScoreDisplay.tsx as a razor-sharp 6-digit glowing 7-segment SVG/CSS arcade counter (`004250` initial score so the display opens vivid and alive on first load!) in luminous amber gold (`#FBBF24` with crisp localized glow) alongside a glowing electric cyan (`#22D3EE`) live Combo badge (`x1` -> `x4` -> `x8`) and mini segmented energy charge bar. Whenever score changes, smoothly roll the displayed digits upward over ~340ms via requestAnimationFrame (instant under prefers-reduced-motion).
  - Wire the 3 chunky tactile arcade push buttons cleanly: (1) 'SCORE +250' (amber-gold arcade key: adds `250 * combo` points, triggers amber/cyan pixel spark burst + floating `+250` / `+1000` pixel tag), (2) 'COMBO ×4' (electric cyan arcade key: boosts multiplier to `×4` (or cycles `×4` / `×8` on repeat press) with glowing cyan combo charge fill and rapid rising chiptune arpeggio), and (3) 'BONUS' (magenta-coral arcade key: awards a juicy `+1,500` stage bonus with celebratory multicolored stepped-pixel spark burst and 8-bit coin fanfare).
  - Build src/components/PixelSparkLayer.tsx as a lightweight localized SVG/Canvas stepped-pixel burst overlay strictly inside the score screen (`pointer-events-none overflow-hidden`): fires 14–20 crisp 4px×4px square pixel sparks in amber `#FBBF24`, cyan `#22D3EE`, and magenta `#F43F5E` along crisp stepped trajectories on every button hit (disabled cleanly under prefers-reduced-motion).
  - Include the interactive 3-letter arcade initials selector initialized to '[DEFAULT_INITIALS]' ('V', 'F', 'R') with crisp pixel up/down chevron buttons on each letter tile cycling A–Z (plus keyboard click focus), paired directly beside a live Top-3 Fictional Leaderboard strip ('1ST  KAI  012400', '2ND  ZED  008600', '3RD  VFR  004250' — dynamically re-ordering live as the player's score rises above 008600 and 012400 with a subtle 'NEW HI!' blinking pixel badge!).
  - Build src/lib/chiptuneAudio.ts using pure Web Audio API (zero external audio files, strictly gesture-gated on first user interaction): synthesize authentic 8-bit square-wave and triangle-wave arcade sounds — quick dual-tone coin ping (B5 -> E6 square) on 'SCORE +250', punchy 4-note ascending power-up arpeggio (C5-E5-G5-C6) on 'COMBO ×4', sparkly 6-note bonus fanfare on 'BONUS', crisp 8-bit menu blip (660Hz 24ms square) when cycling initials, and a celebratory rank-up chime when overtaking a leaderboard rival.
  - Keep RetroArcadeScoreboard.tsx cleanly decoupled from StageCornerChrome so the Code drawer exports a copy-ready standalone shadcn/Tailwind + React TypeScript snippet with 1-click Copy TSX.

## Variables
- [BRAND] — Fictional Retro Game Studio Name (default: "Pixelforge Works"). Invented arcade studio name used in the document title, cabinet eyebrow, and exported TSX header.
- [CABINET_TITLE] — Scoreboard Header Banner (default: "ARCADE HI-SCORE"). Stepped-pixel uppercase title rendered across the top bezel of the scoreboard.
- [DEFAULT_INITIALS] — Default 3-Letter Player Initials (default: "V F R"). Three space-separated uppercase letters pre-selected in the arcade initials picker.
- [STAGE_BADGE] — Compact Pixel Level Tag (default: "STAGE 01"). Short pixel stage indicator shown in the bezel header (zero calendar years).
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/retro-arcade-scoreboard-counter in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Twilight Arcade Void `#110E1F` — Default uniform 100dvh pure solid studio stage canvas
- Cabinet Bezel Plum `#1B1633` — Stepped-pixel outer scoreboard cabinet shell and corner chrome bar
- CRT Screen Deep `#0C0918` — Recessed score digit visor and leaderboard strip interior well
- Pixel Steel Border `#3A3166` — 2px stepped-pixel outer frame borders and inner divider rules
- Arcade Amber Digit `#FBBF24` — Primary glowing 7-segment score digits, 1st-place crown rank, and SCORE +250 key cap
- Electric Cyan Combo `#22D3EE` — Combo multiplier readout (x4), active player row highlight, and COMBO x4 key cap
- Neon Coral Bonus `#F43F5E` — BONUS tactile push button, pixel burst accent sparks, and NEW HI alert pill
- Phosphor Cream Ink `#F8FAFC` — High-contrast pixel labels, leaderboard initials, and button legends (>14:1 contrast)
- Muted Lavender HUD `#9B92C4` — Secondary stage tags, rank ordinals, and inactive initials chevrons (>6:1 contrast)

### Typography
- Arcade bezel heading, push button legends, initials tiles & rank tags: Silkscreen (OFL), weights 400/700
- Leaderboard scores, combo telemetry & exported TSX code: JetBrains Mono (OFL), weights 400/600/700
- Controls popover descriptions & Code drawer UI: Inter (OFL), weights 400/500/600

### Layout & motion
- Spacing: Full-bleed 100dvh centered flexbox studio stage presenting ONE stepped-pixel retro arcade scoreboard card over generous #110E1F twilight breathing room. Desktop card width clamp(500px, 46vw, 600px) with 22px bezel padding, prominent recessed 6-digit amber/cyan display visor, 3-column tactile push-button deck (SCORE +250, COMBO ×4, BONUS with >=48px button height), and a balanced bottom split pairing the 3-letter initials picker with the top-3 fictional leaderboard strip. Mobile 390x844 spans calc(100vw - 24px) with crisp responsive scaling, stacked initials/leaderboard split, and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Radius: Crisp stepped-pixel 2px–4px hard arcade corners across cabinet shell (4px), recessed display visor (2px), tactile 3D push buttons (4px with 4px solid bottom extrusion shadow), initials tiles (2px), and corner chrome bar (4px).
- Motion: Rolling segmented digits: score increments roll smoothly upward over 340ms via requestAnimationFrame while illuminating active LED segments.
- Motion: Physical arcade button press: pressing SCORE +250, COMBO ×4, or BONUS depresses the extruded keycap by 3px in 70ms and rebounds crisply on release.
- Motion: Stepped-pixel spark burst: every score trigger emits 14–20 crisp 4px square pixel sparks plus a rising +points pixel popup clipped cleanly inside the score visor.
- Motion: Live leaderboard overtake: passing rival thresholds re-orders the Top-3 strip immediately and flashes a crisp cyan 'NEW HI' highlight badge.
- Motion: Reduced-motion compliance: under prefers-reduced-motion: reduce, spark bursts pause, scanlines stay static, and scores update cleanly without rolling frames.
- Imagery: 100% pure code custom 7-segment SVG digits, stepped-pixel spark burst particles, localized CSS CRT micro-scanlines inside the visor, and Lucide icons — zero external sprites, audio files, or CDN fonts.

## Pages & Sections
### [BRAND] — Retro Arcade Scoreboard Counter (`index.html`)
1. **Twilight Arcade Studio Stage** — Full-viewport uniform solid twilight arcade canvas (#110E1F) with zero permanent navbar, zero marketing hero copy, zero sidebar, zero footer, and zero VibeFather credit text. Centers the singular Retro Arcade Scoreboard Counter with generous dark gallery whitespace.
   Layout: min-h-[100dvh] w-full bg-[#110E1F] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.
   Motion: Static uniform solid #110E1F twilight backdrop with zero edge scanlines or halo leaks.
2. **Pixel Cabinet Header & Glowing Segmented Score Visor** — Top bezel bar inside the #1B1633 cabinet displaying '[CABINET_TITLE]' beside '[STAGE_BADGE]' and a live '1UP' blinking status pip. Directly below sits the recessed #0C0918 CRT visor housing the 6-digit glowing amber 7-segment score readout (initialized to 004250), glowing electric cyan Combo multiplier badge ('COMBO ×1' / '×4' / '×8') with segmented charge meter, subtle interior scanlines, and the localized stepped-pixel spark burst canvas.
   Layout: flex flex-col gap-3.5.
   Motion: 340ms rolling 7-segment digit climb, localized 4px square pixel spark bursts, and floating +points pixel popup tags.
3. **Tactile Arcade Push Button Deck (SCORE +250, COMBO ×4, BONUS)** — Three chunky stepped-pixel arcade action keys spanning a 3-column horizontal deck: Amber 'SCORE +250', Electric Cyan 'COMBO ×4', and Neon Coral 'BONUS'. Each key features crisp pixel typography, solid 4px mechanical bottom extrusion, physical press travel, and instant 8-bit chiptune Web Audio synthesis.
   Layout: grid grid-cols-3 gap-2.5 sm:gap-3 my-4.
   Motion: 70ms physical keycap press compression (translateY +3px) synchronized with chiptune square-wave arpeggios and score bursts.
4. **Three-Letter Arcade Initials Selector & Top-3 Leaderboard Strip** — Lower split deck pairing an interactive 3-slot arcade initials picker (initialized to '[DEFAULT_INITIALS]', each tile flanked by crisp pixel up/down arrows cycling A–Z with audible menu blips) beside a recessed Top-3 fictional leaderboard strip ('1ST KAI 012400', '2ND ZED 008600', '3RD VFR 004250') that dynamically updates your initials and re-ranks live with a cyan highlight as your score overtakes rivals.
   Layout: grid grid-cols-1 sm:grid-cols-[auto_1fr] gap-3.5 pt-4 border-t-2 border-[#3A3166] items-stretch.
   Motion: Crisp tile letter snap and live leaderboard rank highlight pulse upon overtaking a rival score.
5. **Corner Stage Chrome Bar, Controls & Copyable TSX Drawer (data-vf-stage-chrome)** — Pinned strictly to fixed bottom-4 right-4 (16px inset) inside an outer fixed wrapper carrying the exact HTML attribute data-vf-stage-chrome. Collapsed by default as ONE stepped-pixel dark plum chrome bar (height 38px, border-2 border-[#3A3166], bg-[#1B1633]/95) containing three triggers: Chiptune Mute/Unmute (Volume2/VolumeX), 'Controls' (SlidersHorizontal), and 'Code' (Code2). Clicking 'Controls' opens a crisp pixel popover allowing toggling 'Visor Scanlines', toggling 'Pixel Sparks', and 'Reset Scoreboard'. Clicking 'Code' slides open a right-edge drawer displaying a clean, copyable shadcn/Tailwind + React TypeScript snippet (RetroArcadeScoreboard.tsx) with 1-click Copy TSX.
   Layout: Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.
   Motion: 160ms crisp pixel popover reveal and 220ms Code drawer slide-over; Escape and outside-click dismiss.

## Assets
- icon: lucide-react (ISC license) installed via npm for initials arrows, trophy badge, audio mute, and corner chrome (ChevronUp, ChevronDown, Trophy, Sparkles, Zap, RotateCcw, Volume2, VolumeX, SlidersHorizontal, Code2, Copy, Check, X).
- font: Self-hosted via @fontsource/silkscreen (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1), and @fontsource/inter (OFL-1.1) imported in src/main.tsx; zero external font requests.

## Don'ts
- Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Do NOT render any permanent top navbar, arcade website header, marketing hero copy, sidebar, or page footer outside the centered Retro Arcade Scoreboard Counter.
- Do NOT paint viewport-wide scanlines, glow halos, or vignette borders touching the edges of the #110E1F twilight canvas; keep the outer viewport strictly uniform solid #110E1F and clip scanlines/sparks strictly inside the score visor.
- Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Do NOT display any calendar years (e.g. 1984, 2024, 2025, 2026) or dates anywhere on the scoreboard.
- Do NOT reference trademarked arcade titles, console brands, or copyrighted retro characters (invent 100% original 3-letter fictional leaderboard handles).
- Do NOT load external audio files, sprite sheets, CDN fonts, or external network requests; synthesize 8-bit chiptune effects strictly via gesture-gated Web Audio API and bundle fonts locally with Vite base: './' and build.sourcemap: false.
- Do NOT allow horizontal overflow or clipped button labels at 390x844 mobile or 1440x900 desktop.
- Do NOT import demo chrome inside RetroArcadeScoreboard.tsx or the exported Copy TSX snippet.

---
— Prompt by VibeFather · https://vibefather.ai/t/retro-arcade-scoreboard-counter · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
