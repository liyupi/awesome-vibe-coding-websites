# Kinetic Spatial Design Agency

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An award-grade Swiss-brutalist creative agency and motion design showcase for [BRAND] in [CITY], specializing in [SPECIALTY] ([CONTACT_EMAIL]). Designed in crisp alabaster daylight punched with signal vermilion, pitch ink, and acid lime kinetic accents, it features a monumental kinetic typography hero layered over a real-time pointer-reactive Canvas2D glass-prism distortion grid, a filterable selected-work ledger with cursor-tracked floating visual previews, an expandable case-study monograph drawer with live impact metrics, a genuinely playable 4-chapter procedural Canvas studio showreel with timeline scrubber, an architectural capabilities index, and an interactive project scope & budget estimator.

- Audience: Design agencies, creative directors, motion studios, brand consultancies, and independent digital craft practices winning flagship clients.
- Goal: Command immediate visual authority on frame 1 like an Awwwards Site of the Month while converting executive prospects via tactile proof and effortless scoping.
- Tone: Razor-sharp Swiss editorial confidence, tactile kinetic energy, unpretentious craft, zero agency buzzword soup.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/syne (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative assets resolve cleanly everywhere.
  - Import @fontsource/syne (600, 700, 800), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) directly in src/main.tsx.
  - Build custom procedural Canvas2D visual artwork plates for the Hero Kinetic Glass-Prism Grid, the 4-chapter playable Showreel Scrubber, and all 6 selected-work hover preview cards so zero external stock images are needed and every project looks museum-grade.
  - Centralize brand variables, 6 fictional case studies (complete with metrics, deliverables, architectural breakdown, and procedural palette specs), studio capabilities, live timezone badge, and scope estimator tiers in src/content.ts.
  - Respect prefers-reduced-motion across cursor-tracked previews, kinetic grid motion, and marquee/ticker strips, and ensure zero console errors or horizontal overflow at 1440x900 and 390x844.

## Variables
- [BRAND] — Design agency name (default: "Forma Kinetic"). Invented creative or spatial design studio name
- [CITY] — Primary studio city (default: "Zurich"). Studio headquarters shown in nav and footer
- [SPECIALTY] — Core studio specialty (default: "Spatial Web & Identity Systems"). Hero eyebrow specialty line
- [CONTACT_EMAIL] — Studio inquiry email (default: "studio@formakinetic.ch"). Fictional contact email in header and inquiry console
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/kinetic-spatial-design-agency in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/kinetic-spatial-design-agency?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/kinetic-spatial-design-agency · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
