---
name: "Mobile Swipe Card Match Stack"
rounded: "full"
colors:
  studio_porcelain_canvas: "#F5F7FA"
  frosted_card_glass: "#FFFFFF"
  glass_hairline_slate: "#E2E8F0"
  deep_obsidian_ink: "#0F172A"
  graphite_muted: "#64748B"
  save_emerald: "#10B981"
  skip_coral: "#F43F5E"
  starlight_amber: "#F59E0B"
  coastal_cerulean: "#0EA5E9"
  terracotta_warmth: "#FB7185"
typography:
  card_titles_floating_kinetic_save_skip_star_stamps_and_deck_completion_heading: { family: "Plus Jakarta Sans Variable", weights: [600, 700, 800] }
  location_subtitles_vibe_chips_action_labels_and_stage_controls: { family: "Inter Variable", weights: [400, 500, 600] }
  match_score_percentages_card_stack_index_counters_and_tsx_css_code_snippets: { family: "JetBrains Mono Variable", weights: [500, 600] }
spacing: "Full-viewport centered zero-chrome bright studio stage (min-h-[100dvh] w-full flex flex-col items-center justify-center px-4 py-6 on 390px mobile, p-8 on 1440px desktop) with strict 0px horizontal overflow. Centered swipe stack assembly constrained to w-full max-w-[368px] featuring a compact frosted tally strip above a 344x444px (responsive w-full h-[436px]) depth-stacked card viewport with 32px bottom clearance for nested depth cards, directly above a 68px frosted tactile action dock with >=48px circular buttons."
radius: "Swipe cards 28px (rounded-[28px]), frosted inner caption overlay 20px (rounded-[20px]), kinetic SAVE/SKIP/STAR stamp badges 14px (rounded-[14px]), dock container full pill (9999px), action buttons full circle (9999px), vibe tags full pill (9999px), and corner Controls/Code pill full pill (9999px)."
---

# Mobile Swipe Card Match Stack — Design System

