# Button & Control Styles Museum

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an editorial-grade **Interactive Button & UI Control Styles Museum** ('[MUSEUM_NAME]') showcasing **5 essential UI controls** (`Primary Button` labeled '[BUTTON_LABEL]', `Toggle Switch`, `Segmented Tab Bar`, `Precision Range Slider`, and `Metric Card` displaying '[METRIC_TITLE]' / '[METRIC_VALUE]') across **16 unmistakable, lovingly crafted visual design systems**. Ground the museum shell in crisp gallery neutrality (`#F7F6F2` warm museum plaster, `#FFFFFF` specimen frame, `#111214` charcoal ink, `#5A5D66` archival secondary ink, `#D95D39` vermilion curatorial accent, `#0B0D12` dark-style recessed stage). Architect 22+ modular TypeScript files: (1) **Dual-Axis Switcher** — top curatorial bar switches instantaneously between **Compare One Control Across 16 Styles** (`Buttons` | `Toggles` | `Tabs` | `Sliders` | `Cards` — default `Buttons` so the first screen shows 16 wildly distinct, clickable `[BUTTON_LABEL]` buttons on their native light/dark stages!) AND **Full Style Kits** (16 rich cards, each containing all 5 matching controls interacting together); (2) **16 Authentic, Zero-Generic Style Engines** — `Liquid Glass`, `Industrial Hardware`, `Swiss Editorial`, `Ceramic Clay`, `Neobrutalism`, `Japanese Washi`, `Liquid Chrome`, `OLED Obsidian`, `Retro Desktop`, `Botanical Print`, `Phosphor Terminal`, `Bauhaus Primary`, `Anodized Titanium`, `Risograph Ink`, `Porcelain Minimal`, and `Bioluminescent HUD` — each with dedicated CSS styling, hover/active physics, authentic typography pairing, and color swatches; (3) **Material-Accurate Web Audio Synthesizer** — subtle toggleable acoustic feedback matching each material (glass clink, tactile micro-switch, mechanical keycap, brass click, soft paper tap); (4) **Style Inspector & Token Exporter Drawer** — click any style's `Export Style` button to inspect all 5 controls live together, view color swatches & typography specs, and 1-click copy **Tailwind v4 `@theme` CSS**, **Google-format `DESIGN.md`**, **Component JSX/CSS**, or **AI Style Prompt**!

- Audience: UI designers, frontend developers, design-system engineers, and Vibe Coders selecting a signature aesthetic.
- Goal: Make choosing and exporting a cohesive visual language effortless by letting users feel all 16 styles on the exact same controls side by side.
- Tone: Swiss museum archival elegance framing 16 vivid, tactile, unmistakable design worlds.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/instrument-serif (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1), @fontsource/space-grotesk (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Bundle @fontsource/instrument-serif (400), @fontsource/inter (400, 500, 600), @fontsource/jetbrains-mono (400, 500), and @fontsource/space-grotesk (500, 700) locally in src/main.tsx.
  - Architect 22+ modular files across src/styles/ (styleCatalog.ts defining all 16 style specs with palettes, radii, shadows, typography, material audio profiles & token generators, styleExporters.ts generating Tailwind v4 @theme, DESIGN.md, and AI prompt strings), src/controls/ (StyledButton.tsx, StyledToggle.tsx, StyledTabs.tsx, StyledSlider.tsx, StyledMetricCard.tsx implementing bespoke authentic rendering for all 16 styles), src/audio/ (materialAudio.ts Web Audio tactile feedback per material family), and src/components/ (MuseumHeader.tsx, ControlComparisonGrid.tsx, StyleKitGrid.tsx, StyleExportDrawer.tsx, LiveCopyInput.tsx).
  - Default landing opens directly on `Buttons (16 Styles)` in a 4x4 grid with at least 8–12 distinct interactive buttons immediately playable above the 1440x900 fold, plus a live text input to customize `[BUTTON_LABEL]` across all 16 buttons in real time.
  - Zero console errors, zero calendar years, zero trademarked company names, and zero <a href='./'> links.

## Variables
- [MUSEUM_NAME] — Museum title (default: "Tactile Atlas"). Invented archival UI style museum name
- [BUTTON_LABEL] — Sample button text (default: "Start Project"). Label rendered across all 16 button specimens
- [METRIC_TITLE] — Sample card metric label (default: "Frame Time"). Metric label inside the 16 styled cards
- [METRIC_VALUE] — Sample card metric value (default: "6.4 ms"). Metric reading inside the 16 styled cards
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/button-control-styles-museum in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/button-control-styles-museum?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/button-control-styles-museum · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
