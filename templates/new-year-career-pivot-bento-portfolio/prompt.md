# New Year Career Pivot Bento Portfolio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A sculptural New Year career-pivot personal brand Bento portfolio and dual-mode printable resume flagship for [BRAND] ([CURRENT_ROLE], [CITY_TIMEZONE]). Set by default in a luminous Porcelain Daylight frosted-glass aesthetic with Glacier Cobalt and New Year Vermilion accents, the page opens above the fold into an asymmetric 12-column Bento grid featuring an editorial portrait identity tile with the manifesto '[PIVOT_HEADLINE]', a live Q1 availability status beacon with clickable engagement slots, an interactive 6-axis SVG skill-radar comparing baseline versus pivot capabilities, career impact KPI tiles with SVG sparklines, four filterable signature work cards with custom interactive SVG UI previews and a slide-over case-study drawer, an expandable evergreen career arc across fictional companies (Helios AI, Veloce Cloud, Northbridge FinTech, Lumen Grid), peer endorsements, a 3-skin live theme switcher (Porcelain Daylight / Warm Paper / Obsidian Glass), a localStorage-backed Q1 consultation booking drawer, and a crisp ATS-ready @media print resume sheet—all driven from one single src/content.ts file.

- Audience: Hiring VPs, founding teams, design and engineering directors, executive recruiters, and advisory clients evaluating a senior product architect making a deliberate New Year career pivot.
- Goal: Establish immediate authority and visual taste within the first viewport, prove cross-functional pivot readiness through interactive works and skill-delta data, convert interest into a booked Q1 intro call, and deliver a one-click printable ATS-clean resume sheet.
- Tone: Architectural, luminous, self-assured, concise, and deeply crafted—like a bespoke industrial design monograph rendered in frosted glass.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so all static assets resolve cleanly from any relative hosting subpath without emitting source maps.
  - Import @fontsource/fraunces (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx so typography is 100% self-hosted with zero CDN requests.
  - Define CSS custom properties under [data-skin='porcelain'], [data-skin='warm-paper'], and [data-skin='obsidian'] in src/index.css controlling canvas background, frosted glass surface fill, specular top-edge highlight, hairline border, primary/secondary ink, primary cobalt/terracotta/sky accent, secondary vermilion/forest/coral accent, and emerald status beacon tokens.
  - Centralize 100% of editable personal brand data—persona profile, portrait path, availability windows, 6-axis radar capability benchmarks, KPI telemetry series, 4 signature works with drawer specs, career arc entries, peer endorsements, and printable resume credentials—in a single strictly typed src/content.ts file documented with inline comments for a 2-minute swap.
  - Persist active theme skin, selected work filter, expanded career timeline item, and submitted Q1 consultation booking details in localStorage under a namespace derived from BRAND.
  - Include a dedicated @media print stylesheet in src/index.css that hides all interactive chrome (.no-print), ambient gradients, drawers, and Bento shadows, rendering a crisp 1-to-2-page US Letter / A4 black-on-white ATS-friendly resume sheet with clean page-break-inside: avoid rules.

## Variables
- [BRAND] — Full Name / Personal Brand (default: "Alex Mercer"). Displayed in the top glass header, hero identity tile, resume sheet header, and page title.
- [PIVOT_HEADLINE] — New Year Career Pivot Headline (default: "From Design Systems to AI Product Architecture"). Concise 6-9 word statement framing the career transition on the hero identity tile.
- [CURRENT_ROLE] — Target / Principal Role Title (default: "Principal Product Architect"). Primary discipline title paired with the person's name and resume header.
- [CITY_TIMEZONE] — Location & Timezone Label (default: "San Francisco · Pacific Time"). Shown beside the live Q1 availability status beacon and local clock readout.
- [CONTACT_EMAIL] — Direct Contact Email (default: "hello@alexmercer.studio"). Used for the one-click copy-email action, consultation booking confirmation, and printable resume header.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/new-year-career-pivot-bento-portfolio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/new-year-career-pivot-bento-portfolio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/new-year-career-pivot-bento-portfolio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
