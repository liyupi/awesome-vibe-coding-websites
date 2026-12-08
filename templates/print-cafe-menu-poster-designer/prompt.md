# Print Cafe Menu Poster Designer

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A joyful, high-utility printable menu and counter-poster design studio for [BRAND] ([DEFAULT_VENUE]). Opens immediately above the fold at 1440x900 into a split-screen layout studio: (1) Sticky 56px Top Print Studio Bar with menu-card emblem + [BRAND], 5 Editorial Theme Switcher pills (Minimalist Bistro / Retro Diner / Swiss Cafe / Botanical Tea House / Dark Cocktail List — each transforming typography, border ornamentation, column layout, and ink/paper palette dramatically!), Format toggle (A4 Portrait / Counter Tent 4:5), 'Export 2x PNG' button (genuinely renders the live menu via pure non-tainting offscreen HTML5 Canvas/SVG serialization with bundled fonts and downloads crisp PNG), 'Print / Save A4 PDF' button (`window.print()` with dedicated @media print hiding all editor chrome so only the crisp full-bleed menu page prints), and 'Saved Menus (N)' localStorage drawer; (2) Left Live Menu Editor Rail (420px desktop, Edit/Preview tabs on 390px mobile) pre-populated with realistic fictional menu sections (Espresso & Filter, Morning Viennoiserie, Seasonal Plates), editable Venue Name ([DEFAULT_VENUE]), Subtitle/Neighborhood ([VENUE_LOCATION]), Opening Hours, Currency symbol (`$`, `€`, `£`, `¥`), Add/Edit/Reorder/Delete Sections & Items, price inputs, short descriptions, and clickable Dietary Badge toggles (`V`, `VG`, `GF`, `House Fav`); (3) Right Live Proportioned A4 / Counter-Card Print Preview Canvas surrounded by a quiet drafting mat with live typography framing and subtle paper texture drawn purely in CSS/SVG; (4) Saved Menus Drawer pre-seeded with 3 distinct starter concepts (Morning Espresso Bar, Evening Natural Wine & Small Plates, Kyoto Matcha & Pastry Counter) persisted cleanly in localStorage.

