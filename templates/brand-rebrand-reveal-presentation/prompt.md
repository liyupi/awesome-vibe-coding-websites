# Brand Rebrand Reveal Presentation

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Bold Swiss-Bauhaus 12-slide 16:9 brand identity rebrand reveal deck for [BRAND], a fictional global business treasury platform rebranding from its cluttered legacy identity to a disciplined architectural system crafted by [STUDIO_NAME]. Anchored in gallery white (#FAFAFA), studio obsidian (#111214), electric ultramarine (#1D4ED8), and signal vermilion (#E0462B) with Space Grotesk + Instrument Serif + JetBrains Mono typography. Flows across 12 punchy 16:9 slides: (01) Rebrand Reveal Title Card with bold geometric grid construction mark; (02) Why Rebrand Now — Diagnosing Legacy Fragmentation (3 crisp audit signals); (03) Strategic Positioning Shift ('From Back-Office Utility → Architectural Capital Clarity'); (04) Symbol & Wordmark Construction Grid (live geometric SVG proportion lines, clearspace ratios, optical balance); (05) Signature Interactive Slide #1 — Draggable Before / After Identity Split-Curtain (drag handle 0%–100% smoothly revealing Legacy cluttered gradient dashboard/card on the left vs Crisp New Swiss Architectural card/product UI on the right, plus quick 0% / 50% / 100% snap pills); (06) Color System & Strict Surface Ratios (60% Gallery White / 28% Obsidian / 9% Ultramarine / 3% Vermilion with WCAG contrast badges); (07) Typographic Hierarchy & Modular Scale Specimen; (08) Signature Interactive Slide #2 — Live Brand Token & Surface Sandbox (toggle surface mode Gallery White / Studio Obsidian / Electric Ultramarine and accent mode to live-restyle three code-drawn brand touchpoints side-by-side: Metal Corporate Card, Mobile Treasury Header, and Transit OOH Poster); (09) Digital Product & Marketing Surface Consistency; (10) Motion Grammar & Tactile Detents (live clickable easing curve comparison); (11) Phased Rollout Checklist (Internal Kit → Product UI → Public Launch, zero calendar years); (12) Brand Asset Portal & Desk Contact ([BRAND_EMAIL]) with Print-to-PDF button. Complete presenter ergonomics: Arrow/Space/Home/End keys, swipe, bottom progress bar, G overview grid, N speaker notes + live timer, F fullscreen, and @media print 16:9 landscape PDF export.

- Audience: Brand directors, design agencies, in-house design systems teams, CMOs, and founders unveiling a visual identity refresh.
- Goal: Give brand teams a jaw-dropping interactive rebrand keynote whose live before/after split curtain and token sandbox instantly sell executives and clients on the new identity.
- Tone: Confident, architectural, incisive, museum-clean — Swiss graphic design monograph meets live digital brand manual.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/instrument-serif (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/space-grotesk (400, 500, 600, 700), @fontsource/instrument-serif (400), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Centralize all 12 slides, legacy vs new comparison data, color tokens, and presenter speaker notes in src/content.ts.
  - Include a dedicated @media print stylesheet rendering all 12 16:9 slides cleanly one per landscape page with UI chrome hidden.

## Variables
- [BRAND] — Rebranding company name (default: "Verve Treasury"). Fictional company unveiling its new visual identity
- [STUDIO_NAME] — Brand design studio or internal team (default: "Forma Identity Group"). Fictional branding team credit on cover
- [TAGLINE] — New brand positioning statement (default: "Precision Architecture for Global Capital"). Short bold positioning headline for the reveal
- [PRIMARY_COLOR_NAME] — Signature brand color name (default: "Signal Ultramarine"). Name of the flagship rebrand color
- [BRAND_EMAIL] — Brand desk email (default: "brand@vervetreasury.example"). Fictional brand guidelines contact email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/brand-rebrand-reveal-presentation in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/brand-rebrand-reveal-presentation?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/brand-rebrand-reveal-presentation · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
