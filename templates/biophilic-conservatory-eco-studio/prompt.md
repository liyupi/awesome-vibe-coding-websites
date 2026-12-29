# Biophilic Conservatory Eco Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A radiant daylight biophilic living-architecture and indoor conservatory studio website for [BRAND] at [STUDIO_ADDRESS]. Grounded on warm sunlit travertine (#F7F5EE) with deep rainforest canopy green (#1C4332), warm cedar bark (#9B6B43), mist sage (#DCE8DF), sunlit limestone (#EFECE1), and fern leaf accents (#3D7A5A), the site features organic rounded conservatory arches, a real-time HTML5 Canvas and inline SVG dappled leaf-shadow atrium light study, an interactive Room Biome and Air-Purification Plant Planner with live species matching and animated CO2/O2 gauges persisted in localStorage, four arched living-architecture commissions with technical dossiers, a biophilic ornament and mineral swatch specimen, and a gentle gesture-gated acoustic raindrop Web Audio toggle.

- Audience: Living-architecture studios, biophilic interior designers, eco-hospitality founders, botanical installation teams, and frontend engineers studying authentic warm organic design systems.
- Goal: Demonstrate true biophilic web craft—sunlit stone materiality, gently breathing dappled leaf-shadow animation, arched spatial framing, and functional ecological telemetry—built 100% in code with zero stock photos or external requests.
- Tone: Warm, restorative, grounded, and architecturally precise—combining botanical Latin nomenclature, indoor air metrics, cedar-and-travertine material honesty, and calm sunlit clarity with strictly zero calendar years or dates.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build: { sourcemap: false }, and @tailwindcss/vite alongside @vitejs/plugin-react.
  - Import @fontsource/fraunces (400, 500, 600, 700, 400-italic), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/ibm-plex-mono (400, 500) directly in src/main.tsx so every font bundles locally into dist/ with zero external CDN requests.
  - Define reusable warm travertine mineral-grain SVG data-URI surface texture (.travertine-grain), organic conservatory arch frame utility (.conservatory-arch), soft canopy elevation shadow, and botanical divider strokes in src/index.css.
  - Implement src/components/DappledCanopyCanvas.tsx using requestAnimationFrame on an HTML5 Canvas to render gently swaying, soft-edged dappled monstera, palm, and fern leaf shadows drifting across a warm sunlit travertine wall, responding live to solar angle presets (Morning East, High Noon, Golden West) and freezing cleanly on an attractive sunlit composition under prefers-reduced-motion.
  - Implement src/lib/raindropAudio.ts using the Web Audio API to synthesize delicate acoustic water-droplet plinks (short upward pitch-swept sine bubbles with soft natural reverb tail) and optional subtle rain-mist breeze on interaction, initialized strictly after a user gesture and controlled by a visible top-bar Raindrop Audio On/Off switch.
  - Centralize studio copy, 10 indoor botanical air-purification species (with light/humidity curves, CO2/O2 ratings, and bespoke inline SVG leaf paths), 4 living-architecture commissions, 4 room biome presets, and biophilic grammar specs in src/content.ts, persisting the visitor's room biome configuration and selected planting plan in localStorage.

