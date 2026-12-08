# Orbital Microgravity Foundry Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 10-slide 16:9 aerospace technical-monograph pitch deck for [BRAND] ('[ORBIT_SPEC]', '[RAISE_BADGE]', '[CAPSULE_METRIC]'). Pairs precision Thermal Tile Ivory & Orbital Void Slate slides with an interactive 1g vs 10⁻⁶g Crystal Purity Simulator SVG, an orthographic autonomous return-capsule cutaway, and a live Orbital Rideshare Payload & Unit-Economics Modeler.

- Audience: Deep-tech aerospace funds, subsea telecom cable operators, pharmaceutical formulation VPs, and institutional industrial investors.
- Goal: Prove why autonomous unmanned orbital return capsules turn microgravity manufacturing into a high-margin industrial supply chain rather than a crewed space-station science experiment.
- Tone: NASA Apollo-era technical monograph meets Swiss aerospace clarity — crisp orthographic schematics, zero sci-fi neon clichés, and grounded payload economics.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL-1.1), @fontsource/fraunces (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/inter (400, 500, 600, 700), @fontsource/fraunces (500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Lock desktop 1440x900 viewport cleanly into a zero-overflow 16:9 stage supporting Left/Right/Space/Home/End keys, Slide Overview Grid ('G'), Presenter Notes ('N'), and responsive vertical slide sequence on 390x844 mobile.

## Variables
- [BRAND] — Orbital foundry company name (default: "Apogee Forge"). Invented orbital manufacturing company
- [BRAND_SLUG] — Lowercase domain handle (default: "apogeeforge"). Used in investor contact email
- [ORBIT_SPEC] — Orbital inclination & microgravity spec (default: "450 km LEO · 10⁻⁶g Free-Flyer Foundry"). Cover engineering telemetry
- [RAISE_BADGE] — Investment round header pill (default: "Series A Deep-Tech Brief · $28M"). Cover pill without calendar years
- [CAPSULE_METRIC] — Core capsule payload spec (default: "85 kg Return Payload · 21-Day Synthesis Run"). Key mission parameter
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/orbital-microgravity-foundry-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/orbital-microgravity-foundry-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/orbital-microgravity-foundry-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
