# Solarpunk Botanical Microgrid Specimen

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A radiant, museum-grade Solarpunk botanical microgrid and eco-architecture specimen website for [BRAND] in [DISTRICT_COORDS]. Built on sunlit parchment ivory (#F7F4EA), botanical canopy emerald (#15614C), warm solar brass (#D99B26), and earthen terracotta (#C86442), the layout unites graceful Art Nouveau organic arch dividers and intricate bespoke inline SVG botanical-solar illustrations with an interactive neighborhood clean-energy microgrid simulator (toggling Bright Daylight, Passing Clouds, and Monsoon Rain to rebalance solar canopy, helical wind turbines, rainwater cisterns, and hydroponic towers live), a filterable community seasonal harvest calendar with localStorage reservation state, an eco-material craft study, and gentle gesture-gated Web Audio acoustic wind-chime ticks with a prominent top-bar mute toggle.

- Audience: Regenerative architects, urban sustainability organizers, climate educators, civic designers, and creative engineers seeking a vibrant, sunlit Solarpunk design system.
- Goal: Illustrate hopeful eco-futurist architecture and cooperative clean-energy balance through an immediately playable microgrid simulation, tactile Art Nouveau botanical craft, and practical seasonal harvest stewardship.
- Tone: Radiant, grounded, botanical, and civic-minded—concrete kilowatt balances, rainwater liters, crop yields, and sunlit architectural optimism with zero corporate greenwashing or calendar years.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build: { sourcemap: false }, and @tailwindcss/vite alongside @vitejs/plugin-react.
  - Import @fontsource/fraunces (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/ibm-plex-mono (400, 500, 600) directly in src/main.tsx so every font is self-hosted inside dist/ with zero external CDN requests.
  - Define reusable Solarpunk parchment, brass-filigree border, and Art Nouveau organic arch frame utilities in src/index.css alongside a subtle inline SVG parchment paper fiber grain (2.5% opacity, pointer-events: none).
  - Build src/lib/chimes.ts using the Web Audio API to synthesize delicate acoustic bamboo-and-brass wind-chime ticks (filtered harmonic partials with warm wooden resonance and soft tail) initialized strictly after user gesture and controlled by a visible top-bar Wind Chimes On/Off toggle.
  - Keep all district metadata, weather simulation curves, subsystem specs, seasonal harvest crops, architectural craft plates, and commons hours inside src/content.ts keyed by section, persisting active weather preference and reserved harvest baskets in localStorage.

## Variables
- [BRAND] — Eco-community and vertical garden commons name (default: "Verdant Helios Commons"). Fictional Solarpunk neighborhood microgrid and botanical commons name.
- [TAGLINE] — Eco-futurist commons thesis sentence (default: "Living vertical gardens, sunlit brass solar canopies, and cooperative neighborhood clean power."). Concise optimistic statement placed below the hero serif headline.
- [DISTRICT_COORDS] — Fictional terraced district location (default: "Helios Ridge Terraces · Sunbelt Ward 04"). Fictional civic district name shown in the architectural eyebrow and footer.
- [PRIMARY_CTA] — Primary hero and header action button (default: "Open Microgrid Sim"). Smoothly scrolls to the interactive neighborhood clean-energy simulator.
- [COMMONS_EMAIL] — Fictional community stewardship email (default: "commons@verdant-helios.example"). Use a fictional .example domain.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/solarpunk-botanical-microgrid-specimen in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Sunlit Parchment Ivory `#F7F4EA` — Primary warm daylight architectural paper canvas background
- Botanical Canopy Emerald `#15614C` — Signature deep Solarpunk green for headings, Art Nouveau arch strokes, canopy structures, and primary interactive surfaces
- Warm Solar Brass `#D99B26` — Luminous photovoltaic gold accent for solar generation gauges, Art Nouveau sunburst filigree, active weather pills, and sunlit paths
- Terracotta Hearth `#C86442` — Warm earthen ceramic accent for harvest yield badges, evaporative brick highlights, and secondary organic buttons
- Sage Glasshouse Surface `#EAF0E6` — Soft botanical-tinted container surface for microgrid control bays, telemetry cards, and reservation drawers
- Sunbaked Limestone `#EDE7D6` — Warm archival stone card surface for architectural craft plates and harvest calendar entries
- Deep Forest Ink `#122B23` — High-contrast primary editorial typography and botanical schematic linework (WCAG AAA on #F7F4EA)
- Moss Slate Muted `#4A635A` — Secondary telemetry captions, botanical latin labels, and stewardship notes (WCAG AA on #F7F4EA)
- Meadow Mint Glow `#73C29B` — Live clean-energy conduit pulse, thermal battery surplus fill, and active hydroponic mist flow

### Typography
- Organic Art Nouveau Serif Display: Fraunces (OFL), weights 500/600/700
- Humane Civic UI Body: Plus Jakarta Sans (OFL), weights 400/500/600/700
- Kilowatt Telemetry & Harvest Indices: IBM Plex Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Airy botanical architectural cadence inside a max-w-[1320px] centered layout framed by graceful full-width inline SVG Art Nouveau organic arch dividers, generous 24px–32px card padding, and 72px–96px desktop section rhythm (48px on 390px mobile).
- Radius: Organic arched geometry combining arched top vaults (rounded-t-[140px] on signature botanical plates), smooth 20px–24px cards (rounded-3xl), and full capsule pills for weather toggles and harvest filters.
- Motion: Graceful, organic transitions (320ms–480ms cubic-bezier(0.22, 1, 0.36, 1)) evoking sunlit leaves swaying in warm breeze.
- Motion: Interactive microgrid SVG energy conduits animate smooth directional flow pulses whose speed and color shift dynamically as visitors toggle Bright Daylight, Passing Clouds, and Monsoon Rain (amber brass for solar, mint for wind, soft blue-emerald for hydro/mist).
- Motion: Hero architectural botanical diorama subtly animates helical wind-spire rotation, drifting golden light motes, and raindrop streaks matching the live weather selection.
- Motion: Every section renders visible by default on first paint (never gated on opacity: 0 or clip-path), and all ambient SVG/Canvas animations pause cleanly when prefers-reduced-motion is active.
- Imagery: 100% bespoke code-crafted Solarpunk artwork: intricate Art Nouveau inline SVG organic arch dividers with curving botanical tendrils and solar brass sunbursts, a detailed multi-layer architectural SVG diorama of glasshouse arches + solar canopies + helical wind turbines + terraced gardens, six original inline SVG botanical crop etchings, and an animated SVG neighborhood energy-flow schematic—zero external images or stock photos.

## Pages & Sections
### Solarpunk Botanical Microgrid Specimen (`index.html`)
1. **Art Nouveau Canopy Header** — Sunlit parchment header (#F7F4EA) bordered beneath by a fine #D99B26 solar brass double-rule with tiny centered botanical leaf flourish. Left side pairs a bespoke inline SVG sunburst-leaf emblem with [BRAND] in Fraunces 600. Center provides 4 anchor links ('Microgrid Sim', 'Harvest Calendar', 'Architecture', 'Commons'). Right side holds a prominent tactile 'Chimes: Off / On' Web Audio toggle pill (brass-accented bell/wind icon), a live 'Basket (N)' badge showing reserved harvest shares, and the emerald [PRIMARY_CTA] pill button.
   Layout: Sticky 72px header inside max-w-[1320px] with clean responsive collapse into an ivory botanical menu tray on 390px mobile while keeping the brand emblem, Chimes toggle, and Basket pill accessible with zero overflow.
   Motion: Gentle 260ms emerald-to-brass hover glide; enabling Wind Chimes plays a delicate pentatonic bamboo-brass two-note shimmer.
2. **Sunlit Botanical Hero & Living Architectural Diorama** — Expansive Solarpunk opening framed by organic arch geometry. Left column (5 cols) features a warm solar-brass mono eyebrow ('SOLARPUNK CIVIC SPECIMEN · [DISTRICT_COORDS]'), poetic Fraunces 600 display headline ('Where Sunlight Feeds Both Grid and Garden'), [TAGLINE] in Plus Jakarta Sans, emerald primary CTA ([PRIMARY_CTA]) beside a terracotta-outlined secondary pill ('Browse Harvest Calendar'), and a 3-column live architectural strip synced to the simulator ('Solar Canopy Output', 'Rainwater Stored', 'Active Hydro Towers'). Right column (7 cols) presents an intricate bespoke inline SVG Art Nouveau arched architectural diorama of [BRAND]: soaring glasshouse vaults, curved brass photovoltaic canopies, rotating helical rooftop wind spires, cascading vertical ivy planters, and sunlit pedestrian walkways whose sky tint, golden sunbeams, drifting clouds, or gentle rain streaks respond dynamically to the active weather state.
   Layout: 12-column editorial split (5 cols copy / 7 cols vaulted SVG diorama framed in an Art Nouveau brass-trimmed arch) with balanced margins; stacks cleanly on 390px mobile with full-width scalable SVG diorama.
   Motion: Slow gentle helical wind turbine rotation and floating sunlit energy particles in the diorama SVG; crisp zero-lag weather sky crossfade.
3. **Interactive Neighborhood Clean-Energy Microgrid Simulator** — The playable engineering centerpiece of [BRAND], separated from the hero by a sweeping inline SVG Art Nouveau vine-and-sunburst arch divider. Top control bar features 3 large tactile weather toggles—'Bright Daylight' (solar brass active glow, 94% irradiance), 'Passing Clouds' (balanced emerald-amber mix, brisk breeze), and 'Monsoon Rain' (deep canopy emerald + rainwater surge, brisk gusts)—plus a 'District Load' segmented selector ('Quiet Dawn 48 kW', 'Commons Noon 74 kW', 'Evening Lanterns 62 kW'). Main 12-column workbench pairs: (Left 7 cols) a live Interactive Microgrid Energy-Flow Diagram built in crisp inline SVG showing 4 interconnected civic nodes—'Solar Leaf Canopy', 'Helical Wind Spires', 'Rainwater & Hydroponic Towers', and 'Salt-Thermal Battery Vault'—connected by animated dotted flow conduits to 'Neighborhood Terraces', with live kW badges pulsing directly on each node; and (Right 5 cols) interactive subsystem toggle cards (visitors can click any of the 4 subsystems to toggle Active/Maintenance and watch remaining sources + thermal battery rebalance immediately!), live Net Balance readout ('+18.4 kW Surplus Charging' or 'Thermal Buffer Active'), Battery Reserve bar (%), Hydroponic Mist Humidity (%), and Daily Clean Energy Autonomy score.
   Layout: Full-width Sage Glasshouse (#EAF0E6) and Sunbaked Limestone (#EDE7D6) double-panel container inside max-w-[1320px] with brass 1px hairline framing and 24px corners; cleanly stacks diagram above subsystem controls on 390px mobile.
   Motion: Animated SVG stroke-dashoffset energy conduits speed up or slow down proportionally to live kilowatt flow; numeric kW counters and gauge arcs transition smoothly (400ms ease-out) accompanied by soft wind-chime ticks on weather toggle.
4. **Community Seasonal Harvest Calendar & Basket Ledger** — Warm civic stewardship showcase celebrating the vertical gardens fed by the microgrid, opened by an Art Nouveau botanical filigree divider. Includes a season-cycle pill bar ('Early Bloom', 'High Sun', 'Late Amber', 'Cool Mist' — strictly zero calendar years!) and terrace zone filter pills ('All Terraces', 'Sun Canopy', 'Hydro Towers', 'Orchard Arches', 'Herb Cloister') plus a live Harvest Basket summary bar. Displays 6 detailed crop harvest cards in Sunbaked Limestone (#EDE7D6) with brass arch accents and bespoke inline SVG botanical line illustrations: (1) 'Sunburst Dwarf Meyer Citrus' — Orchard Arches, High Sun, 42 kg yield, 92% rainwater loop; (2) 'Emerald Genovese & Saffron Basil' — Hydro Towers, High Sun, 28 kg yield, 96% closed-loop mist; (3) 'Terracotta Fig Cluster' — Sun Canopy, Late Amber, 56 kg yield, 88% drip-fed; (4) 'Velvet Pearl Oyster Mushrooms' — Cool Mist Vault, Cool Mist, 34 kg yield, 94% humidity capture; (5) 'Climbing Glasshouse Snow Peas' — Orchard Arches, Early Bloom, 39 kg yield, 91% rainwater loop; (6) 'Golden Meadow Chamomile' — Herb Cloister, Early Bloom, 19 kg yield, 89% dew harvest. Each card lets visitors toggle 'Reserve Share' / 'In Basket' (persisted to localStorage) and open a clean inline Commons Harvest Basket drawer showing selected shares, pickup terrace window, and zero-backend confirmation note.
   Layout: Filter strip above a 3-column × 2-row arched botanical card grid (24px gutters) with generous breathing room; adapts smoothly to 1-column cards on 390px mobile.
   Motion: Delicate 300ms brass border glow and subtle botanical SVG scale on card hover; gentle wind-chime note when reserving a harvest share.
5. **Solarpunk Craft Architecture & Material Swatch Study** — Museum-grade design-system study illustrating the material and graphic grammar of Solarpunk. Left/Top displays 3 tall Art Nouveau arched specimen plates: (1) '01 · Evaporative Terracotta Louvers' — fluted porous clay facades (#C86442) that cool summer air naturally by 6°C before it enters residential atriums; (2) '02 · Brass-Framed Organic Photovoltaics' — semi-transparent emerald-and-brass leaf skylights (#D99B26 / #15614C) generating clean power while filtering dappled light to shade-loving herbs; (3) '03 · Living Greywater Bio-Arches' — terraced reed and charcoal root beds recycling 93% of household rinse water back into vertical irrigation. Below the 3 plates sits a compact Interactive Solarpunk Token Strip letting visitors click any of the 5 core swatches (#F7F4EA, #15614C, #D99B26, #C86442, #73C29B) to copy its hex value and inspect its architectural craft role.
   Layout: 3-column tall arched specimen cards (rounded-t-[120px] rounded-b-2xl) above a sleek horizontal swatch strip; collapses cleanly to 1-column arched cards on 390px mobile.
   Motion: Gentle 320ms lift and solar-brass filigree highlight on hover; copied badge confirmation with wind-chime tick.
6. **Commons Colophon & Sunlit Footer** — Grounded botanical closing band separated by an Art Nouveau inverted arch filigree rule. Presents [BRAND] sunburst-leaf seal and brief civic charter note, fictional commons location ([DISTRICT_COORDS]), open glasshouse visiting hours ('Wednesday to Sunday · 08:30–18:30 Sunlit Tours'), community email ([COMMONS_EMAIL]), quick anchor links, and optional [CREDIT] link—strictly zero calendar years or copyright dates.
   Layout: Balanced 3-column architectural footer inside max-w-[1320px] on #EDE7D6 tinted parchment with 1px #D99B26 top border; stacks neatly into single column on 390px mobile.
   Motion: Calm stillness with subtle brass link underlines on hover.

## Assets
- font: Self-hosted OFL fonts installed via npm: @fontsource/fraunces (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/ibm-plex-mono (400, 500, 600), imported directly in src/main.tsx.
- icon: lucide-react (ISC license) for crisp botanical and telemetry icons (Sun, Cloud, CloudRain, Wind, Droplets, BatteryCharging, Leaf, Sprout, Volume2, VolumeX, ShoppingBasket, Check, Copy, Menu, X) paired with bespoke Art Nouveau inline SVG arch dividers and plant etchings.
- image: All architectural glasshouse dioramas, Art Nouveau organic arch dividers, neighborhood microgrid flow schematics, and six botanical crop illustrations are crafted 100% in code via intricate inline SVG artwork and subtle procedural parchment grain—zero external image URLs or paid generated rasters.

## Don'ts
- No calendar years (no 2024, 2025, 2026) or copyright year strings anywhere on the site.
- No external font CDNs, stock photo hotlinks, remote audio files, third-party APIs, or backend submissions.
- No dark dystopian neon cyberpunk aesthetics or harsh pure-black backgrounds that betray sunlit Solarpunk botanical warmth.
- No real renewable energy companies, architectural firms, real-estate developments, or competitor names anywhere in code or copy.
- No hidden sections gated by opacity: 0 or clip-path IntersectionObserver traps; every section must render visible on first paint and respect prefers-reduced-motion.
- No source maps in dist/ (build.sourcemap: false) and use relative Vite asset paths (base: './').
- Keep all copy, weather curves, microgrid telemetry, harvest crops, and architectural plates centralized in src/content.ts with zero horizontal overflow at 1440x900 desktop and 390x844 mobile.

---
— Prompt by VibeFather · https://vibefather.ai/t/solarpunk-botanical-microgrid-specimen · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
