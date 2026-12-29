---
name: "Physics Card Deck Swipe Stack"
rounded: "full"
colors:
  warm_alabaster_studio: "#F5F2EC"
  archival_card_ivory: "#FFFDF9"
  stone_hairline: "#E5DFD5"
  espresso_ink: "#1C1917"
  warm_peat_muted: "#6B645C"
  forest_save_stamp: "#1E7E5A"
  terracotta_skip_stamp: "#C84B31"
  ochre_daylight: "#B87D28"
typography:
  editorial_card_titles_and_empty_deck_completion_heading: { family: "Fraunces", weights: [500, 600, 700] }
  card_descriptions_location_metadata_stamp_badges_and_compact_ui_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  card_deck_index_counter_01_07_metric_tags_and_tsx_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-viewport flex centering (min-h-dvh w-screen bg-[#F5F2EC] flex flex-col items-center justify-center px-4 py-6 overflow-hidden). The stacked card deck frame (356px x 468px on desktop, min(340px, calc(100vw - 2.25rem)) x 436px on mobile) sits centered with a 24px vertical gap above the compact tactile action bar. Internal card artwork panel has 12px outer inset inside the ivory cardstock frame, with 18px editorial footer padding below. Corner chrome sits strictly at fixed bottom-4 right-4 (16px inset)."
radius: "Generous tactile folio geometry: 26px outer card radius, 18px inner SVG artwork frame radius, 10px ink-stamp badge border radius, 9999px full circular radius on tactile Skip/Undo/Shuffle/Save buttons and corner Controls/Code pills, 20px on floating popovers."
---

# Physics Card Deck Swipe Stack — Design System

## Overview
A pure zero-chrome standalone spring-physics draggable and throwable Card Deck Swipe Stack UI component centered on a warm alabaster (#F5F2EC) studio canvas, featuring bespoke geometric architectural SVG cards, real pointer velocity throw-off, dynamic tilt, directional Save/Skip ink stamps, continuous stacked depth scaling, keyboard controls, instant Undo and Shuffle, optional Web Audio paper-flick synthesis, and collapsible bottom-right Controls and Code drawers.

- Audience: Interaction designers, frontend engineers, and product builders crafting tactile card triage, curation decks, onboarding flows, or editorial discovery UIs.
- Tone: Warm humanist editorial tactile craft: alabaster studio canvas (#F5F2EC), archival ivory card stock (#FFFDF9), crisp terracotta and forest-emerald ink stamps, responsive 60fps physical momentum.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Alabaster Studio** `#F5F2EC` — Pure uniform zero-chrome warm studio backdrop
- **Archival Card Ivory** `#FFFDF9` — Elevated tactile cardstock face and compact tactile action buttons
- **Stone Hairline** `#E5DFD5` — Crisp 1px cardstock edge highlight and recessed action dock border
- **Espresso Ink** `#1C1917` — Primary Fraunces card titles, active icons, and high-contrast labels
- **Warm Peat Muted** `#6B645C` — Location subtitles, architectural tags, and card index telemetry
- **Forest Save Stamp** `#1E7E5A` — Right-swipe SAVE ink stamp, save button accent, and directional edge highlight
- **Terracotta Skip Stamp** `#C84B31` — Left-swipe SKIP ink stamp, skip button accent, and warm architectural sun accent
- **Ochre Daylight** `#B87D28` — Secondary architectural illustration highlights and warm folio badges

## Typography
- **Editorial card titles and empty-deck completion heading** — Fraunces (OFL), weights 500/600/700. Self-host the font files.
- **Card descriptions, location metadata, stamp badges, and compact UI controls** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Card deck index counter (01 / 07), metric tags, and TSX code drawer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport flex centering (min-h-dvh w-screen bg-[#F5F2EC] flex flex-col items-center justify-center px-4 py-6 overflow-hidden). The stacked card deck frame (356px x 468px on desktop, min(340px, calc(100vw - 2.25rem)) x 436px on mobile) sits centered with a 24px vertical gap above the compact tactile action bar. Internal card artwork panel has 12px outer inset inside the ivory cardstock frame, with 18px editorial footer padding below. Corner chrome sits strictly at fixed bottom-4 right-4 (16px inset).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% original inline procedural SVG architectural illustrations — zero external photos, zero stock imagery, zero commercial brand silhouettes. Each of the 7 cards carries its own distinct layered geometric architectural print with subtle paper-grain SVG texture: (1) Solstice Bathhouse — sunlit timber colonnade reflected over still fjord water; (2) Vesper Observatory — rammed-earth parabolic dome against desert twilight; (3) Linden Glasshouse — arched cast-iron conservatory ribs and botanical silhouettes; (4) Kestrel Cliff Library — cantilevered stone reading terrace above horizon sea bands; (5) Cinder Courtyard — charred-cedar circular moon gate and calm reflecting pool; (6) Alabaster Studio — barrel-vaulted plaster atelier with diagonal skylight beam; (7) Ochre Wind Pavilion — sculpted curved travertine wall casting crisp architectural shadow.

## Shapes
- Border radius: Generous tactile folio geometry: 26px outer card radius, 18px inner SVG artwork frame radius, 10px ink-stamp badge border radius, 9999px full circular radius on tactile Skip/Undo/Shuffle/Save buttons and corner Controls/Code pills, 20px on floating popovers. (token: `full`)

## Components
- Pure Zero-Chrome Warm Alabaster Stage & Physics Card Stack (Fixed full-viewport centered canvas (min-h-dvh w-screen bg-[#F5F2EC] flex flex-col items-center justify-center px-4 py-6 overflow-hidden select-none). The relative card deck stage container maintains exact dimensions (w-[356px] max-w-[calc(100vw-2.25rem)] h-[468px] sm:h-[472px]) with perspective and visible overflow so thrown cards glide freely past the stack edge while the compact tactile action bar directly underneath remains anchored and balanced.)
- Corner Floating Controls & Code Chrome (Corner trigger pill group at fixed bottom-4 right-4 z-30 flex items-center gap-1.5 with data-vf-stage-chrome. Controls popover anchored cleanly above the bottom-right corner (fixed bottom-16 right-4 w-[316px] max-w-[calc(100vw-2rem)] z-40 rounded-2xl bg-[#FFFDF9]/92 backdrop-blur-xl border border-[#1C1917]/10 shadow-2xl p-4). Code modal centered or right-anchored with max-w-xl w-[calc(100vw-2rem)] max-h-[76dvh].)

## Do's and Don'ts
- Don't: No outer page header, navbar, hero headline, subtitle paragraph, feature grid, branding badges, or footer around the card stack — pure zero-chrome #F5F2EC warm alabaster stage only.
- Don't: No real dating, hospitality, travel, or software brand names anywhere in titles, copy, cards, presets, or code.
- Don't: No calendar dates, months, or years anywhere on the cards, metadata, or UI.
- Don't: No fake mobile phone frames, bezels, or hardware silhouettes around the card deck.
- Don't: Always place the Controls and Code corner pills and their floating drawers inside elements tagged with data-vf-stage-chrome at fixed bottom-4 right-4, and keep both drawers closed on initial load.
- Don't: Never allow text selection or browser drag-ghosts during pointer swipe gestures — use touch-action: none and user-select: none on draggable cards.
- Don't: No external network requests, CDN scripts or fonts, stock photographs, external audio files, analytics, or backend calls.
- Don't: No source maps in production build (build.sourcemap: false) and always configure Vite base: './'.
- Don't: Never start Web Audio before a user gesture or throw unhandled AudioContext errors in headless browsers.
- Don't: Ensure butter-smooth responsiveness and zero horizontal overflow at both 1440x900 desktop and 390x844 mobile with zero console errors.

## Motion
- Direct 60fps pointer tracking on the top card via MotionValue dragX/dragY with touch-action: none and zero text selection, producing dynamic rotation tilt proportional to horizontal displacement (default max ±16deg) plus subtle vertical grip pitch.
- Directional SAVE and SKIP ink stamps smoothly interpolate opacity (0 -> 1) and scale (0.82 -> 1.04) across horizontal drag progress (22px -> throwThreshold), accompanied by a soft emerald or terracotta ring highlight around the top card.
- Momentum throw-off exit: releasing when |dx| exceeds throwThreshold (default 115px) OR pointer flick velocity |vx| exceeds 420px/s launches the card off-screen along its drag trajectory with natural rotational spin and fade-out, triggering a soft Web Audio paper-flick sound.
- Buoyant spring recoil: releasing below threshold snaps the card back cleanly to center (x: 0, y: 0, rotate: 0) with spring stiffness 400 and damping 28.
- Continuous underlying stack depth interpolation: visible cards at stack depth 1, 2, and 3 sit at stepped scale (0.955, 0.91, 0.865), vertical offset (12px, 24px, 36px), and subtle organic alternating tilts (-2.6deg, +3.1deg, -1.9deg), continuously interpolating upward toward the next slot in real time as |dragX| increases.
- Programmatic button and keyboard swipes (Skip / Save) animate a realistic curved arc throw-off with stamp flash rather than abruptly removing the card; Undo flies the previously swiped card smoothly back in from its exit edge onto the top of the deck; Shuffle performs a crisp 320ms tactile card-fan scatter and re-stack.
- Respect prefers-reduced-motion: replace wide fling rotations and fan scatters with crisp 150ms crossfade shifts while keeping drag, button swipes, undo, and shuffle fully functional.

## Imagery
100% original inline procedural SVG architectural illustrations — zero external photos, zero stock imagery, zero commercial brand silhouettes. Each of the 7 cards carries its own distinct layered geometric architectural print with subtle paper-grain SVG texture: (1) Solstice Bathhouse — sunlit timber colonnade reflected over still fjord water; (2) Vesper Observatory — rammed-earth parabolic dome against desert twilight; (3) Linden Glasshouse — arched cast-iron conservatory ribs and botanical silhouettes; (4) Kestrel Cliff Library — cantilevered stone reading terrace above horizon sea bands; (5) Cinder Courtyard — charred-cedar circular moon gate and calm reflecting pool; (6) Alabaster Studio — barrel-vaulted plaster atelier with diagonal skylight beam; (7) Ochre Wind Pavilion — sculpted curved travertine wall casting crisp architectural shadow.

## Tone
Warm humanist editorial tactile craft: alabaster studio canvas (#F5F2EC), archival ivory card stock (#FFFDF9), crisp terracotta and forest-emerald ink stamps, responsive 60fps physical momentum.

---
— Prompt by VibeFather · https://vibefather.ai/t/physics-card-deck-swipe-stack · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
