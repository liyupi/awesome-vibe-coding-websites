# Mobile Swipe Card Match Stack

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A standalone, zero-chrome Mobile Physics Swipe Card Match Stack UI component for [BRAND] ('[DECK_LABEL]', leading with '[LEAD_CARD_TITLE]' · [LEAD_CARD_META]) centered cleanly on a bright studio canvas (#F5F7FA). Delivers 3-way pointer-drag angular rotation physics (Left = Skip, Right = Save, Up = Star), continuous kinetic floating Save/Skip/Star frosted stamps, a depth-scaled 3-card stack that smoothly promotes behind the active card, a tactile spring Rewind & directional action dock, and ONE compact floating Controls & Code pill strictly at fixed bottom-4 right-4 tagged with data-vf-stage-chrome.

- Audience: Mobile product designers, frontend interaction engineers, and playful consumer-app builders crafting physics-driven card decks and swipe-to-match experiences.
- Goal: Present one singular, museum-grade playful frosted-daylight mobile swipe card stack at authentic reusable proportions, opening directly with a vivid stacked 5-card deck ready to drag or tap, zero outer chrome, and instant TSX/CSS snippet export.
- Tone: Playful frosted daylight, modernist poster color richness, buoyant elastic spring physics, tactile gesture clarity, and effortless joy.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: motion (MIT), lucide-react (ISC), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource-variable/inter (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' }.
  - Import @fontsource-variable/plus-jakarta-sans, @fontsource-variable/inter, and @fontsource-variable/jetbrains-mono directly in src/main.tsx and map them in tailwind.config.ts.
  - Centralize all configurable defaults ([BRAND], [DECK_LABEL], [LEAD_CARD_TITLE], [LEAD_CARD_META], [LEAD_BADGE]), the 5 vibrant getaway cards (each with unique palette, authentic stay metrics, vibe tags, and bespoke SVG scene ID), physics presets (Playful, Snappy, Floaty), swipe threshold settings, and clean copyable TSX & CSS snippets inside src/content.ts.
  - Build 5 bespoke colorful modernist architectural landscape SVG scenes in src/components/CardSceneArt.tsx, the 3-way pointer-drag angular rotation & depth-stack card engine in src/components/SwipeCardDeck.tsx, the frosted spring Rewind/Skip/Star/Save action dock in src/components/SwipeActionDock.tsx, and the floating bottom-right Controls & Code chrome (tagged strictly with data-vf-stage-chrome) in src/components/StageControls.tsx.

## Variables
- [BRAND] — Invented getaway discovery brand (default: "Driftstay"). Fictional boutique weekend-escape app brand shown subtly in the compact top deck chip.
- [DECK_LABEL] — Curated stack header label (default: "Weekend Escapes"). Concise 2-3 word collection name displayed in the frosted top status strip.
- [LEAD_CARD_TITLE] — Top card featured escape title (default: "Opal Cliff Glasshouse"). Headline displayed on the first visible card in the swipe stack.
- [LEAD_CARD_META] — Top card location and rate (default: "Cedar Coast · 2h drive · $240/nt"). Concise fictional location, drive distance, and nightly price for the lead card.
- [LEAD_BADGE] — Top card match score badge (default: "96% Match"). Playful frosted highlight pill pinned at the top-right corner of the lead card.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-swipe-card-match-stack in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Studio Porcelain Canvas `#F5F7FA` — Pure bright zero-chrome studio stage background letting the colorful playful card stack pop cleanly
- Frosted Card Glass `#FFFFFF` — Crisp white card perimeter frame, translucent frosted lower detail overlay (rgba(255,255,255,0.86)), and floating stamp pills
- Glass Hairline Slate `#E2E8F0` — 1px frosted card border, recessed counter pill stroke, and action dock halo rim
- Deep Obsidian Ink `#0F172A` — Card escape titles, match score digits, action tooltips, and high-contrast WCAG AAA labels
- Graphite Muted `#64748B` — Drive times, secondary vibe labels, card index telemetry, and inactive rewind state
- Save Emerald `#10B981` — Right-swipe SAVE floating stamp, heart/save dock accent, and saved tally dot
- Skip Coral `#F43F5E` — Left-swipe SKIP floating stamp, coral dismiss dock button, and playful sunset accents
- Starlight Amber `#F59E0B` — Upward-swipe STAR super-pick floating stamp, Rewind spring accent, and sunlit golden card highlights
- Coastal Cerulean `#0EA5E9` — Lead card geometric ocean/sky architectural artwork palette and cool ambient card reflection
- Terracotta Warmth `#FB7185` — Secondary playful coral-peach sunlit sky horizon gradient across the featured SVG card art

### Typography
- Card titles, floating kinetic SAVE/SKIP/STAR stamps, and deck completion heading: Plus Jakarta Sans Variable (OFL), weights 600/700/800
- Location subtitles, vibe chips, action labels, and stage controls: Inter Variable (OFL), weights 400/500/600
- Match score percentages, card stack index counters, and TSX/CSS code snippets: JetBrains Mono Variable (OFL), weights 500/600

### Layout & motion
- Spacing: Full-viewport centered zero-chrome bright studio stage (min-h-[100dvh] w-full flex flex-col items-center justify-center px-4 py-6 on 390px mobile, p-8 on 1440px desktop) with strict 0px horizontal overflow. Centered swipe stack assembly constrained to w-full max-w-[368px] featuring a compact frosted tally strip above a 344x444px (responsive w-full h-[436px]) depth-stacked card viewport with 32px bottom clearance for nested depth cards, directly above a 68px frosted tactile action dock with >=48px circular buttons.
- Radius: Swipe cards 28px (rounded-[28px]), frosted inner caption overlay 20px (rounded-[20px]), kinetic SAVE/SKIP/STAR stamp badges 14px (rounded-[14px]), dock container full pill (9999px), action buttons full circle (9999px), vibe tags full pill (9999px), and corner Controls/Code pill full pill (9999px).
- Motion: Pointer drag on the top card drives live MotionValues (x, y) at 60fps; angular rotation maps dynamically from horizontal drag (-200px..200px -> -18deg..+18deg) weighted by vertical grab point so dragging the bottom edge tilts naturally opposite the top edge
- Motion: Kinetic SAVE (right), SKIP (left), and STAR (up) frosted stamps smoothly interpolate opacity (0 -> 1) and pop scale (0.78 -> 1.04) continuously as pointer drag approaches the commit threshold (default 105px horizontal or -95px upward)
- Motion: The two stacked depth cards behind (Card +1 at scale 0.94 / y +14px / rotate -1.6deg, Card +2 at scale 0.88 / y +28px / rotate +1.4deg) smoothly interpolate forward toward scale 1.0 / y 0px / rotate 0deg in real time as the active card drags away
- Motion: Committing a swipe (or clicking an action button / pressing ArrowLeft, ArrowRight, ArrowUp) launches the card cleanly off-stage along its velocity vector while promoting the next card with a buoyant Motion spring (default Playful: stiffness 360, damping 24, mass 0.9)
- Motion: Pressing the spring Rewind button (or Z key) animates the last swiped card back from its exit edge onto the top of the stack with a crisp spring overshoot and briefly rotates the rewind arrow counter-clockwise by -360deg
- Motion: All drag rotations, stamp pops, and stack promotions strictly honor prefers-reduced-motion: reduce with clean crossfade transitions
- Imagery: 100% pure code-drawn playful modernist architectural landscape SVG artwork across all 5 getaway cards (1: Opal Cliff Glasshouse in sunlit coral-peach & cerulean coast; 2: Pinecrest A-Frame Cabin in alpine amber & spruce; 3: Solis Adobe Courtyard in desert terracotta & lilac dusk; 4: Fjordside Boathouse in Nordic cobalt & seafoam mint; 5: Sunstone Vineyard Loft in warm honey & indigo), layered under frosted glass detail overlays with zero raster photos or external URLs.

## Pages & Sections
### [BRAND] — Mobile Swipe Card Match Stack (`index.html`)
1. **Zero-Chrome Bright Studio Stage** — Pure clean bright studio canvas (#F5F7FA) with a whisper-soft playful pastel ambient halo directly behind the centered card stack and strict zero outer clutter: zero page title, zero navbar, zero marketing paragraphs, zero fake smartphone hardware bezel/notch/status bar, and zero page footer.
   Layout: Full-viewport centered flex stage (min-h-[100dvh] w-full flex items-center justify-center overflow-x-hidden px-4 py-6 sm:p-8) framing ONLY the standalone swipe card match stack and its compact integrated tally pill + spring action dock (w-full max-w-[368px], strict 0px horizontal overflow at 390x844 and 1440x900).
   Motion: Subtle 280ms ambient aura tint subtly echoing Emerald on Save, Coral on Skip, or Amber on Star.
2. **Compact Frosted Deck Header Strip** — Refined minimal frosted pill cleanly nested right above the card stack displaying [BRAND]'s tiny geometric mark, collection name '[DECK_LABEL]', live card position counter (e.g. '1 / 5'), and compact tabular Saved & Starred dot counters so swipes give immediate gratifying feedback without adding page chrome.
   Layout: Single compact horizontal frosted pill (h-10 px-3.5 rounded-full bg-white/85 backdrop-blur-xl border border-[#E2E8F0]) aligned flush with the 344px card width.
   Motion: Subtle 180ms spring scale pop on the Saved or Starred counter badge whenever incremented.
3. **Depth-Scaled 3-Way Physics Swipe Card Stack** — The centerpiece 5-card interactive deck opening with 3 visible depth-scaled cards nested crisply behind each other so the 3D stack feel is immediately unmistakable on first load:
1. **'[LEAD_CARD_TITLE]'** — '[LEAD_CARD_META]', '[LEAD_BADGE]', tags `Ocean Deck`, `Wood Stove`, `Stargazing`, sunlit coastal glasshouse SVG art.
2. **'Pinecrest Cedar A-Frame'** — 'Timberline Ridge · 90m drive · $195/nt', '94% Match', tags `Cedar Sauna`, `Forest Trail`, `Fireplace`, alpine amber & pine SVG art.
3. **'Solis Adobe Courtyard'** — 'Red Mesa · 3h drive · $215/nt', '92% Match', tags `Plunge Pool`, `Desert Sky`, `Clay Patio`, terracotta & warm sunset SVG art.
4. **'Fjordside Boathouse'** — 'Harbor Cove · 2h drive · $260/nt', '95% Match', tags `Kayak Dock`, `Glass Roof`, `Quiet Cove`, cerulean & seafoam SVG art.
5. **'Sunstone Vineyard Loft'** — 'Golden Valley · 75m drive · $230/nt', '91% Match', tags `Terrace View`, `Vinyl Deck`, `Sunrise`, honey-gold & twilight SVG art.
Dragging left/right/up tilts smoothly with real angular physics and stamps tilted frosted **`SKIP`**, **`SAVE`**, or **`STAR`** badges across the top card. Swiping all 5 cards reveals a joyful frosted completion card showing Saved & Starred mini-chips and a crisp **`Shuffle & Restart Deck`** spring button.
   Layout: Relative 3D-layered card stage (`w-full h-[440px] relative select-none touch-none`) with the top card draggable (`cursor-grab active:cursor-grabbing`), bottom-anchored frosted detail sheet (`bg-white/88 backdrop-blur-xl rounded-[20px] p-4 m-3`), and the 2 nested background cards visibly peeking below by 14px and 28px.
   Motion: 60fps MotionValue drag-to-rotation mapping, continuous stamp opacity/scale interpolation, live background-card depth promotion, and velocity-projected fling exit.
4. **Tactile Spring Rewind & Swipe Action Dock** — Floating frosted-glass circular action bar centered cleanly beneath the card stack containing four distinct >=48px tactile spring buttons: **Rewind** (amber circular button with live undo badge that smoothly swooshes the last dismissed card back onto the stack), **Skip** (coral X button), **Star** (amber-gold star Super Pick button triggering an upward fling), and **Save** (emerald heart/bookmark button triggering a right fling). Also supports keyboard `ArrowLeft`, `ArrowRight`, `ArrowUp`, and `Z` (Rewind) when no drawer is open.
   Layout: Centered horizontal frosted dock (`inline-flex items-center gap-3.5 px-4 py-2.5 rounded-full bg-white/88 backdrop-blur-xl border border-[#E2E8F0] shadow-[0_12px_32px_rgba(15,23,42,0.08)]`) with Skip and Save slightly larger (`54px`) flanking Star (`48px`) and Rewind (`46px`).
   Motion: Tactile whileTap spring compress (`scale: 0.90`), hover lift (`scale: 1.07`), and counter-clockwise -360deg icon spin when Rewind pops a card back.
5. **Floating Corner Controls & Code Chrome** — ONE compact frosted-light floating dual-action pill (`Controls` and `Code`) pinned strictly at `fixed bottom-4 right-4 z-50` with the mandatory HTML attribute `data-vf-stage-chrome` on its outer wrapper AND open popover drawers so automated thumbnail and hover-video captures auto-hide all chrome and crop cleanly to the pure swipe stack. The `Controls` drawer lets users trigger directional swipes (`Skip` / `Star` / `Save` / `Rewind`), switch Spring Physics (`Playful` / `Snappy` / `Floaty`), adjust Max Tilt Angle (`10deg` / `18deg` / `26deg`), toggle Depth Fan Angle (`Subtle` / `Playful`), reset the entire deck, and access the subtle `[CREDIT]` link (`"Template by VibeFather"` -> `https://vibefather.ai/t/mobile-swipe-card-match-stack`) tucked strictly inside the bottom of the Controls drawer (NEVER on the studio canvas). The `Code` drawer offers tabbed `TSX` and `CSS` reusable component snippets with one-click Copy confirmation.
   Layout: Outer wrapper strictly `fixed bottom-4 right-4 z-50` with `data-vf-stage-chrome`; upward-opening frosted glass drawers (`w-[324px]` for Controls, `w-[460px]` for Code, `max-w-[calc(100vw-32px)]`) with Escape and outside-click dismiss.
   Motion: 180ms spring scale/fade expansion anchored at bottom-right.

## Assets
- icon: Use lucide-react (ISC license) for crisp 1.85px stroke rotate-ccw, x, star, heart, map-pin, sparkles, sliders-horizontal, code-2, copy, check, and shuffle icons.
- image: Draw all 5 vibrant modernist architectural landscape card illustrations purely in React/SVG with layered gradients, crisp geometric sun/mountain/cabin/coast silhouettes, and soft glass sheen overlays — zero external raster images or URLs.
- font: Self-host Plus Jakarta Sans Variable, Inter Variable, and JetBrains Mono Variable via @fontsource-variable npm packages bundled directly into dist/.

## Don'ts
- Do NOT add any outer page header, hero title, navbar, marketing copy, description paragraph, or page footer outside the centered standalone swipe card match stack on the #F5F7FA canvas.
- Do NOT omit the data-vf-stage-chrome attribute on the fixed bottom-4 right-4 Controls/Code pill wrapper and its open drawers.
- Do NOT place 'Template by VibeFather' or any VibeFather credit directly on the #F5F7FA studio canvas; tuck the optional [CREDIT] link strictly inside the bottom footer of the Controls drawer.
- Do NOT draw a fake commercial smartphone bezel, notch, Dynamic Island, or mobile OS status bar around the swipe stack.
- Do NOT use test-harness labels or placeholder card text (such as 'Card 1', 'Swipe Demo', or 'Lorem ipsum'); keep every stay card vivid, specific, and authentic.
- Do NOT use any real travel, hospitality, dating, or booking brand names anywhere in copy, code, or comments.
- Do NOT display any calendar years, calendar dates, or wall-clock calendar timestamps anywhere on the frontend UI.
- Do NOT make external network requests, load stock photos or CDN fonts, or emit source maps in dist/; ensure smooth pointer-drag left/right/up physics and strict 0px horizontal overflow at 390x844 mobile and 1440x900 desktop.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-swipe-card-match-stack · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
