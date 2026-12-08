# Adaptive-Reuse Museum Masterplan Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 10-slide 16:9 monolithic travertine & concrete architectural competition deck for [BRAND] ('[BUILDING_SPEC]', '[CARBON_EDGE]', '[BRIEF_TAG]'). Features an interactive Sawtooth Clerestory Daylight Louver & Lux Conservation Simulator SVG, structural section elevation drawings, and a live Embodied-Carbon Reuse & Endowment Operating Modeler.

- Audience: Museum trustees, international architectural competition juries, civic cultural foundations, and heritage preservation boards.
- Goal: Demonstrate how inserting surgical floating timber-and-glass galleries inside a preserved steel turbine hall delivers museum-grade daylight conservation at a fraction of new-build carbon and cost.
- Tone: Swiss museum architectural stillness — raw travertine calm, crisp black section linework, warm patinated bronze accents, and timeless curatorial rigor.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Lock desktop 1440x900 viewport cleanly into a strict zero-overflow 16:9 stage supporting Left/Right/Space/Home/End keys, Slide Overview Grid ('G'), Presenter Notes ('N'), and responsive vertical slide stack on 390x844 mobile.

## Variables
- [BRAND] — Museum masterplan project name (default: "Werkhalle Kunst"). Invented adaptive-reuse museum name
- [BRAND_SLUG] — Lowercase domain handle (default: "werkhallekunst"). Used in architectural studio contact
- [BUILDING_SPEC] — Preserved structure footprint line (default: "16,400 m² Heritage Turbine Hall · 24m Clear Span"). Cover site telemetry
- [CARBON_EDGE] — Headline embodied-carbon savings (default: "-71% Embodied CO₂ Saved · 9,400 t Masonry Retained"). Key sustainability proof
- [BRIEF_TAG] — Competition stage badge (default: "Architectural Masterplan · Final Jury Brief"). Edition badge without calendar years
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/adaptive-reuse-museum-masterplan-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/adaptive-reuse-museum-masterplan-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/adaptive-reuse-museum-masterplan-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
