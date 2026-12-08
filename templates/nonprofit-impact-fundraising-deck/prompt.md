# Nonprofit Impact Fundraising Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An 11-slide 16:9 interactive annual impact report and donor fundraising deck for [ORG_NAME], a fictional coastal mangrove and blue-carbon reforestation nonprofit operating across [REGION]. Engineered strictly to executive slide-deck standards: keyboard (`←`/`→`/`Space`/`Home`/`End`), touch swipe, click arrows, subtle bottom progress bar + slide counter (`01 / 11`), `G` thumbnail overview grid, `N` speaker notes drawer with live presentation timer, `F` fullscreen toggle, and a dedicated `@media print` stylesheet printing exactly one clean 16:9 slide per page with UI chrome hidden. Visual craft fuses warm documentary photography (6 cohesive sunlit coastal photographs) with restrained typography and two genuine interactive slides: an Interactive Grant Impact Calculator (slide grant amount from $5,000 to $250,000 or click Patron/Watershed/Anchor presets to calculate restored coastal hectares, native saplings planted, local steward work-days, and projected storm-surge protection live) and an Interactive Fund-Allocation SVG Donut Chart (click slices — 84% Field Restoration, 9% Ecological Monitoring, 7% Core Stewardship — to inspect audited line items).

- Audience: Environmental nonprofits, climate conservation foundations, philanthropy directors, and impact grantmaking teams.
- Goal: Move institutional donors and family foundations from emotional urgency to verified ecological accountability in an unforgettable browser-native slide deck.
- Tone: Warm documentary dignity, ecological rigor, transparent financial stewardship.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/fraunces (400, 500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Keep all 11 slide payloads, speaker notes, grant calculator conversion multipliers, fund allocation breakdown slices, community stories, 3-year milestones, and donor tiers in src/content.ts.
  - Download all 6 generated photographs into public/images/ and reference via ./images/<file>.

## Variables
- [ORG_NAME] — Nonprofit name (default: "Tideward Collective"). Fictional coastal reforestation nonprofit name
- [REGION] — Restoration basin (default: "Indo-Pacific Tidal Estuaries"). Fictional coastal operating region
- [DECK_TITLE] — Cover headline (default: "Rebuilding living coastlines, one estuary at a time."). 6-10 word editorial deck title
- [CAMPAIGN_GOAL] — Fundraising goal (default: "$3.6M Coastal Fund"). Target campaign funding amount
- [DONOR_EMAIL] — Partnerships email (default: "grants@tideward.example"). Fictional donor partnerships email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/nonprofit-impact-fundraising-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Coastal Limestone `#F6F2E9` — Primary warm editorial slide canvas
- Deep Mangrove Teal `#123B35` — Cover slide backdrop, high-contrast typographic ink & active chrome
- Tidal Terracotta `#C4623B` — Warm donor highlight, active progress bar & CTA accent
- Kelp Leaf Sage `#4D8A6B` — Ecological growth metrics, chart segments & restored hectares indicator
- Warm Sand Surface `#EAE3D4` — Secondary data cards, calculator box & speaker notes tray
- Estuary Ink `#1A2522` — Crisp readable body typography on limestone slides

### Typography
- Editorial serif slide titles & pull quotes: Fraunces (OFL), weights 400/500/600/700
- Scannable slide points, labels & donor UI: Plus Jakarta Sans (OFL), weights 400/500/600/700
- Hectares, carbon tonnes, grant USD & slide counters: JetBrains Mono (OFL), weights 400/500

### Layout & motion
- Spacing: True 16:9 viewport-fitted presentation stage on desktop with clean scroll-safe responsive scaling on 390px mobile, generous 48px-64px inner slide margins, and restrained visual density (never text walls).
- Radius: Soft organic editorial frames (12px photography frames, 8px metric cards, pill control deck bar).
- Motion: Crisp horizontal slide cross-fade transitions with zero jarring bounce.
- Motion: Live interactive SVG donut highlight & smooth grant calculator number feedback.
- Motion: Keyboard shortcut toast hints and full prefers-reduced-motion compliance.
- Imagery: Six cohesive warm sunlit documentary photographs: aerial golden-hour mangrove estuary hero, hands planting young mangrove propagules in coastal nursery, field marine ecologist measuring tidal water clarity, artisanal wooden skiff along restored emerald shoreline, coastal village cooperative seed-sorting table, and calm twilight estuary horizon.

## Pages & Sections
### [ORG_NAME] — Annual Impact & Fundraising Deck (`index.html`)
1. **Presentation Chrome Bar & Modals (G Grid, N Speaker Notes + Timer, F Fullscreen, Print PDF)** — Minimal translucent top/bottom presentation controls (hidden in @media print): [ORG_NAME] badge, slide counter (`01 / 11`), quick buttons for Grid (`G`), Notes (`N` toggling speaker notes drawer with Start/Pause/Reset timer), Fullscreen (`F`), and `Print / Save PDF`, plus subtle Tidal Terracotta bottom progress bar and left/right edge click zones.
   Layout: Fixed low-profile floating HUD framing the centered 16:9 slide stage cleanly without obstructing slide copy.
   Motion: Crisp modal fade for Grid Overview and Notes drawer.
2. **Slides 01–04: Cover, Coastal Crisis, Our Restoration Model & Impact Numbers** — Slide 01 (Cover): Deep Mangrove Teal full-bleed split featuring ./images/hero-estuary.webp, [ORG_NAME] mark, Fraunces display H1 ([DECK_TITLE]), [REGION] & [CAMPAIGN_GOAL] eyebrow. Slide 02 (The Coastal Crisis): 3 stark quantified vulnerability cards (42% mangrove canopy lost, $18B annual storm damage, 14M shoreline families exposed) paired with ./images/shoreline-skiff.webp. Slide 03 (Community-Led Model): 3-step restoration loop (Local Nurseries → Hydrological Re-wetting → 5-Year Satellite & Field Verification) paired with ./images/nursery-seedlings.webp. Slide 04 (Proven Impact Scoreboard): 4 oversized Fraunces KPI tiles (4,820 Hectares Restored, 3.1M Native Saplings, 1,460 Local Steward Jobs, 91% 3-Year Survival Rate).
   Layout: Each slide strictly composed for a single 16:9 frame with balanced photo-to-type negative space and zero overflow.
   Motion: Smooth slide transitions.
3. **Slides 05–07: Interactive Grant Impact Calculator, Transparent Fund Allocation & Ecological Science** — Slide 05 (Interactive Grant Impact Calculator): Signature interactive slide — slide grant amount from $5,000 to $250,000 (or click $15k Village Nursery / $50k Estuary Corridor / $150k Basin Anchor presets) to dynamically compute Hectares Restored, Saplings Planted, Steward Work-Days Funded, and Households Buffered. Slide 06 (Transparent Fund Allocation): Interactive SVG Donut Chart (84% Field Restoration & Local Payroll, 9% Field Science & eDNA Monitoring, 7% Governance & Audit) — clicking any segment updates the audited breakdown ledger on the right. Slide 07 (Field Verification & Science): Split visual slide with ./images/field-ecologist.webp and 3 verifiable monitoring indicators (Drone Lidar Canopy, Tidal Salinity Logs, Open Public Ledger).
   Layout: 16:9 two-column interactive workbenches with comfortable touch targets on mobile and crystal readability at 1440x900.
   Motion: Reactive slider & SVG segment selection.
4. **Slides 08–11: Community Steward Spotlights, 3-Year Roadmap, Donor Tiers & Pledge Call-to-Action** — Slide 08 (Community Stewards): Editorial portrait spread pairing ./images/community-cooperative.webp with 2 grounded fictional local nursery lead quotes and household income lift metrics. Slide 09 (3-Year Watershed Roadmap): Clean 3-phase horizontal SVG milestone track (Phase I: 1,200 ha Expansion → Phase II: 6 Regional Seed Banks → Phase III: Self-Sustaining Coastal Endowment). Slide 10 (Donor Partnership Tiers): 3 clean institutional columns (Estuary Ally $25k+, Watershed Partner $75k+, Basin Anchor $200k+) with interactive 'Select Tier' highlight. Slide 11 (Join the Campaign): Luminous closing slide anchored by ./images/twilight-horizon.webp, [CAMPAIGN_GOAL], interactive Pledge Interest drawer (persisted in localStorage), and direct contact [DONOR_EMAIL].
   Layout: 16:9 balanced editorial closing arc; @media print renders all 11 slides cleanly one-per-page in landscape A4/Letter.
   Motion: Clean tier selection & pledge confirmation modal.

## Assets
- image: Download https://media.vibefather.ai/assets/621e429b-2648-4041-96bb-f395a94fbd39/hero-estuary.webp to public/images/hero-estuary.webp — Golden-hour aerial editorial photograph of lush emerald coastal mangrove channels meeting calm turquoise tidal water (Slide 01 Cover). Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- image: Download https://media.vibefather.ai/assets/621e429b-2648-4041-96bb-f395a94fbd39/nursery-seedlings.webp to public/images/nursery-seedlings.webp — Warm sunlit close-up documentary photograph of rows of vibrant young green mangrove seedlings growing in biodegradable woven pots at an open-air coastal nursery (Slide 03). Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- image: Download https://media.vibefather.ai/assets/621e429b-2648-4041-96bb-f395a94fbd39/shoreline-skiff.webp to public/images/shoreline-skiff.webp — Warm editorial photograph of a traditional handcrafted wooden skiff moored quietly beside dense coastal mangrove roots at low tide in soft morning mist (Slide 02). Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- image: Download https://media.vibefather.ai/assets/621e429b-2648-4041-96bb-f395a94fbd39/field-ecologist.webp to public/images/field-ecologist.webp — Sunlit documentary photograph of a fictional coastal field biologist wearing a wide linen sunhat examining young mangrove leaves along a shallow crystal tidal creek (Slide 07). Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- image: Download https://media.vibefather.ai/assets/621e429b-2648-4041-96bb-f395a94fbd39/community-cooperative.webp to public/images/community-cooperative.webp — Warm documentary photograph of coastal village cooperative members sorting freshly harvested mangrove propagules on woven reed mats under dappled palm shade (Slide 08). Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- image: Download https://media.vibefather.ai/assets/621e429b-2648-4041-96bb-f395a94fbd39/twilight-horizon.webp to public/images/twilight-horizon.webp — Serene wide editorial landscape photograph of a restored coastal wetland estuary reflecting warm amber-and-teal dusk clouds across mirror-still water (Slide 11 Closing). Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- icon: lucide-react (ISC) for slide arrows, grid overview, speaker notes, timer, fullscreen, printer, leaf, droplets, and heart icons.
- font: Self-hosted via @fontsource/fraunces, @fontsource/plus-jakarta-sans, and @fontsource/jetbrains-mono (all OFL-1.1).

## Don'ts
- Do not reference any real environmental NGOs, real conservation foundations, or recognizable real figures.
- Do not overcrowd any 16:9 slide with dense paragraphs; keep slide text crisp, scannable, and balanced with visual anchors.
- Do not render 'Template by VibeFather' or any VibeFather watermark anywhere in the deck or print output.
- Do not use bare directory links like href='./' — every internal link must be '#slide-N' or './index.html'.
- Do not load external CDN fonts, external image URLs, or real donation checkout APIs; no source maps in dist/.
- Do not display copyright years or specific calendar years on slides or footers.

---
— Prompt by VibeFather · https://vibefather.ai/t/nonprofit-impact-fundraising-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
