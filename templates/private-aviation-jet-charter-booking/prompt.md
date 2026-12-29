# Private Aviation Jet Charter Booking

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An ultra-refined dark runway editorial flagship website for [BRAND], a bespoke private jet charter and empty-leg flight house. Pairs midnight obsidian surfaces, burnished champagne gold, and stratosphere azure aeronautical instrumentation with an above-the-fold HTML5 Canvas meridian flight visualizer, an interactive vector global flight-range route planner calculating great-circle distance, block duration, range rings, and charter fare across Light, Super-Midsize, and Ultra Long-Range classes, clickable top-down architectural SVG cabin seating layouts, a filterable empty-leg board with relative departure windows, jet-card membership tiers, and a slide-over Concierge Request Drawer.

- Audience: Principals, executive assistants, family offices, corporate flight coordinators, and private aviation travelers booking direct on-demand charters, positioning empty legs, and guaranteed-availability jet cards.
- Goal: Deliver museum-grade editorial restraint alongside genuine aeronautical route and fare clarity so travelers can verify non-stop range, inspect cabin zoning, and dispatch a tailored charter request effortlessly.
- Tone: Haute editorial, hushed authority, bespoke hospitality, aeronautical precision; never loud, never promotional, grounded in authentic ICAO terminology and crisp specifications.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static assets resolve reliably from any subpath without source maps.
  - Import @fontsource/cormorant-garamond (500, 600, 700, 500-italic), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) directly in src/main.tsx.
  - Configure tailwind.config.js fontFamily tokens: serif ('Cormorant Garamond', Georgia, serif), sans ('Plus Jakarta Sans', sans-serif), and mono ('JetBrains Mono', monospace), plus midnight tarmac, champagne gold, and stratosphere azure color tokens.
  - Centralize all brand variables, 10 private FBO airport coordinates and ICAO codes, 3 original fictional aircraft classes with cabin zone specifications, great-circle distance and charter pricing formulas, 6 empty-leg routes with relative departure windows, membership programs, and FAQs in src/content.ts.
  - Honor prefers-reduced-motion in CSS and Canvas requestAnimationFrame loops so reduced-motion visitors see crisp static aeronautical trajectories while keeping every route planner, cabin blueprint, and drawer fully interactive.

## Variables
- [BRAND] — Aviation House Name (default: "Sovereign Aero"). Fictional private aviation charter house name displayed in the masthead, dossier receipts, and footer.
- [BRAND_CODE] — Flight Desk Callsign Prefix (default: "SVR"). Three-letter fictional operator prefix used for tail callsigns and charter dossier reference IDs.
- [PRIMARY_TAGLINE] — Hero Display Headline (default: "Private Aviation, Composed Around Your Meridian"). Monumental editorial serif headline anchored in the hero.
- [HERO_METRIC] — Operational Proof Eyebrow (default: "4-Hour Guaranteed Dispatch"). Concise operational benchmark featured in the hero eyebrow strip.
- [SUPPORT_EMAIL] — Flight Desk Email (default: "concierge@sovereignaero.example"). Fictional 24/7 dispatch address shown in the concierge drawer and footer.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/private-aviation-jet-charter-booking in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/private-aviation-jet-charter-booking?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/private-aviation-jet-charter-booking · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
