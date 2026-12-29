# Newspaper Broadsheet Editorial Site

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A classic printed broadsheet newspaper and investigative journalism flagship for [BRAND] ([EDITION_LINE]). Grounded in warm newsprint paper (#F3EFE4), dense charcoal ink (#151412), heritage crimson accent rules (#991B1B), and aged rag insets (#EAE3D2), the site pairs an authoritative UnifrakturMaguntia blackletter masthead and Playfair Display headlines with Newsreader multi-column drop-cap lead articles, bespoke engraved crosshatch-style inline SVG editorial illustrations, an interactive Reading-Column (3-col / 2-col / 1-col) and Paper-Stock (Warm Newsprint / Archival Sepia / Crisp Cotton / Evening Ink) switcher persisted in localStorage, expandable full-article reader sheets, a clean @media print stylesheet, a Civic Ledger barometer section, Letters to the Editor, and Vintage Classifieds—with strictly zero calendar dates or years anywhere.

- Audience: Independent journalists, investigative newsletters, cultural essayists, bookish founders, and frontend designers seeking an authentic printed broadsheet editorial system.
- Goal: Capture the unmistakable gravitas, scannable multi-column rhythm, engraved ink craft, and tactile paper-stock readability of a heritage printed broadsheet in a fast, zero-dependency static web edition.
- Tone: Measured, authoritative, literate, and deeply reported—concrete maritime and civic figures, named fictional correspondents, crisp folio numbers, and dignified newsprint restraint with strictly zero calendar years or weekday dates.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/unifrakturmaguntia (OFL-1.1), @fontsource/playfair-display (OFL-1.1), @fontsource/newsreader (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build: { sourcemap: false }, and @tailwindcss/vite alongside @vitejs/plugin-react.
  - Import @fontsource/unifrakturmaguntia (400), @fontsource/playfair-display (400, 600, 700, 800, 900, 400-italic, 700-italic), @fontsource/newsreader (400, 500, 600, 700, 400-italic, 600-italic), and @fontsource/ibm-plex-mono (400, 500) directly in src/main.tsx so all fonts bundle locally into dist/ with zero CDN calls.
  - Define authentic broadsheet print utilities in src/index.css: subtle newsprint fiber SVG data-URI grain (.newsprint-grain), ornamental double rules (.double-rule-top, .double-rule-bottom with 3px solid + 1px gap + 1px solid hairline), large editorial drop-cap styling (.broadsheet-dropcap), 1px vertical column dividers, four CSS-variable paper-stock themes (newsprint #F3EFE4, sepia #EFE6D1, cotton #FAF8F2, evening #181715), and a dedicated @media print stylesheet that hides interactive toolbar controls and prints clean multi-column ink-on-white broadsheet pages.
  - Centralize all edition metadata, 6 complete investigative/feature articles (with full multi-paragraph copy, pull quotes, footnotes, and correspondents), Civic Ledger harbor metrics, 3 Letters to the Editor, 4 Vintage Classified notices, and ink/paper tokens in src/content.ts, persisting reader column count, paper stock, and type size preferences in localStorage.

## Variables
- [BRAND] — Fictional classic broadsheet newspaper name (default: "The Meridian Chronicle"). Authoritative fictional printed broadsheet masthead name.
- [MOTTO] — Masthead motto displayed below the nameplate (default: "Independent Investigative Reporting, Maritime Dispatches, and Civic Letters."). Concise heritage motto printed beneath the nameplate.
- [EDITION_LINE] — Volume and edition folio index (strictly no calendar dates or years) (default: "VOL. XIV · EDITION 08 · PORT HALCYON"). Use volume, issue, edition number, and fictional city—never calendar dates or years.
- [LEAD_SECTION] — Front-page lead investigation kicker label (default: "SPECIAL INVESTIGATION · MARITIME INFRASTRUCTURE"). Crimson small-caps kicker printed above the front-page banner headline.
- [DESK_EMAIL] — Fictional editorial desk contact email (default: "desk@meridian-chronicle.example"). Use a fictional .example domain.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/newspaper-broadsheet-editorial-site in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Warm Newsprint Paper `#F3EFE4` — Default matte broadsheet rag-paper canvas delivering warm archival comfort and crisp print authenticity
- Dense Charcoal Ink `#151412` — Primary masthead lettering, headlines, double rules, engraved linework, and body copy (WCAG AAA on #F3EFE4)
- Heritage Crimson `#991B1B` — Special investigation kickers, ornamental crimson rule accents, active stock badges, and drop-cap highlights
- Aged Rag Surface `#EAE3D2` — Tinted sidebar dispatches, Civic Ledger barometer table, ear-boxes, and vintage classifieds frame
- Press Graphite `#4A463F` — Readable bylines, engraved illustration captions, edition folios, and footnotes (WCAG AA on #F3EFE4)
- Hairline Rule `#C8C0AE` — Crisp 1px vertical column dividers, classified borders, and subtle ledger row hairlines
- Archival Sepia Stock `#EFE6D1` — Alternate warm archival paper stock option inside the interactive paper-stock switcher
- Crisp Cotton Stock `#FAF8F2` — Alternate bright morning cotton rag stock option inside the interactive paper-stock switcher

### Typography
- Broadsheet Blackletter Masthead: UnifrakturMaguntia (OFL), weights 400
- Authoritative Broadsheet Headlines & Drop Caps: Playfair Display (OFL), weights 400/600/700/800/900
- Multi-Column Editorial Body & Italics: Newsreader (OFL), weights 400/500/600/700
- Edition Folio, Ledger Tables & Classifieds: IBM Plex Mono (OFL), weights 400/500

### Layout & motion
- Spacing: Authentic broadsheet print grid inside a max-w-[1320px] page sheet bounded by double outer rules, crisp 20px–24px column gutters split by 1px vertical hairlines, tight editorial lead spacing, and disciplined 40px–56px desktop section breaks (32px on 390px mobile).
- Radius: Strict printed-paper 0px square corners everywhere (rounded-none)—no SaaS rounded pills or soft drop shadows, relying purely on crisp ink hairlines and tonal paper contrast.
- Motion: Crisp ink-press transitions (200ms cubic-bezier(0.2, 0.8, 0.2, 1)) for paper-stock crossfades, column-layout reflows, and full-article broadsheet reader sheet openings.
- Motion: Subtle heritage crimson underline draw on headline hover and crisp engraved-rule focus rings.
- Motion: Every section renders immediately visible on first paint (zero opacity: 0 or clip-path IntersectionObserver reveal traps) and honors prefers-reduced-motion.
- Imagery: 100% pure code-crafted engraved-style editorial artwork: intricate crosshatch and stipple-line inline SVG illustrations rendered in #151412 charcoal ink with sparing #991B1B crimson highlights (Harbor Tidal-Lock & Clocktower schematic, Observatory Optical Lens etching, Maritime Barometer & Tide Chart diagram, and Press Colophon Printer's Mark)—zero external images or paid raster generation.

## Pages & Sections
### Newspaper Broadsheet Editorial Site (`index.html`)
1. **Ornamental Broadsheet Masthead & Folio Rule Bar** — An unmistakable printed broadsheet front-page header framed by crisp double ink rules. Top ear-box row places two classic bordered print ears on desktop—left ear ('INDEPENDENT MORNING GAZETTE · PRINTED IN PORT HALCYON') and right ear ('SINGLE COPY · TWO SHILLINGS · ARCHIVAL EDITION')—flanking the monumental centered **UnifrakturMaguntia** blackletter nameplate (`[BRAND]`) with [MOTTO] set in italic Newsreader directly below. Beneath the nameplate runs the iconic double-ruled **Folio Strip** (`[EDITION_LINE]` · `SECTION A · FRONT PAGE` · `SIX DISPATCHES` — strictly zero calendar years, months, or weekday dates!) and a sharp horizontal section filter bar (`All Editions`, `Investigations`, `Civic Ledger`, `Arts & Letters`, `Classifieds`).
   Layout: Full-width print masthead inside max-w-[1320px] with ornamental 3px+1px double top/bottom rules and a crimson 1px hairline accent; adapts cleanly on 390px mobile by collapsing the decorative ear-boxes and scaling the blackletter nameplate neatly with zero horizontal overflow.
   Motion: Calm archival presence with crisp crimson bottom-rule indicator on active section filter.
2. **Interactive Reading-Column & Paper-Stock Press Toolbar** — A slim, razor-crisp editorial press bar directly below the folio strip styled like a typesetter's proof strip (hidden in `@media print`). Lets readers tailor their reading edition instantaneously: (1) **Column Mode Switcher** (`3-Col Broadsheet`, `2-Col Magazine`, `1-Col Reader`) dynamically reflowing the main investigative articles grid and prose columns, (2) **Paper Stock Switcher** with tactile paper swatches (`Warm Newsprint #F3EFE4`, `Archival Sepia #EFE6D1`, `Crisp Cotton #FAF8F2`, `Evening Ink #181715` high-contrast dark ink mode), (3) **Type Scale Toggle** (`Standard` / `Large Print`), and (4) **Print Broadsheet** button triggering `window.print()` with the clean `@media print` stylesheet. All reader settings persist in `localStorage`.
   Layout: Compact bordered horizontal press bar inside max-w-[1320px] with clean flex wrapping on 390px mobile and zero overflow.
   Motion: Smooth 200ms paper-stock background and ink-color crossfade with crisp active-ink border highlight.
3. **Front-Page Multi-Column Lead Investigation & Engraved SVG Artwork** — The showpiece above-the-fold broadsheet front page separated by genuine 1px vertical column hairlines (reflowing seamlessly according to the active 3-Col / 2-Col / 1-Col toggle). The commanding **Lead Investigation** opens with a crimson small-caps kicker ([LEAD_SECTION]), authoritative Playfair Display 900 banner headline ('The Great Tidal Locks of Port Halcyon: Inside the Century-Scale Stone Basin Redesign'), deck summary, fictional correspondent byline ('By Clara Vermeer & Henrik Lindholm · Chief Maritime Desk'), and a centerpiece **Engraved Crosshatch-Style Inline SVG Editorial Illustration** depicting the grand harbor clocktower, masonry sluice arches, water-level datum gauges, and crane rigging rendered in fine #151412 etching lines with subtle #991B1B crimson datum markers and italic figure caption ('Fig. I — Cross-section of the East Basin masonry lock and counterweight gate mechanism.'). Below the engraving, the opening lead narrative begins with a monumental Playfair Display **Drop Cap** (`W`) and flows cleanly across balanced editorial columns with a 'Read Full Investigation' button opening the complete multi-paragraph broadsheet reader sheet. Flanking the lead story on desktop sit two crisp vertical-rule columns housing secondary front-page dispatches ('Silent Presses: How Letterpress Foundries Revived Cold-Cast Lead Type' and 'Fog Signals & Brass Lenses: Auditing Twelve Coastal Beacons') plus a bordered **Front-Page Index & Briefs** ledger box.
   Layout: 12-column classic broadsheet front-page grid inside max-w-[1320px] (8 cols lead story with live multi-column prose + 4 cols secondary dispatches & briefs rail separated by 1px vertical rules; dynamically respects 3-Col / 2-Col / 1-Col selector and stacks cleanly on 390px mobile).
   Motion: Sharp crimson headline hover underline and smooth broadsheet reader sheet reveal when opening any full dispatch.
4. **Civic Ledger Barometer, Secondary Features & Full-Article Reader Sheet** — Separated by a bold double horizontal rule, the middle broadsheet fold unites three print-grade journalistic modules: (1) **The Civic Ledger & Maritime Barometer** on an Aged Rag (`#EAE3D2`) bordered inset panel featuring a bespoke **Engraved SVG Barometer & Tidal Curve Diagram** paired with an IBM Plex Mono tabular readout of fictional harbor throughput, grain exchange indices, wind knots, and reservoir capacity (zero calendar dates—labeled `Morning Watch`, `Midday Slack`, `Evening Flood`), (2) **Arts, Architecture & Letters** featuring two deeply written fictional essays ('Notes on Reading Slowly in a City of Glass' and 'The Cartographer Who Mapped Only Bridges') each accompanied by a miniature engraved SVG woodcut spot ornament and 'Open Full Essay' trigger, and (3) an accessible **Broadsheet Full-Article Reader Sheet** (modal drawer styled like an archival tear-sheet with double rules, drop cap, crimson pull quote, numbered editorial footnotes, reading-time note, and Next/Previous Dispatch navigation) that opens cleanly whenever a reader clicks any headline across the paper.
   Layout: 12-column split (5 cols Civic Ledger inset / 7 cols 2-column Arts & Letters essays with 1px vertical divider) inside max-w-[1320px]; collapses to a crisp single column on 390px mobile.
   Motion: Quiet 200ms paper tear-sheet slide/fade when opening or closing the Full-Article Reader Sheet.
5. **Letters to the Editor, Vintage Classifieds & Ink Specimen Strip** — Lower broadsheet fold anchored by authentic print-newspaper textures: Left side (7 cols) prints **Letters to the Editor** (3 crisp signed fictional reader letters from Port Halcyon harbor pilots, archivists, and bookbinders separated by ornamental fleuron glyphs `❦` and 1px hairlines). Right side (5 cols) presents a sharply bordered **Vintage Classifieds & Notices** 2×2 box ('WANTED: Apprentice Linotype Compositor', 'FOR SALE: Brass Sextant & Rosewood Case', 'NOTICE: Public Lecture on Archival Paper Milling', 'SERVICES: Hand-Sewn Folio Binding') set in tight IBM Plex Mono and Newsreader. Underneath runs a compact **Broadsheet Ink & Paper Specimen Bar** displaying clickable 5-swatch archival tokens (`#F3EFE4`, `#151412`, `#991B1B`, `#EAE3D2`, `#4A463F`) that copy their HEX value on click with a quiet monospace 'COPIED' stamp.
   Layout: 12-column grid (7 cols Letters / 5 cols 2×2 Classifieds box) over a 5-chip archival ink bar inside max-w-[1320px]; stacks cleanly on 390px mobile.
   Motion: Subtle hairline hover emphasis on classified notices and instant ink-stamp copy confirmation.
6. **Printer's Colophon & Broadsheet Footer** — Dignified closing folio bounded by ornamental double ink rules and centered around a bespoke inline SVG **Printer's Emblem** (crossed compasses, quill nib, and meridian globe). Lists [BRAND] masthead summary, [EDITION_LINE], editorial bureau location ('Press Row 18 · Port Halcyon'), correspondence desk ([DESK_EMAIL]), edition section links, and optional [CREDIT] link—strictly zero calendar years, dates, or copyright years anywhere.
   Layout: 3-column balanced print colophon inside max-w-[1320px] on matching paper-stock ground; stacks cleanly on 390px mobile.
   Motion: Archival stillness with crimson hover underlines on colophon links.

## Assets
- font: Self-hosted OFL fonts installed via npm: @fontsource/unifrakturmaguntia (400), @fontsource/playfair-display (400, 600, 700, 800, 900, 400-italic, 700-italic), @fontsource/newsreader (400, 500, 600, 700, 400-italic, 600-italic), and @fontsource/ibm-plex-mono (400, 500), imported directly in src/main.tsx.
- icon: lucide-react (ISC license) for restrained press-bar and reader controls (Columns3, Columns2, AlignJustify, Printer, BookOpen, X, ChevronLeft, ChevronRight, Copy, Check, Type, Palette) paired with classic typographic fleurons and bespoke inline SVG printer's marks.
- image: 100% pure code-crafted engraved-style inline SVG illustrations: crosshatched Harbor Tidal-Lock & Clocktower front-page lead etching, Civic Ledger Maritime Barometer & Tidal Curve diagram, Arts & Letters miniature woodcut spot illustrations (optical lens and stone bridge arch), and Printer's Emblem colophon mark—zero external image URLs or paid raster generation.

## Don'ts
- No calendar years, months, or weekday dates (no 1851, 1920, 2024, 2025, 2026, no 'Monday, October 14') anywhere on the front end—use strictly Volume and Edition numbers like VOL. XIV · EDITION 08.
- No external font CDNs, stock photographs, news APIs, third-party embeds, or paid raster image generation.
- No rounded SaaS card pills, soft blue-purple gradients, or heavy drop shadows; maintain crisp 0px corners, 1px hairline dividers, and authentic ink-on-paper contrast (WCAG AA/AAA across all four paper stocks).
- No real newspaper names, wire services, real journalists, or competitor names anywhere in code or copy.
- No hidden sections gated by opacity: 0 or clip-path IntersectionObserver traps; every section must render visible immediately on first paint and respect prefers-reduced-motion.
- No source maps in dist/ (build.sourcemap: false) and always configure Vite with base: './'.
- Centralize all dispatches, essays, civic ledger rows, letters, classifieds, and copy in src/content.ts with zero horizontal overflow at 1440x900 desktop and 390x844 mobile.

---
— Prompt by VibeFather · https://vibefather.ai/t/newspaper-broadsheet-editorial-site · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
