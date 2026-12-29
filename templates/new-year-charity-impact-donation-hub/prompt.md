# New Year Charity Impact Donation Hub

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A transparent annual nonprofit impact report and New Year giving campaign flagship website for [BRAND]. Pairs warm editorial cotton paper with deep botanical emerald, terracotta harvest, and sunlit ochre accents. Features a live New Year matched-giving hero dossier, an interactive multi-column SVG fund-allocation Sankey flow diagram tracing every dollar from Donor Contributions into Clean Water, School Meals, Solar Microgrids, Local Clinics, and Audited Operations with hover/click lineage breakdowns, a real-time interactive giving impact calculator with custom split sliders, an audited transparency financial ledger with expandable procurement dossiers, synthesized Web Audio gentle marimba chime feedback with a visible top-bar mute toggle, localStorage pledge persistence, an offline downloadable 2x PNG New Year Donor Impact Certificate in three letterpress finishes, and single-file src/content.ts customization with zero hardcoded calendar years or dates.

- Audience: Individual year-end philanthropists, family foundations, corporate matching donors, and transparency-minded supporters evaluating a charity's annual impact before making a New Year gift.
- Goal: Build immediate institutional trust through radical dollar-for-dollar visual transparency, turn abstract donation figures into concrete community outcomes, and delight donors with an instant personalized downloadable 2x PNG New Year Donor Impact Certificate.
- Tone: Heirloom editorial transparency — warm, grounded, rigorously audited, and quietly hopeful, like a museum-printed botanical annual report paired with an open public ledger.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so all assets use relative paths and no source maps ship into dist/.
  - Import @fontsource/fraunces (weights 400, 500, 600, 700), @fontsource/plus-jakarta-sans (weights 400, 500, 600, 700), and @fontsource/jetbrains-mono (weights 400, 500, 600) in src/main.tsx and map them in tailwind.config.js to font-serif, font-sans, and font-mono.
  - Centralize all organization metadata, campaign totals, Sankey nodes and flow edges, unit impact conversion formulas, audited financial line items, regional field dossiers, and certificate signers inside one strongly-typed src/content.ts file for five-minute rebranding.
  - Implement a zero-dependency procedural Web Audio synthesizer in src/lib/sound.ts initialized lazily on first user gesture to play soft wooden marimba taps on Sankey/slider changes and a warm major-seventh harp chord on certificate minting, controlled by a visible top-bar mute button.
  - Implement a zero-dependency 1800x1125 high-DPI Canvas2D letterpress Donor Impact Certificate exporter in src/lib/certificateExport.ts that awaits document.fonts.ready before drawing engraved botanical corner borders, chosen paper finish texture, personalized impact metrics, embossed gold seal, and signature flourishes with zero external taint.

## Variables
- [BRAND] — Nonprofit foundation name (default: "Beacon Commons Foundation"). Fictional transparent charity or community impact foundation name.
- [CAMPAIGN_HEADLINE] — Hero editorial headline (default: "Every Dollar Traced From Gift to Community"). 6–8 words emphasizing open-ledger transparency; zero calendar years.
- [PRIMARY_CTA] — Primary giving button copy (default: "Make a New Year Gift"). Warm, evergreen holiday fundraising call to action.
- [PROGRAM_RATIO] — Audited program delivery ratio (default: "93.2%"). Percentage of funds reaching direct field programs.
- [GOAL_AMOUNT] — New Year campaign goal display (default: "$1,500,000"). Formatted target goal shown in the hero matching tracker.
- [CURRENCY] — Currency symbol prefix (default: "$"). Currency symbol displayed in Sankey flows, calculator, and certificate.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/new-year-charity-impact-donation-hub in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/new-year-charity-impact-donation-hub?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/new-year-charity-impact-donation-hub · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