## Overview
A standalone, zero-chrome Mobile Physics Swipe Card Match Stack UI component for [BRAND] ('[DECK_LABEL]', leading with '[LEAD_CARD_TITLE]' · [LEAD_CARD_META]) centered cleanly on a bright studio canvas (#F5F7FA). Delivers 3-way pointer-drag angular rotation physics (Left = Skip, Right = Save, Up = Star), continuous kinetic floating Save/Skip/Star frosted stamps, a depth-scaled 3-card stack that smoothly promotes behind the active card, a tactile spring Rewind & directional action dock, and ONE compact floating Controls & Code pill strictly at fixed bottom-4 right-4 tagged with data-vf-stage-chrome.

- Audience: Mobile product designers, frontend interaction engineers, and playful consumer-app builders crafting physics-driven card decks and swipe-to-match experiences.
- Tone: Playful frosted daylight, modernist poster color richness, buoyant elastic spring physics, tactile gesture clarity, and effortless joy.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Studio Porcelain Canvas** `#F5F7FA` — Pure bright zero-chrome studio stage background letting the colorful playful card stack pop cleanly
- **Frosted Card Glass** `#FFFFFF` — Crisp white card perimeter frame, translucent frosted lower detail overlay (rgba(255,255,255,0.86)), and floating stamp pills
- **Glass Hairline Slate** `#E2E8F0` — 1px frosted card border, recessed counter pill stroke, and action dock halo rim
- **Deep Obsidian Ink** `#0F172A` — Card escape titles, match score digits, action tooltips, and high-contrast WCAG AAA labels
- **Graphite Muted** `#64748B` — Drive times, secondary vibe labels, card index telemetry, and inactive rewind state
- **Save Emerald** `#10B981` — Right-swipe SAVE floating stamp, heart/save dock accent, and saved tally dot
- **Skip Coral** `#F43F5E` — Left-swipe SKIP floating stamp, coral dismiss dock button, and playful sunset accents
- **Starlight Amber** `#F59E0B` — Upward-swipe STAR super-pick floating stamp, Rewind spring accent, and sunlit golden card highlights
- **Coastal Cerulean** `#0EA5E9` — Lead card geometric ocean/sky architectural artwork palette and cool ambient card reflection
- **Terracotta Warmth** `#FB7185` — Secondary playful coral-peach sunlit sky horizon gradient across the featured SVG card art

## Typography
- **Card titles, floating kinetic SAVE/SKIP/STAR stamps, and deck completion heading** — Plus Jakarta Sans Variable (OFL), weights 600/700/800. Self-host the font files.
- **Location subtitles, vibe chips, action labels, and stage controls** — Inter Variable (OFL), weights 400/500/600. Self-host the font files.
- **Match score percentages, card stack index counters, and TSX/CSS code snippets** — JetBrains Mono Variable (OFL), weights 500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport centered zero-chrome bright studio stage (min-h-[100dvh] w-full flex flex-col items-center justify-center px-4 py-6 on 390px mobile, p-8 on 1440px desktop) with strict 0px horizontal overflow. Centered swipe stack assembly constrained to w-full max-w-[368px] featuring a compact frosted tally strip above a 344x444px (responsive w-full h-[436px]) depth-stacked card viewport with 32px bottom clearance for nested depth cards, directly above a 68px frosted tactile action dock with >=48px circular buttons.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-drawn playful modernist architectural landscape SVG artwork across all 5 getaway cards (1: Opal Cliff Glasshouse in sunlit coral-peach & cerulean coast; 2: Pinecrest A-Frame Cabin in alpine amber & spruce; 3: Solis Adobe Courtyard in desert terracotta & lilac dusk; 4: Fjordside Boathouse in Nordic cobalt & seafoam mint; 5: Sunstone Vineyard Loft in warm honey & indigo), layered under frosted glass detail overlays with zero raster photos or external URLs.

## Shapes
- Border radius: Swipe cards 28px (rounded-[28px]), frosted inner caption overlay 20px (rounded-[20px]), kinetic SAVE/SKIP/STAR stamp badges 14px (rounded-[14px]), dock container full pill (9999px), action buttons full circle (9999px), vibe tags full pill (9999px), and corner Controls/Code pill full pill (9999px). (token: `full`)

## Components
- Zero-Chrome Bright Studio Stage (Full-viewport centered flex stage (min-h-[100dvh] w-full flex items-center justify-center overflow-x-hidden px-4 py-6 sm:p-8) framing ONLY the standalone swipe card match stack and its compact integrated tally pill + spring action dock (w-full max-w-[368px], strict 0px horizontal overflow at 390x844 and 1440x900).)
- Compact Frosted Deck Header Strip (Single compact horizontal frosted pill (h-10 px-3.5 rounded-full bg-white/85 backdrop-blur-xl border border-[#E2E8F0]) aligned flush with the 344px card width.)
- Depth-Scaled 3-Way Physics Swipe Card Stack (Relative 3D-layered card stage (`w-full h-[440px] relative select-none touch-none`) with the top card draggable (`cursor-grab active:cursor-grabbing`), bottom-anchored frosted detail sheet (`bg-white/88 backdrop-blur-xl rounded-[20px] p-4 m-3`), and the 2 nested background cards visibly peeking below by 14px and 28px.)
- Tactile Spring Rewind & Swipe Action Dock (Centered horizontal frosted dock (`inline-flex items-center gap-3.5 px-4 py-2.5 rounded-full bg-white/88 backdrop-blur-xl border border-[#E2E8F0] shadow-[0_12px_32px_rgba(15,23,42,0.08)]`) with Skip and Save slightly larger (`54px`) flanking Star (`48px`) and Rewind (`46px`).)
- Floating Corner Controls & Code Chrome (Outer wrapper strictly `fixed bottom-4 right-4 z-50` with `data-vf-stage-chrome`; upward-opening frosted glass drawers (`w-[324px]` for Controls, `w-[460px]` for Code, `max-w-[calc(100vw-32px)]`) with Escape and outside-click dismiss.)

## Do's and Don'ts
- Don't: Do NOT add any outer page header, hero title, navbar, marketing copy, description paragraph, or page footer outside the centered standalone swipe card match stack on the #F5F7FA canvas.
- Don't: Do NOT omit the data-vf-stage-chrome attribute on the fixed bottom-4 right-4 Controls/Code pill wrapper and its open drawers.
- Don't: Do NOT place 'Template by VibeFather' or any VibeFather credit directly on the #F5F7FA studio canvas; tuck the optional [CREDIT] link strictly inside the bottom footer of the Controls drawer.
- Don't: Do NOT draw a fake commercial smartphone bezel, notch, Dynamic Island, or mobile OS status bar around the swipe stack.
- Don't: Do NOT use test-harness labels or placeholder card text (such as 'Card 1', 'Swipe Demo', or 'Lorem ipsum'); keep every stay card vivid, specific, and authentic.
- Don't: Do NOT use any real travel, hospitality, dating, or booking brand names anywhere in copy, code, or comments.
- Don't: Do NOT display any calendar years, calendar dates, or wall-clock calendar timestamps anywhere on the frontend UI.
- Don't: Do NOT make external network requests, load stock photos or CDN fonts, or emit source maps in dist/; ensure smooth pointer-drag left/right/up physics and strict 0px horizontal overflow at 390x844 mobile and 1440x900 desktop.

## Motion
- Pointer drag on the top card drives live MotionValues (x, y) at 60fps; angular rotation maps dynamically from horizontal drag (-200px..200px -> -18deg..+18deg) weighted by vertical grab point so dragging the bottom edge tilts naturally opposite the top edge
- Kinetic SAVE (right), SKIP (left), and STAR (up) frosted stamps smoothly interpolate opacity (0 -> 1) and pop scale (0.78 -> 1.04) continuously as pointer drag approaches the commit threshold (default 105px horizontal or -95px upward)
- The two stacked depth cards behind (Card +1 at scale 0.94 / y +14px / rotate -1.6deg, Card +2 at scale 0.88 / y +28px / rotate +1.4deg) smoothly interpolate forward toward scale 1.0 / y 0px / rotate 0deg in real time as the active card drags away
- Committing a swipe (or clicking an action button / pressing ArrowLeft, ArrowRight, ArrowUp) launches the card cleanly off-stage along its velocity vector while promoting the next card with a buoyant Motion spring (default Playful: stiffness 360, damping 24, mass 0.9)
- Pressing the spring Rewind button (or Z key) animates the last swiped card back from its exit edge onto the top of the stack with a crisp spring overshoot and briefly rotates the rewind arrow counter-clockwise by -360deg
- All drag rotations, stamp pops, and stack promotions strictly honor prefers-reduced-motion: reduce with clean crossfade transitions

## Imagery
100% pure code-drawn playful modernist architectural landscape SVG artwork across all 5 getaway cards (1: Opal Cliff Glasshouse in sunlit coral-peach & cerulean coast; 2: Pinecrest A-Frame Cabin in alpine amber & spruce; 3: Solis Adobe Courtyard in desert terracotta & lilac dusk; 4: Fjordside Boathouse in Nordic cobalt & seafoam mint; 5: Sunstone Vineyard Loft in warm honey & indigo), layered under frosted glass detail overlays with zero raster photos or external URLs.

## Tone
Playful frosted daylight, modernist poster color richness, buoyant elastic spring physics, tactile gesture clarity, and effortless joy.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-swipe-card-match-stack · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
