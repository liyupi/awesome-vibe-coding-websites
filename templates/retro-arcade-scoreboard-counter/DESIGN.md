---
name: "Retro Arcade Scoreboard Counter"
rounded: "sm"
colors:
  twilight_arcade_void: "#110E1F"
  cabinet_bezel_plum: "#1B1633"
  crt_screen_deep: "#0C0918"
  pixel_steel_border: "#3A3166"
  arcade_amber_digit: "#FBBF24"
  electric_cyan_combo: "#22D3EE"
  neon_coral_bonus: "#F43F5E"
  phosphor_cream_ink: "#F8FAFC"
  muted_lavender_hud: "#9B92C4"
typography:
  arcade_bezel_heading_push_button_legends_initials_tiles_rank_tags: { family: "Silkscreen", weights: [400, 700] }
  leaderboard_scores_combo_telemetry_exported_tsx_code: { family: "JetBrains Mono", weights: [400, 600, 700] }
  controls_popover_descriptions_code_drawer_ui: { family: "Inter", weights: [400, 500, 600] }
spacing: "Full-bleed 100dvh centered flexbox studio stage presenting ONE stepped-pixel retro arcade scoreboard card over generous #110E1F twilight breathing room. Desktop card width clamp(500px, 46vw, 600px) with 22px bezel padding, prominent recessed 6-digit amber/cyan display visor, 3-column tactile push-button deck (SCORE +250, COMBO ×4, BONUS with >=48px button height), and a balanced bottom split pairing the 3-letter initials picker with the top-3 fictional leaderboard strip. Mobile 390x844 spans calc(100vw - 24px) with crisp responsive scaling, stacked initials/leaderboard split, and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4)."
radius: "Crisp stepped-pixel 2px–4px hard arcade corners across cabinet shell (4px), recessed display visor (2px), tactile 3D push buttons (4px with 4px solid bottom extrusion shadow), initials tiles (2px), and corner chrome bar (4px)."
---

# Retro Arcade Scoreboard Counter — Design System