## Variables
- [BRAND] — Fictional biophilic living-architecture studio name (default: "Sylva Atrium Studio"). Fictional architectural conservatory or indoor botanical design studio name.
- [TAGLINE] — Hero editorial biophilic manifesto sentence (default: "Sunlit travertine arches, living canopy acoustics, and self-sustaining indoor ecosystems crafted for restorative spaces."). Calm one-sentence editorial statement displayed under the display headline.
- [STUDIO_ADDRESS] — Fictional studio conservatory street address (default: "142 Fernwood Terrace · Portland"). Invented street address and city.
- [PRIMARY_CTA] — Primary header and hero CTA button label (default: "Configure Your Biome"). Smoothly scrolls to the interactive Room Biome & Plant Planner.
- [CONTACT_EMAIL] — Fictional studio inquiry email (default: "studio@sylva-atrium.example"). Use a fictional .example domain.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/biophilic-conservatory-eco-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Sunlit Travertine `#F7F5EE` — Primary warm architectural limestone ground providing daylight serenity and crisp readability
- Rainforest Canopy `#1C4332` — High-contrast primary display typography, arched frames, primary buttons, and deep foliage ink (WCAG AAA on #F7F5EE)
- Warm Cedar Bark `#9B6B43` — Architectural timber planters, arched trim highlights, active tab underlines, and organic soil warmth
- Mist Sage `#DCE8DF` — Elevated greenhouse specimen panels, botanical match badges, and breathable metric surfaces
- Sunlit Limestone `#EFECE1` — Secondary recessed surface bands, commission dossier panels, and closing conservatory footer
- Fern Leaf Accent `#3D7A5A` — Active biome range sliders, O2 replenishment arc fills, and living species health indicators
- Moss Slate Ink `#365143` — Readable secondary architectural prose, botanical Latin captions, and telemetry labels (WCAG AA on #F7F5EE)
- Dappled Sunbeam `#D8A85B` — Warm daylight angle glints, solar intensity accents, and sunlit archway highlight rings

### Typography
- Biophilic Display & Arch Headings: Fraunces (OFL), weights 400/500/600/700
- Architectural Body & Interactive UI: Plus Jakarta Sans (OFL), weights 400/500/600/700
- Botanical Telemetry & Specimen Indices: IBM Plex Mono (OFL), weights 400/500

### Layout & motion
- Spacing: Generous sunlit architectural cadence inside a max-w-[1280px] centered layout, 24px–36px arched panel padding, thin warm-cedar hairline dividers, and 72px–96px desktop section rhythm (48px on 390px mobile).
- Radius: Organic rounded conservatory geometry: signature domed archway tops (rounded-t-[160px] on hero atrium and commission plates), soft 24px botanical workbench panels, 14px control wells, and full 9999px pebble pills.
- Motion: Unrushed botanical ease (380ms cubic-bezier(0.22, 1, 0.36, 1)) for solar angle shifts, CO2/O2 gauge needle sweeps, and species list filtering.
- Motion: Continuous gentle 60fps dappled leaf-shadow sway across the hero travertine conservatory Canvas, pausing gracefully into a sunlit still composition under prefers-reduced-motion.
- Motion: Soft tactile spring press on light-level pebbles, room presets, and planting-plan toggles accompanied by subtle Web Audio water-droplet plinks when Raindrop Audio is enabled.
- Motion: Every section renders completely visible on initial paint (zero opacity: 0 or clip-path IntersectionObserver reveal traps) and respects prefers-reduced-motion.
- Imagery: 100% pure code-crafted biophilic visual architecture: a live HTML5 Canvas dappled leaf-shadow sunlight projector framed inside a multi-layered inline SVG travertine conservatory arch with potted botanical silhouettes, 10 bespoke inline SVG botanical leaf specimens, 4 arched architectural atrium elevations, and SVG biophilic grammar diagrams—zero stock photos or external raster assets.

## Pages & Sections
### Biophilic Conservatory Eco Studio (`index.html`)
1. **Sunlit Travertine & Raindrop Audio Header** — Warm translucent travertine sticky navigation bar (#F7F5EE/95 with subtle cedar hairline border). Left side pairs a bespoke inline SVG arched-frond studio emblem with [BRAND] in Fraunces 600. Center provides 4 spaced navigation links ('Conservatory', 'Biome Planner', 'Commissions', 'Design Grammar'). Right side holds a tactile mist-sage 'Raindrop Audio: Off / On' toggle pill (glowing in #1C4332 rainforest canopy with animated water-drop indicator when active, playing a gentle soft droplet chime on activation) and the primary canopy-green button ([PRIMARY_CTA]).
   Layout: Sticky 76px bar inside max-w-[1280px]; collapses cleanly on 390px mobile keeping the brand emblem, title, Raindrop Audio toggle, and menu trigger aligned in one row with zero horizontal overflow.
   Motion: Smooth 260ms warm-cedar underline glide on hover; toggling Raindrop Audio triggers a soft resonant acoustic droplet triad.
2. **Hero Living Conservatory & Dappled Leaf-Shadow Arch** — A sunlit 12-column biophilic storefront combining architectural calm with immediate visual life. Left column (5 cols) presents an IBM Plex Mono botanical eyebrow ('BIOPHILIC SPECIMEN · [STUDIO_ADDRESS]'), sculptural Fraunces display headline ('Architecture That Breathes With Daylight'), [TAGLINE] in Plus Jakarta Sans, primary canopy-green CTA ([PRIMARY_CTA]) beside a cedar-outlined button ('View Commissions'), and a 3-column ecological benchmark strip ('+42% O2 Microclimate Lift', '180+ Interior Atriums', '-8.5 dB Foliage Acoustics'). Right column (7 cols) showcases the centerpiece **Dappled Leaf-Shadow Travertine Conservatory Arch**: a tall domed-arch frame (`rounded-t-[180px]`) layering a live HTML5 Canvas dappled sunlight & swaying monstera/fern shadow projection behind crisp inline SVG travertine masonry ribs, a sculpted warm-cedar planter bench, and architectural indoor palms/ferns, plus a subtle floating telemetry badge showing live Ambient Lux and Canopy Shade ratio. Directly below the arch sit 3 interactive Solar Angle pebbles ('Morning East · 820 lux', 'High Noon · 2,400 lux', 'Golden West · 1,150 lux') that immediately shift the Canvas sunbeam direction, travertine warmth tint, and shadow sway cadence.
   Layout: 12-column daylight editorial split (5 cols Fraunces typography & metrics / 7 cols tall domed-arch live Canvas + SVG conservatory showcase) inside max-w-[1280px]; stacks harmoniously on 390px mobile with the arched atrium fully framed and legible.
   Motion: Continuous gentle leaf-shadow sway on the Canvas, smooth 420ms solar-angle light-temperature crossfade, and graceful static sunlit rendering under prefers-reduced-motion.
3. **Interactive Room Biome & Air-Purification Plant Planner** — The signature interactive tool where visitors configure their indoor space and watch botanical recommendations and air-purification telemetry respond live. Top bar offers 4 one-click Room Archetype presets ('Sunlit Reading Lounge', 'Cedar Timber Studio', 'Sky-Lit Gallery Atrium', 'Mist Bath Sanctuary'). Left workbench column (5 cols) holds tactile warm-limestone controls: (1) **Daylight Exposure** selector with 4 arched buttons (`Low Shade · 150 lux`, `Dappled Indirect · 650 lux`, `Bright Filtered · 1,400 lux`, `Direct Atrium · 2,800 lux`), (2) **Relative Humidity** precision slider (`25% – 85% RH`, default `58%`) with mist-sage progress fill, (3) **Room Floor Area** slider (`18 m² – 180 m²`, default `64 m²`), and (4) a live **Custom Planting Plan Summary** showing pinned species count, recommended cedar planter volume (L), and weekly watering rhythm, with a 'Reset Biome' button. Right response column (7 cols) displays: (a) a **Live Air-Purification Telemetry Strip** featuring two animated semicircular SVG gauges—**CO2 Scrubbing Rate (`ppm/hr`)** and **O2 Replenishment (`L/hr`)**—paired with live **VOC Filtration Index (`%`)** and **Acoustic Dampening (`-dB`)** readouts that recalculate seamlessly from light, humidity, area, and pinned species; and (b) a responsive 2-column grid of **Matched Indoor Botanical Species** filtered and scored live from a 10-species library (e.g., *Monstera deliciosa*, *Nephrolepis exaltata* Boston Fern, *Ficus lyrata*, *Calathea orbifolia*, *Chamaedorea elegans*, *Spathiphyllum wallisii*, *Zamioculcas zamiifolia*, *Philodendron verrucosum*, *Asplenium nidus*, *Dracaena marginata*). Each species card features a bespoke inline SVG leaf specimen silhouette, match score badge (`98% Match`), ideal lux & RH range, O2 contribution, and an interactive '+ Add to Plan / In Plan' toggle persisted in localStorage.
   Layout: 12-column arched studio planner inside a mist-sage and warm-travertine workbench container (max-w-[1280px]); collapses smoothly to a single stacked column on 390px mobile with full-width sliders and touch-friendly species cards.
   Motion: Smooth 360ms SVG stroke-dashoffset arc sweeps on CO2 and O2 gauges, gentle card re-ranking highlight on biome changes, and soft acoustic raindrop plink when pinning species with audio enabled.
4. **Living Architecture Commissions & Conservatory Dossiers** — Four tall domed-arch project plates (`rounded-t-[140px]`) showcasing [BRAND]'s completed interior living-architecture commissions: (1) **01 · Cedar & Ferns Reading Atrium** (Portland · 110 m² · Dappled North Skylight), (2) **02 · Travertine Rain Courtyard** (Lisbon · 240 m² · High-Humidity Mist Wall), (3) **03 · Moss-Acoustic Listening Salon** (Kyoto · 68 m² · Low-Light Bryophyte Panels), and (4) **04 · Canopy Terrarium Design Lab** (Zurich · 165 m² · Full-Spectrum Glass Vault). Each arched card is crowned by a distinct bespoke inline SVG architectural conservatory elevation rendered in travertine, cedar, and canopy-green linework, displaying key ecological stats and an interactive 'Inspect Ecological Dossier' button that expands a clean inline technical sheet detailing species count, daylight factor, acoustic absorption (-dB), irrigation loop type, and material palette—plus a 'Load Biome in Planner' shortcut that populates the interactive planner above.
   Layout: 4-column desktop / 2-column tablet / 1-column mobile gallery of domed-arch plates inside max-w-[1280px] with an accessible inline expandable commission dossier panel.
   Motion: Gentle 280ms elevation lift with warm sunbeam rim tint on hover and calm 320ms dossier expansion.
5. **Biophilic Design Grammar & Botanical Pigment Swatches** — Three editorial craft plates articulating the core principles of biophilic web and spatial design, each paired with a crisp bespoke inline SVG architectural diagram: (1) **I · Organic Arch Proportion** (replacing sharp industrial boxes with sunlit semicircular masonry vaults and pebble radii that echo botanical stems), (2) **II · Circadian Dappled Light** (layering living canopy shadow movement over warm mineral stone so interfaces shift softly rather than glaring harshly), and (3) **III · Honest Mineral & Timber Contrast** (grounding dark rainforest-canopy ink #1C4332 on travertine #F7F5EE and cedar #9B6B43 for effortless readability). Below runs an interactive 6-chip **Botanical & Mineral Swatch Bar** (`#F7F5EE`, `#1C4332`, `#9B6B43`, `#DCE8DF`, `#3D7A5A`, `#D8A85B`) where clicking any rounded stone chip copies its HEX value to the clipboard with an instant confirmation pill.
   Layout: 3-column balanced design-grammar cards (28px gaps) over a responsive 6-chip horizontal swatch strip inside max-w-[1280px]; stacks cleanly to 1 column on 390px mobile.
   Motion: Crisp cedar hairline highlight on hover and subtle copy confirmation pill fade.
6. **Conservatory Studio Colophon & Footer** — A warm sunlit limestone closing band (#EFECE1) separated by a full-width bespoke inline SVG arched-fern botanical frieze. Presents [BRAND]'s arched-leaf emblem and concise biophilic ethos, studio conservatory address ([STUDIO_ADDRESS]), visiting hours ('Tuesday to Sunday · 09:00–18:00'), inquiry email ([CONTACT_EMAIL]), quick anchor links, and optional [CREDIT] link—strictly zero calendar years or dated copyright stamps anywhere.
   Layout: 3-column balanced footer inside max-w-[1280px] framed by subtle cedar top hairline; stacks neatly on 390px mobile with zero overflow.
   Motion: Calm stillness with warm fern-green underline transitions on hover.

## Assets
- font: Self-hosted OFL fonts installed via npm: @fontsource/fraunces (400, 500, 600, 700, 400-italic), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/ibm-plex-mono (400, 500), imported directly in src/main.tsx.
- icon: lucide-react (ISC license) for clean functional controls (Droplets, Volume2, VolumeX, Sun, CloudSun, Wind, Sprout, Check, Copy, Plus, RotateCcw, ArrowRight, Menu, X, Leaf, Sparkles) paired with bespoke inline SVG conservatory arches, botanical leaf specimens, and architectural elevations.
- image: 100% pure code-crafted artwork: HTML5 Canvas dappled leaf-shadow light projector inside a bespoke inline SVG travertine conservatory arch, 10 inline SVG indoor plant leaf illustrations, 4 arched architectural elevation plates, and 3 biophilic design grammar diagrams—zero external image URLs or paid raster generation.

## Don'ts
- No calendar years (no 2023, 2024, 2025, 2026) or dates anywhere in visible front-end copy, project cards, or footer.
- No external font CDNs, remote audio files, stock photo URLs, third-party APIs, or paid raster image generation.
- No cold corporate gray or sterile neon-green styling; keep the sunlit warm travertine (#F7F5EE), deep rainforest canopy (#1C4332), warm cedar bark (#9B6B43), and mist sage (#DCE8DF) palette authentic throughout.
- No low-contrast light sage text on white or travertine; keep all body copy in #1C4332 rainforest canopy or #365143 moss slate (WCAG AA/AAA on #F7F5EE).
- No real architecture studios, botanical gardens, or competitor names anywhere in code or copy.
- No hidden sections gated on opacity: 0 or clip-path IntersectionObserver traps; every section must render visible on first paint and respect prefers-reduced-motion.
- No source maps in dist/ (build.sourcemap: false) and always configure Vite with base: './'.
- Centralize all species data, commissions, presets, and copy in src/content.ts with zero horizontal overflow at 1440x900 desktop and 390x844 mobile.

---
— Prompt by VibeFather · https://vibefather.ai/t/biophilic-conservatory-eco-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
