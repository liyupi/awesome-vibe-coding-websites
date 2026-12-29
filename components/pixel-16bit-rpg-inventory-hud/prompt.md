# Pixel 16-Bit RPG Inventory HUD

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform deep twilight canvas (#130F23) with zero permanent headers, navbars, hero copy, sidebars, or footers. Presents ONE crisp 16-bit pixel-art RPG hero status and inventory HUD featuring stepped pixel borders, an original 16x16 inline pixel-art hero portrait, live ATK/DEF/LCK stat pills, segmented animated HP/MP/XP bars, 12 interactive inventory slots populated with 10 bespoke inline pixel-art SVG items (crystal blade, ember potion, star compass, rune shield, mana flask, ancient scroll, frost dagger, aegis helm, sunstone ring, moonberry tart) plus 2 empty slots, click-to-equip and click-to-consume mechanics with floating stat-delta toasts, an inline rarity inspection panel/tooltip, and synthesized 8-bit chiptune Web Audio bleeps. Mute toggle, Controls popover, and copyable shadcn/Tailwind React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner pill marked with data-vf-stage-chrome.

- Audience: Indie game UI developers, creative frontend engineers, and designers crafting gamified dashboards, retro web toys, and playful 16-bit React components.
- Goal: Deliver an unmistakably crisp 16-bit RPG inventory HUD on a pure deep twilight studio stage that opens alive with partially depleted HP/MP/XP meters, equipped legendary gear, and an active item inspection readout so every slot click, equip swap, potion heal, and chiptune bleep feels immediately joyful and responsive.
- Tone: Nostalgic 16-bit console warmth, crisp integer pixel precision, jewel-bright RPG rarity accents, and playful tactile feedback.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: react (MIT), react-dom (MIT), lucide-react (ISC), tailwindcss (MIT), @fontsource/press-start-2p (OFL-1.1), @fontsource/silkscreen (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false }.
  - Import self-hosted @fontsource/press-start-2p (400), @fontsource/silkscreen (400, 700), and @fontsource/jetbrains-mono (500, 700) in src/main.tsx; zero external CDN fonts or links.
  - Organize cleanly into modular files: src/content.ts, src/types/rpg.ts, src/lib/pixelIcons.tsx, src/lib/chiptuneAudio.ts, src/lib/exportTsx.ts, src/hooks/useReducedMotion.ts, src/components/PixelStatBar.tsx, src/components/InventorySlot.tsx, src/components/ItemInspector.tsx, src/components/PixelRpgInventoryHud.tsx, src/components/StageCornerChrome.tsx, src/components/ControlsPopover.tsx, src/components/CodeDrawer.tsx, src/App.tsx, src/main.tsx, and src/index.css.
  - CRITICAL: Pin the outer bottom-right floating corner chrome container (holding the Mute toggle, Controls popover trigger, and Code drawer trigger) at fixed bottom-4 right-4 (16px inset) and ALWAYS place the exact HTML attribute data-vf-stage-chrome on that outer fixed wrapper so automated thumbnails and preview videos hide corner chrome cleanly while keeping it 100% interactive in the live demo.
  - Keep the outer 100dvh studio backdrop strictly uniform solid #130F23 with zero full-viewport starfields, scanlines, vignettes, or gradients touching viewport edges.
  - Craft 11 bespoke crisp pixel-art SVGs in src/lib/pixelIcons.tsx on an explicit 16x16 integer grid (viewBox='0 0 16 16', shapeRendering='crispEdges', only <rect> primitives, zero fuzzy gradients): Hero Portrait (armored astral knight helmet with cyan visor & gold crest) plus 10 distinct RPG items: Crystal Blade, Ember Potion, Star Compass, Rune Shield, Mana Flask, Ancient Scroll, Frost Dagger, Aegis Helm, Sunstone Ring, and Moonberry Tart.
  - Implement stepped 16-bit pixel borders in src/index.css using crisp layered integer box-shadow outlines (never rounded blurred glows) and crisp segmented HP (14 segments, #E8455A), MP (12 segments, #3AA6FF), and XP (14 segments, #F4B41B) progress bars with bright top-pixel highlight strips.
  - Pre-populate hero initial state so both equip and consume mechanics shine immediately: HP 155/220, MP 82/140, XP 820/1000, Lv. 18, base stats + equipped Crystal Blade (weapon), Rune Shield (armor), Star Compass (relic). Clicking a slot selects it and shows its rarity inspection card; clicking the primary action button (or double-clicking the slot) equips/unequips gear (auto-swapping same gear slot type and updating ATK/DEF/LCK live) or consumes stacked potions/scrolls (healing HP/MP, adding XP with automatic Level Up at >=1000 XP, decrementing count until empty) and spawns rising floating pixel stat-delta toasts (e.g. '+45 HP', '+14 ATK', 'LEVEL UP!').
  - Synthesize authentic 8-bit chiptune Web Audio bleeps in src/lib/chiptuneAudio.ts (zero external .mp3/.wav files): square-wave 660Hz->880Hz cursor select blip, crisp triad equip chime, bubbly ascending potion glug sweep, descending unequip tone, and triumphant 5-note arpeggio on Level Up — strictly initialized after first user gesture and controlled by the Mute toggle inside data-vf-stage-chrome.
  - Keep PixelRpgInventoryHud.tsx, PixelStatBar.tsx, InventorySlot.tsx, ItemInspector.tsx, pixelIcons.tsx, and chiptuneAudio.ts 100% decoupled from StageCornerChrome so the Code drawer's 1-click Copy TSX exports a clean standalone shadcn/Tailwind + React TypeScript snippet.

## Variables
- [BRAND] — Fictional Fantasy Guild or Game Title (default: "Starlight Forge"). Invented retro RPG studio or guild name shown in the page title and TSX header.
- [HERO_NAME] — Fictional Hero Name (default: "LYRA THORN"). Uppercase pixel hero name displayed beside the 16x16 hero portrait.
- [HERO_CLASS] — Hero Level & Class Title (default: "LV. 18 ASTRAL KNIGHT"). Short pixel class subtitle displayed under the hero name.
- [GOLD_COUNT] — Starting Coin Pouch Amount (default: "1,840 G"). Pixel gold coin readout displayed in the HUD header right badge.
- [PACK_TITLE] — Inventory Grid Section Label (default: "INVENTORY [10/12]"). Header label above the 12-slot pixel inventory grid (updates count dynamically).
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/pixel-16bit-rpg-inventory-hud in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Deep Twilight Stage `#130F23` — Default uniform 100dvh pure solid studio canvas
- Obsidian Slate Panel `#1E1836` — Primary 16-bit RPG HUD enclosure background
- Recessed Slot Well `#151029` — Inset pixel inventory slot and meter track cavity
- Twilight Pixel Border `#4B3F7A` — Stepped outer bevel frame and divider edges
- Pixel Ivory Ink `#F4F1FF` — Primary pixel headings, stat numbers, and item titles (>14:1 contrast)
- Muted Lavender Ink `#B3A8D6` — Item lore flavor copy, slot labels, and secondary cues (>6.8:1 contrast)
- Crimson Heart HP `#E8455A` — Segmented HP health bar fill and Ember Potion glow
- Cerulean Mana MP `#3AA6FF` — Segmented MP mana bar fill and Rare item rarity border
- Sunlit Gold XP `#F4B41B` — Segmented XP bar, Legendary rarity frame, equipped badge, and active slot reticle
- Astral Violet Epic `#B76BFF` — Epic rarity badge, Rune Shield trim, and magical accents
- Emerald Herb Uncommon `#3DE39A` — Uncommon item frame, positive stat delta toasts, and consume confirmation

### Typography
- Hero name, pixel HUD stamps & stat deltas: Press Start 2P (OFL), weights 400
- Item names, rarity tags, stat values & action buttons: Silkscreen (OFL), weights 400/700
- Readable item descriptions & TSX code drawer: JetBrains Mono (OFL), weights 500/700

### Layout & motion
- Spacing: Full-bleed 100dvh centered flexbox studio stage placing ONE crisp 16-bit RPG Inventory HUD dead-center over generous #130F23 twilight whitespace. Desktop HUD width clamp(460px, 38vw, 540px) with 18px-20px stepped-pixel internal padding, crisp 10px gap across the 4x3 inventory grid (each slot >= 56px x 56px on desktop, >= 48px on 390px mobile), and a clean integrated rarity inspection footer. Mobile 390x844 spans calc(100vw - 24px) with strictly 0px horizontal overflow. Outer bottom-right chrome pill pins at 16px inset (bottom-4 right-4).
- Radius: 0px strictly pixel-stepped corners across the HUD shell, inventory slots, segmented HP/MP/XP bars, action buttons, and pixel badges (stepped corner notches achieved via crisp box-shadow pixel art framing); 2px minimal pixel step on the bottom-right corner chrome pill.
- Motion: Segmented pixel meter fill animation: healing HP, refilling MP, or gaining XP steps crisply block-by-block across pixel segments with a 180ms bright flash pulse.
- Motion: Floating stat-delta toasts: equipping items or consuming potions emits crisp pixel floating badges ('+45 HP', '+18 ATK', 'LEVEL UP!') that rise 28px and fade cleanly over 900ms using stepped pixel motion.
- Motion: Active inventory reticle pulse: the selected slot displays bright sunlit-gold (#F4B41B) pixel corner brackets that subtly blink in a classic 2-step 16-bit cadence.
- Motion: Synthesized 8-bit chiptune Web Audio bleeps: square/triangle wave micro-arpeggios for slot select, equip, consume, and level-up, strictly user-gesture gated and toggleable inside data-vf-stage-chrome.
- Motion: Reduced-motion compliance: under prefers-reduced-motion: reduce, reticle blink and floating toast travel disable cleanly into crisp instant pixel updates.
- Imagery: 100% bespoke integer-grid inline pixel-art SVG illustrations (16x16 crispEdges rect artwork for the hero portrait and all 10 unique RPG items), stepped CSS pixel borders, and segmented pixel meters — zero external sprites, raster images, or URLs.

## Pages & Sections
### [BRAND] — Pixel 16-Bit RPG Inventory HUD (`index.html`)
1. **Pure Deep Twilight Studio Stage** — Full-viewport uniform solid deep twilight canvas (#130F23) with zero permanent navbar, zero hero title or marketing paragraph, zero sidebar, zero footer, and zero VibeFather credit text. Centers the singular 16-bit Pixel RPG Inventory HUD cleanly with generous studio margin.
   Layout: min-h-[100dvh] w-full bg-[#130F23] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.
   Motion: Static uniform solid #130F23 backdrop with zero perimeter starfields, vignettes, or scanlines.
2. **Hero Portrait, Core Stats & Animated HP/MP/XP Bars** — Top stepped-pixel band of the HUD displaying the bespoke 16x16 inline pixel-art hero portrait in a gold-trimmed frame beside '[HERO_NAME]', '[HERO_CLASS]', gold pouch '[GOLD_COUNT]', and live dynamic stat chips ('ATK', 'DEF', 'LCK' calculated from base stats + currently equipped items). Directly beneath sit three segmented animated pixel bars with tabular readouts: HP (#E8455A, starts 155/220), MP (#3AA6FF, starts 82/140), and XP (#F4B41B, starts 820/1000), anchored by a subtle floating stat-delta toast layer.
   Layout: Stepped pixel top header with portrait + identity row above a 3-row segmented bar stack and 3-column ATK/DEF/LCK stat pill strip separated by a 2px #362C5B pixel rule.
   Motion: Block-by-block segmented bar fill animation + rising floating pixel stat-delta toasts on equip/consume/level-up.
3. **12-Slot Interactive Pixel Inventory Grid** — Center 4x3 grid of 12 recessed pixel inventory slots (#151029 fill, rarity-coded inner pixel border, crisp 36px-40px rendered 16x16 crispEdges SVG item art). Ten slots contain bespoke items (Crystal Blade [Equipped], Ember Potion x3, Star Compass [Equipped], Rune Shield [Equipped], Mana Flask x2, Ancient Scroll x2, Frost Dagger, Aegis Helm, Sunstone Ring, Moonberry Tart x4) and two slots sit cleanly empty. Equipped items display a crisp gold 'E' pixel corner badge; consumables show bottom-right stack count ('x3'). Clicking selects a slot (highlighting with golden pixel corner brackets) and double-clicking immediately equips or consumes.
   Layout: grid grid-cols-4 gap-2.5 p-4 border-b-2 border-[#362C5B].
   Motion: 2-step blinking golden pixel reticle on active slot + crisp 1px pixel press depression on click.
4. **Rarity Inspection Panel & Equip/Consume Action Bar** — Integrated pixel inspection tray at the bottom of the HUD showing the currently inspected item (opens pre-selected on Ember Potion or Crystal Blade so visitors immediately see rich rarity inspection and an inviting action button). Displays enlarged pixel art preview, item title in rarity color, crisp rarity tag ('LEGENDARY' / 'EPIC' / 'RARE' / 'UNCOMMON' / 'COMMON'), concise 1-line lore note, exact stat modifier pills ('+45 HP' or 'ATK +18'), and a prominent stepped-pixel primary action button ('USE POTION' / 'EQUIP' / 'UNEQUIP') that triggers immediate state mutation, floating stat-delta toast, and 8-bit chiptune bleep.
   Layout: p-4 bg-[#18122E] flex items-center justify-between gap-3 flex-wrap sm:flex-nowrap.
   Motion: Crisp instant rarity accent swap and tactile stepped button press.
5. **Corner Stage Chrome Pill, Controls & Copyable TSX Drawer (data-vf-stage-chrome)** — Pinned strictly to fixed bottom-4 right-4 (16px inset) inside an outer fixed wrapper carrying the exact HTML attribute data-vf-stage-chrome. Collapsed by default as ONE minimal 16-bit dark pixel pill (height 38px, stepped #4B3F7A border, bg-[#1E1836]/95) containing three crisp triggers: 8-bit Audio Mute/Unmute button (Volume2/VolumeX), 'Controls' (SlidersHorizontal), and 'Code' (Code2). Clicking 'Controls' opens a compact pixel popover offering Stage Palette switcher (Deep Twilight #130F23, Dungeon Slate #0D131F, Tavern Ember #1B1318), quick simulation buttons ('Take Hit -35 HP' to test healing and 'Reset Pack'), and Sound toggle. Clicking 'Code' opens a right-edge slide-over drawer displaying a clean, copyable shadcn/Tailwind + React TypeScript snippet (PixelRpgInventoryHud.tsx) with 1-click Copy TSX.
   Layout: Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[292px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.
   Motion: Crisp 150ms popover pop and 220ms Code drawer slide-over; Escape and outside-click dismiss.

## Assets
- icon: 11 bespoke hand-crafted 16x16 integer-grid inline pixel-art SVG icons (Hero portrait + 10 RPG items) drawn in code in src/lib/pixelIcons.tsx, plus lucide-react (ISC license) for corner chrome utility icons (Volume2, VolumeX, SlidersHorizontal, Code2, Copy, Check, RotateCcw, X).
- font: Self-hosted via @fontsource/press-start-2p (OFL-1.1), @fontsource/silkscreen (OFL-1.1), and @fontsource/jetbrains-mono (OFL-1.1) imported in src/main.tsx; zero CDN font links.

## Don'ts
- Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Do NOT render any permanent top navbar, page title, game map, sidebars, marketing paragraphs, or footer outside the centered RPG HUD.
- Do NOT draw viewport-wide starfields, CRT scanlines, or radial gradients touching the outer #130F23 studio backdrop perimeter; keep the outer studio canvas strictly uniform solid #130F23.
- Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Do NOT reference any copyrighted video game franchises, real character names, or trademarked item names.
- Do NOT display any calendar dates or years anywhere in UI copy or lore.
- Do NOT load external sprite images, CDN fonts, or external .mp3/.wav audio files; draw all pixel art via inline crispEdges SVG and synthesize all 8-bit chiptune bleeps via Web Audio API with Vite base: './' and build.sourcemap: false.
- Do NOT initialize or play Web Audio before the first user pointer or keyboard gesture.
- Do NOT allow horizontal overflow at 390x844 mobile or 1440x900 desktop, and never hide the HUD behind scroll or IntersectionObserver opacity-0 gating.
- Do NOT import demo chrome inside PixelRpgInventoryHud.tsx or the exported Copy TSX snippet.

---
— Prompt by VibeFather · https://vibefather.ai/t/pixel-16bit-rpg-inventory-hud · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
