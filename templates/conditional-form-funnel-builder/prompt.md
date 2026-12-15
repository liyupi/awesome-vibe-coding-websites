# Conditional Form & Funnel Builder

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A refined light-editorial Conditional Form & Branching Logic Funnel Studio for [BRAND] (default funnel '[FUNNEL_NAME]', theme '[THEME_NAME]', benchmark '[COMPLETION_KPI]'). Styled in crisp porcelain white, warm mist panels, deep obsidian typography, cobalt logic edges, and emerald conversion badges, it puts a live interactive multi-step form stage right at the center of frame 1 while giving builders complete control across 4 synchronized tabs: (1) 'Build' — Left step outline (drag/reorder, add/duplicate/delete steps from 12 block types), Center live interactive WYSIWYG step card styled by the active theme (Editorial Ivory, Obsidian Dark, Forest Studio, Warm Sand, Cobalt Crisp), Right Step Properties, Choice Weights/Scores & Theme Customizer; (2) 'Logic Graph' — Interactive zoomable/draggable SVG node flow graph visualizing every step and conditional branch arrow (e.g. `Role == VP/Founder` → emerald VIP branch, `Score < 30` → Self-Serve path), with inline rule creation/editing that directly governs runtime execution; (3) 'Play Preview' — Full interactive Desktop/Mobile respondent runner with real keyboard navigation (`A/B/C`, `Enter`), animated progress bar, live calculated lead score / quote price, real conditional jumps, and local response capture; and (4) 'Insights' — Conversion funnel drop-off bars per step, branch split breakdown, and searchable Response Ledger (updating immediately when you complete a test run in Preview!). Includes 4 pre-loaded flagship funnels, Undo/Redo + localStorage, and true offline Export (Standalone Single-File `.html` working form, React `.tsx` component, JSON Schema, and `.csv` responses).

- Audience: SaaS founders, growth marketers, agencies, product researchers, and indie makers building interactive lead funnels.
- Goal: Deliver a clean, genuinely functional visual form + branching logic builder that feels effortless on frame 1 and exports ready-to-deploy HTML/React code offline.
- Tone: Clean modern SaaS editorial craft, razor-sharp interactive clarity, zero cluttered form-builder bloat.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Bundle @fontsource/plus-jakarta-sans (400, 500, 600, 700), @fontsource/cormorant-garamond (500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Build a real conditional-branching & scoring runtime engine (src/engine/funnelEngine.ts) evaluating ordered logic rules (equals, includes, gte, lte, always) to compute the next step ID and running numeric score/quote total—used identically by the Logic Graph visualizer, the live Play Preview runner, AND the exported standalone HTML generator.
  - Author 4 complete, high-craft multi-step funnel templates (7–9 steps each with real branching paths, scoring weights, and 12 seeded mock responses — zero calendar dates, use relative response tags like `R-1042` and durations like `48s`!) in src/content.ts: (1) Enterprise Demo Qualifier (default on load), (2) Product-Market Fit Survey, (3) Custom Agency Quote Calculator, (4) Conference Speaker Application.
  - Build an interactive draggable SVG Logic Flow Graph (src/components/LogicGraph.tsx) rendering step nodes with category badges, curved colored Bézier edges labeled with condition predicates (`if score >= 60`), click-to-edit rule popover, auto-layout button, and cycle guard.
  - Implement true offline Export Studio modal generating: (1) a self-contained single-file `.html` interactive form with embedded CSS/JS branching logic, (2) a clean React + Tailwind `.tsx` component, (3) JSON Schema definition, and (4) `.csv` response table download.
  - Respect prefers-reduced-motion and ensure zero console errors or horizontal overflow at 1440x900 and 390x844.

## Variables
- [BRAND] — Form studio brand name (default: "FlowForm"). Invented form & funnel studio name
- [FUNNEL_NAME] — Default funnel template name (default: "Enterprise Demo Qualifier"). Initial active multi-step form title
- [THEME_NAME] — Default visual theme label (default: "Editorial Ivory"). Initial respondent theme preset
- [COMPLETION_KPI] — Summary conversion pill (default: "74.2% Completion"). Funnel completion rate indicator
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/conditional-form-funnel-builder in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/conditional-form-funnel-builder?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/conditional-form-funnel-builder · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
