---
name: "Pixel 16-Bit RPG Inventory HUD"
rounded: "none"
colors:
  deep_twilight_stage: "#130F23"
  obsidian_slate_panel: "#1E1836"
  recessed_slot_well: "#151029"
  twilight_pixel_border: "#4B3F7A"
  pixel_ivory_ink: "#F4F1FF"
  muted_lavender_ink: "#B3A8D6"
  crimson_heart_hp: "#E8455A"
  cerulean_mana_mp: "#3AA6FF"
  sunlit_gold_xp: "#F4B41B"
  astral_violet_epic: "#B76BFF"
  emerald_herb_uncommon: "#3DE39A"
typography:
  hero_name_pixel_hud_stamps_stat_deltas: { family: "Press Start 2P", weights: [400] }
  item_names_rarity_tags_stat_values_action_buttons: { family: "Silkscreen", weights: [400, 700] }
  readable_item_descriptions_tsx_code_drawer: { family: "JetBrains Mono", weights: [500, 700] }
spacing: "Full-bleed 100dvh centered flexbox studio stage placing ONE crisp 16-bit RPG Inventory HUD dead-center over generous #130F23 twilight whitespace. Desktop HUD width clamp(460px, 38vw, 540px) with 18px-20px stepped-pixel internal padding, crisp 10px gap across the 4x3 inventory grid (each slot >= 56px x 56px on desktop, >= 48px on 390px mobile), and a clean integrated rarity inspection footer. Mobile 390x844 spans calc(100vw - 24px) with strictly 0px horizontal overflow. Outer bottom-right chrome pill pins at 16px inset (bottom-4 right-4)."
radius: "0px strictly pixel-stepped corners across the HUD shell, inventory slots, segmented HP/MP/XP bars, action buttons, and pixel badges (stepped corner notches achieved via crisp box-shadow pixel art framing); 2px minimal pixel step on the bottom-right corner chrome pill."
---

# Pixel 16-Bit RPG Inventory HUD — Design System

