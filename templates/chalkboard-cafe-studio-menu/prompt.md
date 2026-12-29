# Chalkboard Cafe & Studio Menu

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A tactile matte slate blackboard artisan bakery and espresso house website for [BRAND] in [CAFE_NEIGHBORHOOD]. Crafted on deep chalkboard slate (#1B211E) textured with procedural chalk dust and framed with warm oak ledges (#6B4C35), it combines dusty chalk white (#F4F2EA), butter pastel chalk (#FDE68A), coral chalk (#FCA5A5), and sky chalk (#93C5FD), hand-drawn SVG chalk botanical dividers and coffee illustrations, a filterable interactive daily pastry and pour-over menu board with live café order slip, a single-origin brew bar guide, and an interactive mini chalk-doodle canvas corner where visitors draw with white, yellow, pink, and sky chalk sticks and export their drawing as PNG.

- Audience: Independent coffee roasters, neighborhood bakeries, artisan cafes, pop-up studio kitchens, and designers seeking a joyful, tactile hand-drawn chalkboard web experience.
- Goal: Capture the unmistakable warmth of an artisan café blackboard—combining effortlessly scannable pastel-chalk menu hierarchy with a genuinely fun hands-on chalk drawing wall.
- Tone: Warm, neighborly, tactile, and handmade—specific pastry fillings, single-origin tasting notes, brew ratios, and inviting café charm with zero corporate filler and zero calendar years.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/fredericka-the-great (OFL-1.1), @fontsource/kalam (OFL-1.1), @fontsource/nunito (OFL-1.1), @fontsource/space-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build: { sourcemap: false }, and both @tailwindcss/vite and @vitejs/plugin-react.
  - Import @fontsource/fredericka-the-great (400), @fontsource/kalam (400, 700), @fontsource/nunito (400, 600, 700), and @fontsource/space-mono (400, 700) directly in src/main.tsx so every font is self-hosted in dist/ with zero external font requests.
  - Craft procedural matte slate blackboard dust grain and subtle smudged eraser-cloud textures in src/index.css using pure CSS radial gradients and inline data-URI SVG feTurbulence filters—never external bitmap files—plus warm oak tray border styles (.chalk-oak-frame) and sketchy dashed chalk dividers.
  - Build a tactile chalk brush engine in src/lib/chalkCanvas.ts using HTML5 Canvas: stamp multi-grain dry chalk micro-particles along interpolated pointer/touch paths for dusty white (#F4F2EA), butter yellow (#FDE68A), coral pink (#FCA5A5), and sky blue (#93C5FD), pre-render a charming cafe starter sketch on mount so the slate wall looks inhabited immediately, and support Undo, Wipe Dust, Restore Sketch, and clean local PNG download.
  - Centralize all bakery pastries, pour-over coffees, brew guides, daily board specials, and starter doodle presets in src/content.ts, persisting the visitor's Café Tray order slip in localStorage.

## Variables
- [BRAND] — Fictional artisan bakery and espresso house name (default: "Slate & Crumb Roasters"). Fictional chalkboard bakery and coffee roastery name.
- [TAGLINE] — Hero chalkboard cafe welcome sentence (default: "Small-batch pour-overs, flaky laminated sourdough pastries, and hand-lettered daily specials written fresh on matte slate."). Warm single sentence placed under the Fredericka the Great display title.
- [CAFE_NEIGHBORHOOD] — Fictional neighborhood street address (default: "Linden Lane · Corner No. 18"). Fictional neighborhood street for eyebrow and cafe footer.
- [PRIMARY_CTA] — Primary header and hero action button (default: "See Today's Menu"). Smoothly scrolls to the interactive daily pastry and pour-over chalkboard menu.
- [CAFE_EMAIL] — Fictional bakery contact email (default: "hello@slate-and-crumb.example"). Use a fictional .example domain.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/chalkboard-cafe-studio-menu in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Chalkboard Slate `#1B211E` — Primary tactile matte green-charcoal blackboard canvas softly dusted with procedural chalk grain
- Deep Slate Well `#141917` — Recessed menu panels, interactive chalk-doodle board surface, and closing cafe footer
- Dusty Chalk White `#F4F2EA` — Primary hand-lettered headings, menu items, chalk borders, and white drawing stick (WCAG AAA on #1B211E)
- Soft Slate Dust `#B8C0BA` — Readable ingredient tasting notes, brew timings, and subtle chalk divider strokes (WCAG AA on #1B211E)
- Butter Pastel Chalk `#FDE68A` — Morning viennoiserie badges, highlighted chalkboard prices, daily specials, and yellow chalk stick
- Coral Pastel Chalk `#FCA5A5` — Seasonal fruit tarts, house signature espresso tags, botanical berries, and pink chalk stick
- Sky Pastel Chalk `#93C5FD` — Single-origin pour-over & iced coffee badges, origin notes, and sky-blue chalk stick
- Warm Oak Ledge `#6B4C35` — Wooden cafe chalkboard trim, A-frame plaque bezel, and physical chalk-tray shelf beneath the canvas

### Typography
- Sketched Chalkboard Display: Fredericka the Great (OFL), weights 400
- Hand-Lettered Menu Accents & Callouts: Kalam (OFL), weights 400/700
- Clean Cafe Descriptions & Notes: Nunito (OFL), weights 400/600/700
- Prices, Ratios & Grind Weights: Space Mono (OFL), weights 400/700

### Layout & motion
- Spacing: Hand-balanced café menu layout inside max-w-[1320px] separated by bespoke inline SVG chalk botanical garlands and dashed chalk rules, with 22px–28px board padding and 64px–84px desktop section rhythm (44px on 390px mobile).
- Radius: Organic hand-cut cafe framing: 14px–18px softly beveled oak-trimmed chalkboard plaques, sketchy hand-drawn pill tabs, and rounded physical chalk-stick buttons.
- Motion: Gentle chalk-dust hover glow and slight hand-drawn tilt (-1deg to +1deg) on café special badges and chalk-stick selectors.
- Motion: Smooth live dry-chalk particle rendering at 60fps on the interactive doodle canvas across mouse and touch pointer input.
- Motion: Crisp category filter transitions on the daily chalkboard menu and tactile item bounce when pinning drinks or pastries onto the Café Order Slip.
- Motion: All sections render visible on initial paint (never gated on opacity: 0 or clip-path reveal traps), and prefers-reduced-motion removes steam-curl loops and hover tilts while keeping every menu filter and chalk brush responsive.
- Imagery: 100% bespoke code-crafted chalkboard artwork: procedural matte slate dust surface texture, hand-drawn inline SVG chalk botanical dividers (rosemary sprigs, coffee cherries, wheat stalks), chalk line-art pour-over carafe and croissant illustrations, and a live interactive HTML5 Canvas dry-chalk doodle wall with PNG export—zero external images or paid raster generation.

## Pages & Sections
### Chalkboard Cafe & Studio Menu (`index.html`)
1. **Chalk-Lettered Cafe Header** — Tactile matte slate sticky header (#1B211E/95 framed below by a sketchy hand-drawn SVG chalk underline). Left side pairs an inline chalk-drawn SVG steaming espresso cup and wheat sprig mark with [BRAND] in Fredericka the Great. Center offers 4 Kalam/Nunito anchor links ('Daily Board', 'Brew Bar', 'Chalk Corner', 'Visit Cafe'). Right side displays a warm butter-chalk status chip ('FRESH FROM THE DECK OVEN'), a live interactive 'Tray (N)' badge showing items pinned from the menu board, and a dusty-white chalk-framed CTA ([PRIMARY_CTA]).
   Layout: Sticky 74px matte-slate navigation bar inside max-w-[1320px]; collapses gracefully into a slate mobile drawer at 390px while keeping brand and Tray count immediately visible with zero horizontal overflow.
   Motion: Subtle hand-drawn underline draw-in on nav hover and gentle badge pop when adding a pastry to the tray.
2. **Hero Cafe Blackboard & Daily Special Plaque** — Inviting neighborhood espresso-house opening set directly on matte dusted chalkboard slate (#1B211E) with inline SVG hand-drawn chalk coffee-leaf flourishes in the corners. Left column (7 cols) displays a Kalam butter-chalk eyebrow ('ARTISAN BAKERY & ESPRESSO HOUSE · [CAFE_NEIGHBORHOOD]'), bold sketched Fredericka the Great headline ('Fresh Slate, Slow Pour-Overs & Warm Pastries'), [TAGLINE] in clear Nunito, primary butter-chalk CTA ([PRIMARY_CTA]) beside a chalk-outlined secondary button ('Draw on the Chalk Wall'), and 3 pastel-chalk cafe pillars ('Single-Origin V60' in #93C5FD, '36-Hr Sourdough Laminate' in #FDE68A, 'Small-Batch House Roast' in #FCA5A5). Right column (5 cols) presents an oak-bezeled **Today's Chalkboard A-Frame Plaque** (#141917 framed by #6B4C35 warm oak) containing an intricate chalk line-art inline SVG of a glass pour-over carafe, flaky croissant, and curling steam lines, paired with an interactive 'Morning Bake / Afternoon Pour' chalk toggle that swaps the featured daily pairing, price, and tasting notes live.
   Layout: 12-column cozy cafe split (7 cols expressive chalk typography / 5 cols oak-trimmed interactive chalk special plaque) inside max-w-[1320px]; stacks cleanly at 390px mobile with full-width framed plaque.
   Motion: Gentle curling chalk-steam SVG animation (paused under prefers-reduced-motion) and smooth fade when toggling Morning vs Afternoon special.
3. **Interactive Daily Pastry & Pour-Over Menu Board** — The centerpiece tactile café menu board (#menu-board), crowned by a full-width hand-drawn SVG chalk wheat-and-coffee-branch divider. Top control strip offers pastel-chalk category filter pills ('Full Board', 'Pour-Over & Espresso' in #93C5FD, 'Morning Pastries' in #FDE68A, 'Seasonal Tarts' in #FCA5A5) alongside dietary toggles ('All', 'Vegan', 'House Signature'). Main board renders 10 detailed original café items across two crisp chalk columns with hand-lettered Kalam titles, Nunito flavor/origin descriptions, dashed chalk leader lines, Space Mono prices, pastel-chalk tag chips, and `+ Tray` buttons—covering items like 'Ethiopia Guji Natural V60 ($5.50)', 'Brown Butter Cardamom Knot ($4.75)', 'Roasted Fig & Honey Galette ($5.75)', 'Maple Oat Cortado ($4.95)', 'Yuzu Cold-Steep Tonic ($5.25)', and 'Black Sesame Kouign-Amann ($5.25)'. Integrated right alongside (or in a collapsible chalk-ticket column on the right) sits the live **Chalk Café Order Slip** pre-loaded with 2 signature recommendations so visitors immediately see the slip in action, letting them adjust quantities (+/-), clear slip, or copy a tidy counter-pickup summary (persisted in localStorage, zero backend).
   Layout: 12-column chalkboard workbench (8 cols filterable two-column menu board / 4 cols oak-pinned Chalk Café Order Slip) inside max-w-[1320px]; stacks cleanly to single-column menu above compact order slip on 390px mobile.
   Motion: Snappy filter list transitions and subtle butter-chalk highlight pulse when adding an item to the tray.
4. **Single-Origin Brew Bar & Pastel Chalk Tasting Guide** — Three recessed #141917 slate cards framed in hand-drawn dashed chalk borders (#brew-bar), each topped with a crisp custom inline SVG chalk diagram: (1) 'V60 Hand Pour' (15g / 240ml · 93°C · 2m 50s · Sky Chalk #93C5FD), (2) 'Double Ristretto' (18g / 36g · 9 Bar · Syrupy Crema · Butter Chalk #FDE68A), and (3) '16-Hour Cold Steep' (Coarse Grind · Filtered Ice · Silky Cocoa · Coral Chalk #FCA5A5). Beneath the cards sits an interactive **Chalk Tasting-Note Bar** ('Bergamot & Peach', 'Toasted Hazelnut', 'Spiced Cardamom', 'Dark Cocoa') where clicking a flavor chip spotlights the matching coffee or pastry pairing from the board.
   Layout: 3-column balanced brew cards (24px gutters) above a wrap-friendly pastel chalk chip row inside max-w-[1320px]; stacks cleanly on 390px mobile.
   Motion: Soft chalk-outline brighten on card hover and warm pastel highlight when selecting a tasting note.
5. **Interactive Mini Chalk-Doodle Canvas Corner** — Playful community blackboard drawing corner (#chalk-corner) framed inside a tactile #6B4C35 warm oak cafe molding with a realistic chalk-tray shelf along the bottom edge! Left intro rail (4 cols) invites visitors to sketch a café doodle, leave a coffee note, or test all 4 pastel chalk colors, alongside a clickable **4-Swatch Chalk Palette Guide** (`#F4F2EA`, `#FDE68A`, `#FCA5A5`, `#93C5FD`) with one-click hex copy. Right stage (8 cols) mounts a responsive **HTML5 Canvas Dry-Chalk Drawing Board** (#141917 matte slate with subtle procedural dust texture) pre-drawn on first paint with a welcoming café chalk doodle (a sketched steaming mug, tiny stars, and 'Draw your morning coffee!' lettering so it looks handmade and rich right away!). Visitors draw freely with mouse or touch using realistic dry-chalk scattered texture, picking from 4 physical colored chalk sticks (Dusty White #F4F2EA, Butter Yellow #FDE68A, Coral Pink #FCA5A5, Sky Blue #93C5FD), 3 chalk widths ('Fine Tip', 'Classic Stick', 'Broad Side'), plus 'Undo', 'Wipe Slate', 'Reset Cafe Sketch', and 'Save Doodle PNG' (exports cleanly offline via Canvas).
   Layout: 12-column interactive studio corner (4 cols invitation & chalk hex guide / 8 cols oak-framed Canvas chalk wall with tactile bottom chalk tray) inside max-w-[1320px]; stacks smoothly on 390px mobile with touch-action: none canvas drawing and zero page scroll interference.
   Motion: Real-time 60fps dry-chalk stroke rendering and tactile slide-up lift on the active colored chalk stick sitting on the oak tray.
6. **Oak-Ledge Cafe Colophon & Blackboard Footer** — Warm recessed matte slate (#141917) closing board topped with a hand-drawn inline SVG chalk rosemary-and-coffee-bean garland and finished with a subtle #6B4C35 oak bottom trim. Displays [BRAND] emblem and baker's greeting, [CAFE_NEIGHBORHOOD], daily baking hours ('Monday to Friday · 07:00–17:00 · Weekends 08:00–18:00'), fictional cafe email ([CAFE_EMAIL]), section anchor links, and optional [CREDIT] link—strictly zero calendar years or copyright dates.
   Layout: 3-column balanced blackboard footer inside max-w-[1320px]; collapses gracefully on 390px mobile.
   Motion: Gentle butter-chalk link underlines on hover.

## Assets
- font: Self-hosted OFL fonts installed via npm: @fontsource/fredericka-the-great (400), @fontsource/kalam (400, 700), @fontsource/nunito (400, 600, 700), and @fontsource/space-mono (400, 700), imported in src/main.tsx.
- icon: lucide-react (ISC license) for clean menu and doodle toolbar controls (Coffee, Croissant, Plus, Minus, Trash2, Undo2, Eraser, Download, RotateCcw, Copy, Check, Sparkles, ShoppingBag, Menu, X) paired with bespoke inline hand-drawn chalk SVG botanical dividers, carafe, and pastry illustrations.
- image: 100% pure code-crafted chalkboard artwork: procedural CSS/SVG matte slate dust texture, hand-drawn chalk SVG botanical garlands, coffee carafe & croissant line art, brew method diagrams, and an interactive HTML5 Canvas dry-chalk doodle wall with local PNG download—zero external images or paid raster generation.

## Don'ts
- No calendar years (no 2024, 2025, 2026) or copyright dates anywhere on the front end.
- No external font CDNs, third-party APIs, stock photo hotlinks, or paid raster image generation.
- No real coffee roasters, cafe chains, bakery brands, or competitor names anywhere in code or copy.
- No pure-black #000000 cyber-neon styling or hard-to-read script body text; preserve tactile matte chalkboard slate (#1B211E) with crisp Nunito descriptions in #F4F2EA and #B8C0BA.
- Ensure the interactive chalk canvas sets touch-action: none and never breaks mobile page scrolling outside the canvas frame.
- No hidden sections gated by opacity: 0 or clip-path IntersectionObserver traps; all sections must render visible on initial paint and respect prefers-reduced-motion.
- No source maps in dist/ (build.sourcemap: false) and always configure Vite with base: './'.
- Centralize all cafe menu items, brew guides, daily specials, and starter doodle presets in src/content.ts with zero horizontal overflow at 1440x900 desktop and 390x844 mobile.

---
— Prompt by VibeFather · https://vibefather.ai/t/chalkboard-cafe-studio-menu · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