- Audience: Independent coffee shops, craft bakeries, cocktail bars, pop-up supper clubs, and hospitality designers needing instant printable menus without Adobe InDesign.
- Goal: Deliver an effortless, magazine-quality print menu generator with 5 unmistakable editorial styles and genuine offline A4 PDF + high-DPI PNG exports.
- Tone: Tactile, artisanal, typographically rich, instantly practical — printmaker craft made effortless in the browser.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/playfair-display (OFL-1.1), @fontsource/space-grotesk (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/playfair-display (500, 600, 700), @fontsource/space-grotesk (500, 600, 700), @fontsource/dm-sans (400, 500, 600), and @fontsource/ibm-plex-mono (400, 500) in src/main.tsx.
  - Implement src/lib/exportMenuPng.ts rendering the active menu cleanly to high-DPI PNG directly via HTML5 Canvas 2D using bundled fonts (zero taint, zero external assets).
  - Author dedicated @media print CSS in src/index.css (@page { size: A4 portrait; margin: 0; }) hiding the editor sidebar and top bar so Print / Save PDF outputs the exact styled menu sheet cleanly.
  - Centralize the 5 editorial menu styles and 3 starter venue menus in src/content.ts; persist user menus in localStorage.

## Variables
- [BRAND] — Menu designer studio name (default: "CartePress"). Fictional printable menu studio name
- [DEFAULT_VENUE] — Default sample cafe name (default: "Boulangerie Soleil"). Fictional sample cafe/bakery name
- [VENUE_LOCATION] — Default sample neighborhood (default: "Canal Saint-Martin · Daily 07:30-18:00"). Fictional neighborhood and hours strip
- [DEFAULT_CURRENCY] — Default menu currency symbol (default: "€"). Currency prefix on menu prices
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/print-cafe-menu-poster-designer in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Studio Drafting Slate `#E8E5DE` — Outer print-mat background highlighting the crisp A4 menu sheet
- Bistro Cream Paper `#FBF8F1` — Default Minimalist Bistro menu sheet background
- Espresso Letterpress Ink `#1C1816` — Primary menu typography and crisp double-hairline frames
- Diner Vermilion Red `#C83E2B` — Retro Diner accent stripes and House Favorite badges
- Botanical Matcha Forest `#2E4A36` — Botanical Tea House theme ink and Vegan badges
- Cocktail Midnight Navy `#121720` — Dark Cocktail List dramatic evening menu background with brass text

### Typography
- Editorial serif mastheads for Bistro, Botanical, and Cocktail menus: Playfair Display (OFL), weights 500/600/700
- Bold geometric headers for Swiss Cafe and Retro Diner themes: Space Grotesk (OFL), weights 500/600/700
- Menu item descriptions and editor rail controls: DM Sans (OFL), weights 400/500/600
- Dotted price leaders, tabular menu prices, and dietary tags: IBM Plex Mono (OFL), weights 400/500

### Layout & motion
- Spacing: Split-screen print studio above the fold at 1440x900 (420px live form editor left, centered scaled A4 print poster right); Edit/Preview tab switcher on 390x844 mobile.
- Radius: Sharp 0px-2px authentic print-sheet edges inside crisp 6px studio controls.
- Motion: Instant live theme transformations across all 5 menu designs, subtle save/export toasts, honoring prefers-reduced-motion.
- Imagery: Pure typographic print design with code-drawn SVG botanical corner flourishes, diner starburst badges, Swiss hairline grids, and cocktail glass line emblems.

## Pages & Sections
### [BRAND] — Print Cafe Menu & Poster Designer (`index.html`)
1. **Top Print Studio Bar (Hidden in Print)** — Menu emblem + [BRAND], 5 Theme Switcher buttons (Minimalist Bistro / Retro Diner / Swiss Cafe / Botanical Tea / Dark Cocktail), Format switch (A4 Portrait / Counter Card), 'Export 2x PNG' button, 'Print A4 PDF' button, and 'Saved Menus' drawer trigger.
   Layout: Sticky 56px bar completely hidden in @media print.
   Motion: Crisp instant theme transitions.
2. **Split-Screen Menu Editor & Live A4 Print Artboard** — Left 420px editor: Venue Name ([DEFAULT_VENUE]), Location/Hours ([VENUE_LOCATION]), Currency ([DEFAULT_CURRENCY]), Add/Edit/Delete sections and menu items with dietary badges (V, VG, GF, Fav). Right centered live A4/Counter-Card menu sheet rendering ornamental borders, dotted price leaders, and editorial typography updating instantaneously on every keystroke.
   Layout: Full-viewport desktop split workspace; clean Edit/Preview toggle on 390x844 mobile.
   Motion: Real-time typography & layout reflow.
3. **Saved Starter Menus Drawer** — Slide-over localStorage preset drawer pre-loaded with 3 complete venue menus (Boulangerie Soleil Morning Cafe, Bar Velours Natural Wine & Cocktails, Komorebi Matcha & Wagashi) with Load / Save Current / Delete actions (zero calendar years).
   Layout: 380px drawer hidden in @media print.
   Motion: Smooth drawer slide.

## Assets
- image: Drawn in code (SVG & Canvas): Bespoke ornamental SVG corner frames, botanical line marks, retro diner headers, and high-DPI Canvas PNG exporter.
- icon: lucide-react (ISC) for utensils, printer, download, plus, trash-2, folder, sparkles, check, arrow-up, arrow-down, and x.
- font: Self-hosted via @fontsource/playfair-display, @fontsource/space-grotesk, @fontsource/dm-sans, and @fontsource/ibm-plex-mono (all OFL-1.1).

## Don'ts
- Do not reference real cafe chains, restaurants, or design tools (e.g. Starbucks, Blue Bottle, Canva, InDesign, Balthazar).
- Do not display specific calendar years anywhere on sample menus or footers.
- Do not taint HTML5 Canvas PNG export with external images — draw every motif and font cleanly offline.
- Do not render 'Template by VibeFather' or any VibeFather watermark anywhere.
- Do not use bare directory links like href='./' — every internal link must be '#section' or './index.html'.

---
— Prompt by VibeFather · https://vibefather.ai/t/print-cafe-menu-poster-designer · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