## Overview
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform deep twilight canvas (#130F23) with zero permanent headers, navbars, hero copy, sidebars, or footers. Presents ONE crisp 16-bit pixel-art RPG hero status and inventory HUD featuring stepped pixel borders, an original 16x16 inline pixel-art hero portrait, live ATK/DEF/LCK stat pills, segmented animated HP/MP/XP bars, 12 interactive inventory slots populated with 10 bespoke inline pixel-art SVG items (crystal blade, ember potion, star compass, rune shield, mana flask, ancient scroll, frost dagger, aegis helm, sunstone ring, moonberry tart) plus 2 empty slots, click-to-equip and click-to-consume mechanics with floating stat-delta toasts, an inline rarity inspection panel/tooltip, and synthesized 8-bit chiptune Web Audio bleeps. Mute toggle, Controls popover, and copyable shadcn/Tailwind React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner pill marked with data-vf-stage-chrome.

- Audience: Indie game UI developers, creative frontend engineers, and designers crafting gamified dashboards, retro web toys, and playful 16-bit React components.
- Tone: Nostalgic 16-bit console warmth, crisp integer pixel precision, jewel-bright RPG rarity accents, and playful tactile feedback.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Deep Twilight Stage** `#130F23` — Default uniform 100dvh pure solid studio canvas
- **Obsidian Slate Panel** `#1E1836` — Primary 16-bit RPG HUD enclosure background
- **Recessed Slot Well** `#151029` — Inset pixel inventory slot and meter track cavity
- **Twilight Pixel Border** `#4B3F7A` — Stepped outer bevel frame and divider edges
- **Pixel Ivory Ink** `#F4F1FF` — Primary pixel headings, stat numbers, and item titles (>14:1 contrast)
- **Muted Lavender Ink** `#B3A8D6` — Item lore flavor copy, slot labels, and secondary cues (>6.8:1 contrast)
- **Crimson Heart HP** `#E8455A` — Segmented HP health bar fill and Ember Potion glow
- **Cerulean Mana MP** `#3AA6FF` — Segmented MP mana bar fill and Rare item rarity border
- **Sunlit Gold XP** `#F4B41B` — Segmented XP bar, Legendary rarity frame, equipped badge, and active slot reticle
- **Astral Violet Epic** `#B76BFF` — Epic rarity badge, Rune Shield trim, and magical accents
- **Emerald Herb Uncommon** `#3DE39A` — Uncommon item frame, positive stat delta toasts, and consume confirmation

## Typography
- **Hero name, pixel HUD stamps & stat deltas** — Press Start 2P (OFL), weights 400. Self-host the font files.
- **Item names, rarity tags, stat values & action buttons** — Silkscreen (OFL), weights 400/700. Self-host the font files.
- **Readable item descriptions & TSX code drawer** — JetBrains Mono (OFL), weights 500/700. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh centered flexbox studio stage placing ONE crisp 16-bit RPG Inventory HUD dead-center over generous #130F23 twilight whitespace. Desktop HUD width clamp(460px, 38vw, 540px) with 18px-20px stepped-pixel internal padding, crisp 10px gap across the 4x3 inventory grid (each slot >= 56px x 56px on desktop, >= 48px on 390px mobile), and a clean integrated rarity inspection footer. Mobile 390x844 spans calc(100vw - 24px) with strictly 0px horizontal overflow. Outer bottom-right chrome pill pins at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% bespoke integer-grid inline pixel-art SVG illustrations (16x16 crispEdges rect artwork for the hero portrait and all 10 unique RPG items), stepped CSS pixel borders, and segmented pixel meters — zero external sprites, raster images, or URLs.

## Shapes
- Border radius: 0px strictly pixel-stepped corners across the HUD shell, inventory slots, segmented HP/MP/XP bars, action buttons, and pixel badges (stepped corner notches achieved via crisp box-shadow pixel art framing); 2px minimal pixel step on the bottom-right corner chrome pill. (token: `none`)

## Components
- Pure Deep Twilight Studio Stage (min-h-[100dvh] w-full bg-[#130F23] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.)
- Hero Portrait, Core Stats & Animated HP/MP/XP Bars (Stepped pixel top header with portrait + identity row above a 3-row segmented bar stack and 3-column ATK/DEF/LCK stat pill strip separated by a 2px #362C5B pixel rule.)
- 12-Slot Interactive Pixel Inventory Grid (grid grid-cols-4 gap-2.5 p-4 border-b-2 border-[#362C5B].)
- Rarity Inspection Panel & Equip/Consume Action Bar (p-4 bg-[#18122E] flex items-center justify-between gap-3 flex-wrap sm:flex-nowrap.)
- Corner Stage Chrome Pill, Controls & Copyable TSX Drawer (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[292px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.)

## Do's and Don'ts
- Don't: Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Don't: Do NOT render any permanent top navbar, page title, game map, sidebars, marketing paragraphs, or footer outside the centered RPG HUD.
- Don't: Do NOT draw viewport-wide starfields, CRT scanlines, or radial gradients touching the outer #130F23 studio backdrop perimeter; keep the outer studio canvas strictly uniform solid #130F23.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Don't: Do NOT reference any copyrighted video game franchises, real character names, or trademarked item names.
- Don't: Do NOT display any calendar dates or years anywhere in UI copy or lore.
- Don't: Do NOT load external sprite images, CDN fonts, or external .mp3/.wav audio files; draw all pixel art via inline crispEdges SVG and synthesize all 8-bit chiptune bleeps via Web Audio API with Vite base: './' and build.sourcemap: false.
- Don't: Do NOT initialize or play Web Audio before the first user pointer or keyboard gesture.
- Don't: Do NOT allow horizontal overflow at 390x844 mobile or 1440x900 desktop, and never hide the HUD behind scroll or IntersectionObserver opacity-0 gating.
- Don't: Do NOT import demo chrome inside PixelRpgInventoryHud.tsx or the exported Copy TSX snippet.

## Motion
- Segmented pixel meter fill animation: healing HP, refilling MP, or gaining XP steps crisply block-by-block across pixel segments with a 180ms bright flash pulse.
- Floating stat-delta toasts: equipping items or consuming potions emits crisp pixel floating badges ('+45 HP', '+18 ATK', 'LEVEL UP!') that rise 28px and fade cleanly over 900ms using stepped pixel motion.
- Active inventory reticle pulse: the selected slot displays bright sunlit-gold (#F4B41B) pixel corner brackets that subtly blink in a classic 2-step 16-bit cadence.
- Synthesized 8-bit chiptune Web Audio bleeps: square/triangle wave micro-arpeggios for slot select, equip, consume, and level-up, strictly user-gesture gated and toggleable inside data-vf-stage-chrome.
- Reduced-motion compliance: under prefers-reduced-motion: reduce, reticle blink and floating toast travel disable cleanly into crisp instant pixel updates.

## Imagery
100% bespoke integer-grid inline pixel-art SVG illustrations (16x16 crispEdges rect artwork for the hero portrait and all 10 unique RPG items), stepped CSS pixel borders, and segmented pixel meters — zero external sprites, raster images, or URLs.

## Tone
Nostalgic 16-bit console warmth, crisp integer pixel precision, jewel-bright RPG rarity accents, and playful tactile feedback.

---
— Prompt by VibeFather · https://vibefather.ai/t/pixel-16bit-rpg-inventory-hud · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
