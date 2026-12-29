# 3D Rooftop Terrace Garden Planner

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a flagship interactive Three.js 3D rooftop terrace and courtyard landscape configurator website for [BRAND], an architectural outdoor-living design studio based in [BRAND_CITY]. The page opens immediately into a full-bleed real-time 3D terrace viewport pre-populated with a curated penthouse garden ([TERRACE_NAME]) where visitors place, rotate, and customize pergolas, cedar decking, a plunge pool with animated water ripples, terracotta olive planters, fire bowls, lounge seating, and catenary string lights, scrub live solar shadows from Morning to Golden Hour to Twilight, and export a live itemized material estimate and structural load sheet.

- Audience: Residential architects, urban penthouse owners, boutique hospitality developers, and design-build landscape clients planning custom rooftop decks and courtyards.
- Goal: Let visitors interactively compose their rooftop garden in 3D, validate lighting and structural weight budgets, explore architectural materials, and export a complete itemized project estimate or request a studio consultation.
- Tone: Warm humanist architectural studio — tactile, sunlit, grounded in craft and structural clarity, concise and confident without marketing fluff.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static assets resolve cleanly under any subpath.
  - Configure Tailwind CSS 3.4 with custom colors (travertine #F6EFE4, limestone #EAE0CF, olive-ink #1C261E, sage #3F6249, terracotta #C45735, amber-hearth #D98E32, muted-cedar #665B4E) and font families (display: Fraunces, sans: Plus Jakarta Sans, mono: JetBrains Mono).
  - Import @fontsource/fraunces (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx — never reference remote font stylesheets.
  - Initialize Three.js WebGLRenderer with { antialias: true, alpha: false, powerPreference: 'default', preserveDrawingBuffer: true } (NEVER set failIfMajorPerformanceCaveat: true), enable PCFSoftShadowMap and ACESFilmicToneMapping, and cap devicePixelRatio at Math.min(window.devicePixelRatio, 2).
  - Centralize all brand copy, module catalog specs, unit prices, dead-load weights (lbs/unit), presets, material swatches, engineering layers, and FAQs in src/content.ts.
  - Add a clean @media print stylesheet in src/index.css that hides the 3D canvas chrome and formats the itemized Bill of Materials specification sheet cleanly onto US Letter / A4 pages.

## Variables
- [BRAND] — Landscape studio name (default: "Solstice Terrace Studio"). Fictional architectural landscape or outdoor-living design firm name.
- [BRAND_CITY] — Studio city and region (default: "Portland, Oregon"). City used for studio climate notes, solar latitude reference, and footer address.
- [TERRACE_NAME] — Default rooftop project title (default: "Alder Penthouse Courtyard"). Displayed in the active 3D studio ledger and exported specification header.
- [STUDIO_EMAIL] — Studio contact email (default: "studio@solsticeterrace.example"). Fictional contact address shown in the consultation drawer and printable estimate.
- [PRIMARY_CTA] — Primary estimate action label (default: "Export Spec Sheet"). Action button in the top navigation bar and live BOM panel.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-rooftop-terrace-garden-planner in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-rooftop-terrace-garden-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-rooftop-terrace-garden-planner · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