## Overview
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform pure twilight arcade solid canvas (#110E1F) with zero permanent headers, navbars, hero marketing copy, sidebars, or footers. Presents ONE stepped-pixel retro arcade high-score & live combo counter widget featuring glowing segmented amber (#FBBF24) and electric cyan (#22D3EE) score digits with smooth rolling climb, a live combo multiplier meter, three chunky tactile arcade push buttons ('SCORE +250', 'COMBO ×4', 'BONUS') that fire crisp stepped-pixel spark bursts + floating pixel score popups, an interactive 3-letter arcade initials selector initialized to '[DEFAULT_INITIALS]' (click arrows to cycle A–Z per character slot), a live top-3 fictional leaderboard strip that dynamically sorts and highlights the player's rank as they overtake high scores, and authentic gesture-gated 8-bit chiptune Web Audio effects. Mute toggle, Controls popover (Scanline Micro-Texture inside bezel, Spark Burst toggle, Reset High Score), and copyable shadcn/Tailwind + React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Creative developers, indie game makers, and product designers crafting playful pixel-art score counters, gamified widgets, and chiptune Web Audio micro-interactions in React and Tailwind CSS.
- Tone: Crisp stepped-pixel arcade nostalgia, electric amber-and-cyan twilight contrast, tactile mechanical push-button snap, and playful 8-bit craft.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Twilight Arcade Void** `#110E1F` — Default uniform 100dvh pure solid studio stage canvas
- **Cabinet Bezel Plum** `#1B1633` — Stepped-pixel outer scoreboard cabinet shell and corner chrome bar
- **CRT Screen Deep** `#0C0918` — Recessed score digit visor and leaderboard strip interior well
- **Pixel Steel Border** `#3A3166` — 2px stepped-pixel outer frame borders and inner divider rules
- **Arcade Amber Digit** `#FBBF24` — Primary glowing 7-segment score digits, 1st-place crown rank, and SCORE +250 key cap
- **Electric Cyan Combo** `#22D3EE` — Combo multiplier readout (x4), active player row highlight, and COMBO x4 key cap
- **Neon Coral Bonus** `#F43F5E` — BONUS tactile push button, pixel burst accent sparks, and NEW HI alert pill
- **Phosphor Cream Ink** `#F8FAFC` — High-contrast pixel labels, leaderboard initials, and button legends (>14:1 contrast)
- **Muted Lavender HUD** `#9B92C4` — Secondary stage tags, rank ordinals, and inactive initials chevrons (>6:1 contrast)

## Typography
- **Arcade bezel heading, push button legends, initials tiles & rank tags** — Silkscreen (OFL), weights 400/700. Self-host the font files.
- **Leaderboard scores, combo telemetry & exported TSX code** — JetBrains Mono (OFL), weights 400/600/700. Self-host the font files.
- **Controls popover descriptions & Code drawer UI** — Inter (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh centered flexbox studio stage presenting ONE stepped-pixel retro arcade scoreboard card over generous #110E1F twilight breathing room. Desktop card width clamp(500px, 46vw, 600px) with 22px bezel padding, prominent recessed 6-digit amber/cyan display visor, 3-column tactile push-button deck (SCORE +250, COMBO ×4, BONUS with >=48px button height), and a balanced bottom split pairing the 3-letter initials picker with the top-3 fictional leaderboard strip. Mobile 390x844 spans calc(100vw - 24px) with crisp responsive scaling, stacked initials/leaderboard split, and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code custom 7-segment SVG digits, stepped-pixel spark burst particles, localized CSS CRT micro-scanlines inside the visor, and Lucide icons — zero external sprites, audio files, or CDN fonts.

## Shapes
- Border radius: Crisp stepped-pixel 2px–4px hard arcade corners across cabinet shell (4px), recessed display visor (2px), tactile 3D push buttons (4px with 4px solid bottom extrusion shadow), initials tiles (2px), and corner chrome bar (4px). (token: `sm`)

## Components
- Twilight Arcade Studio Stage (min-h-[100dvh] w-full bg-[#110E1F] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.)
- Pixel Cabinet Header & Glowing Segmented Score Visor (flex flex-col gap-3.5.)
- Tactile Arcade Push Button Deck (SCORE +250, COMBO ×4, BONUS) (grid grid-cols-3 gap-2.5 sm:gap-3 my-4.)
- Three-Letter Arcade Initials Selector & Top-3 Leaderboard Strip (grid grid-cols-1 sm:grid-cols-[auto_1fr] gap-3.5 pt-4 border-t-2 border-[#3A3166] items-stretch.)
- Corner Stage Chrome Bar, Controls & Copyable TSX Drawer (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.)

## Do's and Don'ts
- Don't: Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Don't: Do NOT render any permanent top navbar, arcade website header, marketing hero copy, sidebar, or page footer outside the centered Retro Arcade Scoreboard Counter.
- Don't: Do NOT paint viewport-wide scanlines, glow halos, or vignette borders touching the edges of the #110E1F twilight canvas; keep the outer viewport strictly uniform solid #110E1F and clip scanlines/sparks strictly inside the score visor.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Don't: Do NOT display any calendar years (e.g. 1984, 2024, 2025, 2026) or dates anywhere on the scoreboard.
- Don't: Do NOT reference trademarked arcade titles, console brands, or copyrighted retro characters (invent 100% original 3-letter fictional leaderboard handles).
- Don't: Do NOT load external audio files, sprite sheets, CDN fonts, or external network requests; synthesize 8-bit chiptune effects strictly via gesture-gated Web Audio API and bundle fonts locally with Vite base: './' and build.sourcemap: false.
- Don't: Do NOT allow horizontal overflow or clipped button labels at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT import demo chrome inside RetroArcadeScoreboard.tsx or the exported Copy TSX snippet.

## Motion
- Rolling segmented digits: score increments roll smoothly upward over 340ms via requestAnimationFrame while illuminating active LED segments.
- Physical arcade button press: pressing SCORE +250, COMBO ×4, or BONUS depresses the extruded keycap by 3px in 70ms and rebounds crisply on release.
- Stepped-pixel spark burst: every score trigger emits 14–20 crisp 4px square pixel sparks plus a rising +points pixel popup clipped cleanly inside the score visor.
- Live leaderboard overtake: passing rival thresholds re-orders the Top-3 strip immediately and flashes a crisp cyan 'NEW HI' highlight badge.
- Reduced-motion compliance: under prefers-reduced-motion: reduce, spark bursts pause, scanlines stay static, and scores update cleanly without rolling frames.

## Imagery
100% pure code custom 7-segment SVG digits, stepped-pixel spark burst particles, localized CSS CRT micro-scanlines inside the visor, and Lucide icons — zero external sprites, audio files, or CDN fonts.

## Tone
Crisp stepped-pixel arcade nostalgia, electric amber-and-cyan twilight contrast, tactile mechanical push-button snap, and playful 8-bit craft.

---
— Prompt by VibeFather · https://vibefather.ai/t/retro-arcade-scoreboard-counter · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
