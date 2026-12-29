# Wabi-Sabi Ceramic Atelier Specimen

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A tranquil, museum-grade Japanese Wabi-Sabi stoneware and tea-vessel atelier website for [BRAND] in [REGION]. Built on a raw unbleached washi paper ground (#F3EFE6) overlaid with subtle procedural SVG paper fiber grain, anchored by kiln ash charcoal (#23201D) typography, moss lichen (#5C6B57), and iron glaze rust (#9A5B3E). Combines asymmetric poetic negative space, cohesive studio stoneware photography, an interactive HTML5 Canvas firing-temperature and glaze chemistry explorer (Wood Ash, Pale Celadon, Felspathic Shino, Iron Tenmoku), a filterable seasonal tea-ceremony vessel catalog with a persistent warm-stone reservation drawer, a three-pillar craft philosophy study, and delicate gesture-gated Web Audio ceramic chimes with a top-bar mute toggle.

- Audience: Tea practitioners, collectors of handcrafted stoneware, interior architects, gallery curators, and designers seeking an authentic Wabi-Sabi digital craft system.
- Goal: Convey the quiet tactility of wood-fired stoneware through unhurried editorial pacing, let visitors explore how kiln temperature and reduction atmosphere transform traditional glazes live, and enable effortless offline reservation requests for seasonal vessels.
- Tone: Quiet, contemplative, precise, and unhurried—tactile clay origins, firing temperatures, and vessel gram weights with poetic restraint and zero commercial hype or calendar years.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build.sourcemap: false, and the @tailwindcss/vite plugin alongside @vitejs/plugin-react.
  - Import @fontsource/cormorant-garamond (400, 500, 600), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/ibm-plex-mono (400, 500) directly in src/main.tsx so all fonts are self-hosted inside dist/.
  - Download all six studio ceramic WebP images listed in Assets into public/images/ at build time and reference them exclusively via relative paths (./images/<file>) so zero external runtime requests occur.
  - Create a subtle inline procedural SVG feTurbulence washi paper fiber texture layer (3.5% opacity, pointer-events: none) in CSS/JSX with zero remote image URLs.
  - Keep all vessel catalog records, glaze chemistry parameters, craft essays, and studio visit details in src/content.ts keyed by section, and persist reservation drawer selections in localStorage.
  - Implement src/audio.ts synthesizing delicate resonant ceramic-rim harmonic chimes purely via Web Audio API (initialized only on user gesture, controlled by a visible top-bar Chime On/Off toggle).

## Variables
- [BRAND] — Ceramic kiln house and studio name (default: "Kurokawa Kiln House"). Fictional artisanal ceramic studio name used in navigation, hero, reservation folio, and footer.
- [TAGLINE] — Quiet editorial subtitle (default: "Wood-Fired Stoneware & Tea Vessels Born of Ash, Clay, and Patience"). Serene single-sentence thesis displayed in the asymmetric hero.
- [REGION] — Fictional kiln region (default: "Kurokawa Ridge"). Appears in clay provenance captions and studio visit section.
- [PRIMARY_CTA] — Primary hero link label (default: "Explore Seasonal Vessels"). Smoothly scrolls to the seasonal tea-vessel catalog.
- [ATELIER_EMAIL] — Fictional studio appointment email (default: "atelier@kurokawa-kiln.example"). Use a fictional .example domain.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/wabi-sabi-ceramic-atelier-specimen in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Washi Paper `#F3EFE6` — Primary raw unbleached page canvas background
- Kiln Ash Charcoal `#23201D` — Primary dark foreground, serif headings, and high-contrast body text
- Warm Stone Surface `#EBE5D9` — Elevated card surface, glaze control panel, and reservation drawer tray
- Iron Glaze Rust `#9A5B3E` — Primary kiln accent, active reservation CTA, temperature marker, and subtle focus highlight
- Moss Lichen `#5C6B57` — Secondary organic accent, available-firing indicator, and active glaze badge
- Weathered Driftwood `#615A52` — Muted secondary text, vessel gram weights, and kiln annotations (WCAG AA on #F3EFE6)
- Raw Linen Border `#D8D0C2` — Delicate 1px hairline dividers, card frames, and understated form strokes
- Deep Tenmoku `#181512` — Dark kiln chamber stage backdrop for the interactive glaze-firing vessel visualizer

### Typography
- Display: Cormorant Garamond (OFL), weights 400/500/600
- Body: Plus Jakarta Sans (OFL), weights 400/500/600
- Mono: IBM Plex Mono (OFL), weights 400/500

### Layout & motion
- Spacing: Generous Ma (poetic negative space) layout inside a 1360px container with intentional asymmetric column offsets, 1px #D8D0C2 hairline dividers, and unhurried 96px–128px vertical section breath on desktop (56px on 390px mobile).
- Radius: Quiet 3px subtle tactile corners on vessel cards, drawers, and buttons (rounded-sm), preserving calm handcrafted restraint without pill-heavy SaaS bloat.
- Motion: Unhurried organic transitions (380ms–550ms cubic-bezier(0.22, 1, 0.36, 1)) evoking slow cooling ceramic and still water.
- Motion: Interactive HTML5 Canvas ceramic vessel visualizer responds gently to cursor light-angle tilt, smoothly interpolating glaze specular sheen, ash flecks, crackle network density, and iron-rust rim break as firing temperature shifts.
- Motion: Subtle scale-102 slow hover zoom on studio stoneware photographs inside clipped 3:4 museum frames without jarring bounces.
- Motion: All sections are visible by default on first paint (never gated on opacity: 0 or clip-path); honor prefers-reduced-motion globally.
- Imagery: Cohesive gallery-grade studio ceramic photography shot in soft diffused north-window daylight on raw unbleached linen and matte travertine stone, paired with a dark-chamber procedural HTML5 Canvas ceramic glaze light-sheen study and subtle inline SVG washi paper fiber texture.

## Pages & Sections
### [BRAND] — Wabi-Sabi Ceramic Atelier (`index.html`)
1. **Quiet Atelier Header** — Unhurried top navigation bar on #F3EFE6 with a minimalist hand-drawn ink potter's seal SVG mark beside [BRAND] in refined Cormorant Garamond, clean anchor links ('Glaze Study', 'Seasonal Vessels', 'Philosophy', 'Kiln Visit'), a tactile 'Chime On / Muted' Web Audio toggle with subtle bell/wave icon, and a 'Tray (N)' button that opens the studio reservation drawer with live reserved piece count.
   Layout: Full-width 72px sticky header with 1px #D8D0C2 bottom hairline rule; spacious left brand lockup, centered links, right sound + reservation tray actions. Collapses navigation links gracefully into a clean menu drawer on 390px mobile while keeping Chime and Tray controls visible.
   Motion: Gentle 300ms underline ink reveal on hover; soft ceramic chime when toggling audio on.
2. **Asymmetric Wabi-Sabi Hero** — Serene editorial opening structured around Japanese Ma negative space on textured #F3EFE6 washi paper. Left column (5 cols) features a quiet mono provenance label ('ANAGAMA FIRING · [REGION] · AUTUMN KILN'), large refined Cormorant Garamond headline ('Imperfect Forms Kept by Flame'), [TAGLINE] paragraph in Plus Jakarta Sans, primary iron-rust button ([PRIMARY_CTA] in #9A5B3E) beside a hairline-bordered 'Enter Glaze Explorer' secondary action, and a restrained horizontal provenance bar ('1280°C WOOD FIRE', 'COARSE IRON CLAY', 'SINGLE-EDITION VESSELS'). Right column (7 cols) anchors the viewport with a large museum-framed studio still-life photograph (./images/hero-vessel.webp) paired with an understated asymmetric plate caption ('Chawan No. 01 — Natural Pine-Ash Deposit on Unbleached Linen').
   Layout: 12-column asymmetric split with deliberate vertical offset (left text block gently lowered for breathing room, right photograph tall and commanding); stacks photograph cleanly below headline on 390px mobile with generous margins.
   Motion: Quiet 500ms gentle fade-in of caption details; zero jumpy parallax or hidden content traps.
3. **Interactive Firing-Temperature & Glaze Explorer** — The signature interactive craft laboratory of [BRAND]. Framed in a calm dark kiln-chamber stage (#181512) paired with a tactile warm-stone control panel (#EBE5D9). On the canvas stage, a custom procedural HTML5 Canvas renders a luminous, tactile handmade stoneware tea bowl (chawan) with authentic organic wheel-thrown contour, subtle rim asymmetry, interactive pointer-guided north-window specular light sweep, procedural clay grain speckles, glaze pooling depth, and micro-crackle veins. Controls let visitors: (1) choose among 4 traditional glazes—'Wood Ash (Hai-yū)' (warm olive-grey ash pooling), 'Pale Celadon (Seiji)' (moss-tinted translucent jade with fine ice crackle), 'Felspathic Shino (Shino)' (creamy thick white with iron-rust crawl edges and pinholes), and 'Iron Tenmoku (Tenmoku)' (deep obsidian gloss with amber-rust oil-spot rim break); (2) scrub the Firing Temperature slider from 1180°C to 1310°C (updating live melt sheen, rim oxidation warmth, and crackle frequency in real time); and (3) toggle Kiln Atmosphere between 'Oxidation' and 'Reduction'. Below the controls, a crisp mono chemistry ledger reports Clay Body, Silica-Alumina Melt State, Shrinkage %, and Firing Duration.
   Layout: 12-column asymmetric bench: 7-column dark #181512 interactive Canvas stage with temperature badge and light-angle hint on left, 5-column #EBE5D9 recipe & temperature control panel on right; stacks cleanly on 390px mobile with touch-friendly slider.
   Motion: Smooth 60fps Canvas light-sheen interpolation when moving pointer over the vessel or scrubbing temperature; soft resonant ceramic chime on glaze preset change when audio is enabled.
4. **Seasonal Tea Ceremony Vessel Catalog** — Curated gallery of 6 single-edition handcrafted tea vessels from the current firing, filterable by vessel type ('All Vessels', 'Chawan', 'Katakuchi', 'Tea Caddy', 'Incense') and glaze family. Each card pairs its dedicated studio photograph in a quiet 3:4 frame with serif vessel title, Japanese form subtitle, clay & glaze note, mono physical measurements (weight in g, volume in ml, diameter in mm), availability badge in moss lichen (#5C6B57), price ($135–$320), an 'Inspect' detail modal trigger, and a 'Reserve Piece' toggle that adds/removes the vessel from the reservation tray. Default catalog entries: (1) 'Misty Ridge Chawan' — Wood Ash Glaze, 310g, 240ml, $240 (./images/vessel-chawan-ash.webp); (2) 'First Frost Shino Chawan' — Felspathic Shino, 335g, 250ml, $285 (./images/vessel-chawan-shino.webp); (3) 'Evening Ember Katakuchi' — Iron Tenmoku, 275g, 210ml, $220 (./images/vessel-katakuchi-tenmoku.webp); (4) 'Moss Courtyard Cha-ire' — Pale Celadon, 165g, 90ml, $195 (./images/vessel-caddy-celadon.webp); (5) 'Quiet Hearth Kōro' — Raw Stoneware, 210g, 95mm, $145 (./images/vessel-incense-stoneware.webp); (6) 'Anagama Hearth Chawan' — Pine-Ash Deposit, 340g, 260ml, $320 (./images/hero-vessel.webp).
   Layout: Quiet filter strip above a spacious 3-column × 2-row asymmetric gallery grid with generous 32px–40px gutters and 1px #D8D0C2 card frames on #EBE5D9/#F3EFE6; cleanly adapts to 1-column gallery flow on 390px mobile.
   Motion: Slow 450ms image zoom (scale 1.02) on hover; quiet iron-rust state transition and subtle chime when reserving a vessel.
5. **Philosophy of Ma, Clay & Four-Day Wood Firing** — Contemplative editorial section articulating the studio's craft principles through asymmetric negative space. Left column presents three numbered quiet pillars—'01 Fukinsei · Unforced Asymmetry', '02 Sabi · Mineral Patina', '03 Ma · Breathing Interval'—each with concise artisanal observations. Right column presents a tactile Clay Provenance & Firing Sequence ledger: 3 raw clay-body mineral swatches rendered with procedural texture circles ('Coarse Feldspar Mountain Clay', 'Iron-Rich Valley Stoneware', 'Silica-Washed Porcelain Blend') paired with a serene 5-step kiln cycle ('Wild Clay Wedging → Slow Kick-Wheel Throwing → Shade Drying → Four-Day Pine-Wood Stoking → Seven-Day Natural Cooling').
   Layout: 12-column editorial split (6 cols poetic pillars / 6 cols clay swatches & firing sequence) separated by generous horizontal space and delicate 1px #D8D0C2 hairline rules; stacks calmly on 390px mobile.
   Motion: Clicking a clay swatch highlights its mineral iron percentage and firing shrinkage note with a 350ms ink transition.
6. **Tactile Reservation & Viewing Drawer** — Slide-over studio reservation tray (#EBE5D9 surface with 1px #D8D0C2 left rule) triggered from the header 'Tray' button or any 'Reserve Piece' action. Lists selected vessels with thumbnail, glaze label, price, and remove control; includes a toggleable 'Include Signed Paulownia Box (Kiribako) +$35' option, live estimated subtotal, and a calm local reservation inquiry form (Visitor Name, Email, Preferred Pickup or Wrapped Courier note, and 'Request Studio Reservation' CTA) that saves state in localStorage and displays an archival reservation folio receipt with reference code (zero backend network request).
   Layout: 420px right slide-over drawer (100% width on 390px mobile) with soft translucent ash backdrop scrim, clear close button, and scrollable vessel list above sticky subtotal/request footer.
   Motion: Smooth 360ms slide-in from right edge; closes cleanly via Escape key, close icon, or backdrop click.
7. **Kiln House Visit & Quiet Footer** — Restrained studio colophon section featuring fictional atelier location ('Kurokawa Ridge Path 18, [REGION]'), seasonal tea-room viewing hours ('Thursday to Sunday · 11:00–17:00 by Quiet Appointment'), studio care note for raw unglazed stoneware ('Rinse in warm water only; allow tea patina to deepen naturally'), direct inquiry address ([ATELIER_EMAIL]), minimal anchor links, and optional [CREDIT] link—zero calendar years or copyright year strings.
   Layout: Top 1px #D8D0C2 hairline divider above a balanced 3-column studio info ledger and serene bottom strip; stacks cleanly into single column on 390px mobile.
   Motion: None needed; calm stillness anchors the close of the page.

## Assets
- font: Self-hosted OFL fonts installed via npm: @fontsource/cormorant-garamond (400, 500, 600), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/ibm-plex-mono (400, 500), imported in src/main.tsx.
- icon: lucide-react (ISC license) for quiet hairline UI icons (Volume2, VolumeX, ShoppingBag, Flame, Thermometer, Sparkles, X, Check, ArrowRight).
- image: Download https://media.vibefather.ai/assets/bbf0754f-7b2d-48c9-956a-047511ae4719/hero-vessel.webp to public/images/hero-vessel.webp (alt: 'Wood-fired stoneware chawan resting on raw unbleached linen beside a moss-touched river stone in soft north-window daylight'; used in Hero and Vessel #6). Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- image: Download https://media.vibefather.ai/assets/bbf0754f-7b2d-48c9-956a-047511ae4719/vessel-chawan-ash.webp to public/images/vessel-chawan-ash.webp (alt: 'Handmade wood-fired ash-glaze stoneware tea bowl with organic mineral flecks on pale limestone'; used in Catalog Vessel #1). Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- image: Download https://media.vibefather.ai/assets/bbf0754f-7b2d-48c9-956a-047511ae4719/vessel-chawan-shino.webp to public/images/vessel-chawan-shino.webp (alt: 'Hand-carved creamy felspathic shino-glaze stoneware tea bowl with warm iron-rust rim edge on unbleached linen'; used in Catalog Vessel #2). Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- image: Download https://media.vibefather.ai/assets/bbf0754f-7b2d-48c9-956a-047511ae4719/vessel-katakuchi-tenmoku.webp to public/images/vessel-katakuchi-tenmoku.webp (alt: 'Dark kiln-charcoal iron tenmoku-glaze stoneware pouring bowl with warm rust-amber rim transition on weathered stone'; used in Catalog Vessel #3). Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- image: Download https://media.vibefather.ai/assets/bbf0754f-7b2d-48c9-956a-047511ae4719/vessel-caddy-celadon.webp to public/images/vessel-caddy-celadon.webp (alt: 'Pale moss-celadon glazed stoneware tea caddy with wooden lid and fine crackle sheen on pale travertine'; used in Catalog Vessel #4). Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- image: Download https://media.vibefather.ai/assets/bbf0754f-7b2d-48c9-956a-047511ae4719/vessel-incense-stoneware.webp to public/images/vessel-incense-stoneware.webp (alt: 'Raw unglazed dark-flecked stoneware incense vessel on warm sandy limestone in soft studio daylight'; used in Catalog Vessel #5). Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.

## Don'ts
- No calendar years (no 2024, 2025, 2026) or copyright year strings anywhere on the site.
- No hotlinked remote images at runtime: download all six WebP files into public/images/, list them in ASSETS.md, and load them via relative ./images/... paths.
- No external font CDNs, third-party APIs, analytics scripts, or backend form submissions.
- No loud e-commerce sale badges, star ratings, countdown timers, neon gradients, or heavy drop shadows that break Wabi-Sabi stillness.
- No real Japanese kiln names, living ceramicists, or competitor mentions anywhere in code or copy.
- No source maps in dist/ (build.sourcemap: false) and always configure base: './' in vite.config.ts.
- Never hide elements behind opacity: 0 or clip-path waiting for scroll observers; all content must be visible on initial paint and respect prefers-reduced-motion.
- Never auto-play Web Audio before a user click or keypress; always provide an immediately accessible top-bar mute toggle.
- Zero console errors and zero horizontal overflow on both 1440x900 desktop and 390x844 mobile viewports.

---
— Prompt by VibeFather · https://vibefather.ai/t/wabi-sabi-ceramic-atelier-specimen · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
