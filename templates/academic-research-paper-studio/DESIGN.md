---
name: "Academic Research Paper Studio"
rounded: "full"
colors:
  archival_textbook_paper: "#FCFBF8"
  margin_proof_tint: "#F3F1EA"
  deep_scholarly_ink: "#141414"
  footnote_graphite: "#4E4D49"
  cobalt_theorem_rule: "#1E40AF"
  soft_cobalt_proof_wash: "#EEF2FF"
  archival_hairline_rule: "#D8D4C8"
  ochre_lemma_accent: "#9A5B13"
typography:
  tex_monograph_display_body_serif: { family: "EB Garamond", weights: [400, 500, 600, 700] }
  structured_abstract_margin_prose: { family: "Source Serif 4", weights: [400, 600] }
  running_header_control_labels: { family: "IBM Plex Sans", weights: [400, 500, 600] }
  equations_proofs_bibtex_mono: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Authentic Tufte monograph proportions inside a max-w-[1220px] grid allocating ~66% main scholarly text track and ~30% right-hand margin-sidenotes track with a clean 40px gutter, 24px–32px Theorem box padding, and calm 64px–88px section breaks (40px on 390px mobile)."
radius: "Strict print-monograph restraint: razor-crisp 2px Theorem/Proof boxes and figure plates, 4px modal/control buttons, and 9999px minimal slider thumbs and superscript markers."
---

# Academic Research Paper Studio — Design System

## Overview
A pure Tufte and TeX-inspired interactive computational monograph and mathematical proofs website for [BRAND] published by [INSTITUTE_NAME]. Set on crisp archival textbook paper (#FCFBF8), subtle margin proof tint (#F3F1EA), deep scholarly ink (#141414), footnote graphite (#4E4D49), cobalt theorem rule (#1E40AF), soft cobalt proof wash (#EEF2FF), ochre lemma accent (#9A5B13), and archival hairlines (#D8D4C8), the site presents EB Garamond and Source Serif 4 scholarly typography alongside JetBrains Mono mathematical notation, a genuine desktop right-hand Margin Sidenotes column (degrading to inline toggleable notes on 390px mobile), a hero Monograph Frontispiece paired with a crisp publication-grade Figure 1 SVG geometric diagram, numbered Theorem / Lemma / Proof boxes with left 3px cobalt rules and right-aligned Q.E.D. tombstones (∎), a centerpiece Interactive Live SVG Geometric Proof & Function-Curve Workbench with real-time parameter sliders and residual error telemetry, a crisp Citation BibTeX Copy Modal (BibTeX, AMS-LaTeX, APA—with strictly zero calendar years), and a Tufte Editorial Grammar & Archival Swatches section.

- Audience: Computational researchers, university mathematics and CS departments, independent scientific authors, technical documentation teams, and frontend engineers building interactive academic papers.
- Tone: Lucid, rigorous, restrained, and deeply scholarly—rooted in archival book typography, geometric clarity, and verifiable proofs with strictly zero calendar years or dated citations.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Archival Textbook Paper** `#FCFBF8` — Primary warm-neutral archival cotton page surface minimizing eye strain during deep reading
- **Margin Proof Tint** `#F3F1EA` — Subtle recessed Theorem/Lemma environment boxes, BibTeX code blocks, and figure plates
- **Deep Scholarly Ink** `#141414` — Primary monograph headings, body typography, Cartesian axes, and Q.E.D. tombstones (WCAG AAA on #FCFBF8 and #F3F1EA)
- **Footnote Graphite** `#4E4D49` — Right-column Tufte margin sidenotes, figure captions, author affiliations, and subtle index metadata (WCAG AA+ on #FCFBF8)
- **Cobalt Theorem Rule** `#1E40AF` — Signature 3px left Theorem border rule, active curve strokes, superscript citation anchors, and primary CTA buttons (paired with #FCFBF8 ink)
- **Soft Cobalt Proof Wash** `#EEF2FF` — Active Theorem highlight tint, shaded SVG integral/error regions, and active proof step callouts
- **Archival Hairline Rule** `#D8D4C8` — Crisp 1px chapter rules, running headers, table dividers, and Cartesian coordinate gridlines
- **Ochre Lemma Accent** `#9A5B13` — Secondary SVG tangent/normal construction vectors, Lemma left borders, and comparison curve highlights

## Typography
- **TeX Monograph Display & Body Serif** — EB Garamond (OFL), weights 400/500/600/700. Self-host the font files.
- **Structured Abstract & Margin Prose** — Source Serif 4 (OFL), weights 400/600. Self-host the font files.
- **Running Header & Control Labels** — IBM Plex Sans (OFL), weights 400/500/600. Self-host the font files.
- **Equations, Proofs & BibTeX Mono** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Authentic Tufte monograph proportions inside a max-w-[1220px] grid allocating ~66% main scholarly text track and ~30% right-hand margin-sidenotes track with a clean 40px gutter, 24px–32px Theorem box padding, and calm 64px–88px section breaks (40px on 390px mobile).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-crafted mathematical print graphics: publication-grade Hero Figure 1 Osculating Envelope SVG, 3-mode interactive live SVG Geometric Proof & Function-Curve Workbench with Cartesian grids and vector annotations, bespoke margin mini-diagrams, and 3 Tufte typography schematic plates—zero external photos or CDN rendering libraries.

## Shapes
- Border radius: Strict print-monograph restraint: razor-crisp 2px Theorem/Proof boxes and figure plates, 4px modal/control buttons, and 9999px minimal slider thumbs and superscript markers. (token: `full`)

## Components
- Running Monograph Bar & Cite BibTeX Header (Sticky 68px running academic header inside max-w-[1220px]; clean single-row mobile fit at 390px keeping brand, Cite button, and navigation toggle crisp with zero horizontal overflow.)
- Hero Monograph Title Block, Abstract & Figure 1 Plate (Asymmetric 12-column Tufte frontispiece (7 cols title/abstract/CTAs / 5 cols Figure 1 SVG + Sidenote ¹) inside max-w-[1220px]; stacks cleanly on 390px mobile with Figure 1 capped cleanly for above-the-fold legibility.)
- Section 2: Numbered Theorems, Lemmas, Proofs & True Margin Sidenotes (True 2-track Tufte monograph layout (8 cols scholarly text & Theorem/Lemma boxes + 4 cols aligned Margin Sidenotes with 40px gutter) inside max-w-[1220px]; gracefully converts sidenotes into inline collapsible note cards below 1024px with zero crowding.)
- Section 3: Interactive Live SVG Geometric Proof & Function-Curve Workbench (12-column interactive figure + parameter workbench (7 cols live SVG figure / 5 cols sliders & real-time telemetry) inside max-w-[1220px] sized cleanly to fit simultaneously within a single 1440x900 desktop screen; stacks cleanly on 390px mobile with SVG figure immediately above compact sliders.)
- Section 4: Tufte Typography Grammar, Reference Ledger & Archival Swatches (3-column typographic grammar plaques above a clean reference list and 6-chip interactive HEX swatch bar inside max-w-[1220px]; stacks cleanly on 390px mobile.)
- Monograph Colophon & Academic Footer (3-column balanced colophon footer inside max-w-[1220px]; collapses smoothly on 390px mobile with zero horizontal overflow.)

## Do's and Don'ts
- Don't: No calendar years (no 1983, 2021, 2024, 2025, 2026) anywhere in visible front-end copy, references, author notes, footer, OR sample BibTeX/APA citation entries (use series/edition/preprint notes instead of a year field).
- Don't: No external font CDNs, MathJax/KaTeX CDN scripts, stock photo URLs, third-party APIs, or paid raster image generation.
- Don't: No dark neon cards, loud marketing gradients, or decorative stock illustrations; maintain austere, serene Tufte/TeX archival paper clarity (#FCFBF8, #141414, #1E40AF, #D8D4C8).
- Don't: No template-meta eyebrow labels such as 'ACADEMIC SPECIMEN'; keep all visible text authentic to [BRAND]'s scholarly monograph world.
- Don't: No real universities, real academic journals, real mathematicians' papers, or competitor names anywhere in code or copy.
- Don't: No hidden sections gated on opacity: 0 or clip-path IntersectionObserver traps; every section must render visible on initial paint and respect prefers-reduced-motion.
- Don't: No bare directory links (never href='./'); use #anchor links or ./index.html, configure Vite with base: './', and set build.sourcemap: false.
- Don't: Ensure the BibTeX Citation Modal closes cleanly via Escape, backdrop click, and close button, and maintain zero horizontal overflow at 1440x900 desktop and 390x844 mobile.

## Motion
- Instant, jitter-free reactive SVG curve recalculation as parameter sliders move, displaying real-time tangent geometry and L² error residuals.
- Gentle 220ms cobalt highlight transition when linking a Theorem proof step to its corresponding geometric figure or toggling inline mobile sidenotes.
- Crisp 180ms archival modal appearance for the Citation BibTeX dialog with zero flashy spring bounce.
- Every section renders completely visible on first paint (zero opacity: 0 or clip-path IntersectionObserver traps) and honors prefers-reduced-motion.

## Imagery
100% pure code-crafted mathematical print graphics: publication-grade Hero Figure 1 Osculating Envelope SVG, 3-mode interactive live SVG Geometric Proof & Function-Curve Workbench with Cartesian grids and vector annotations, bespoke margin mini-diagrams, and 3 Tufte typography schematic plates—zero external photos or CDN rendering libraries.

## Tone
Lucid, rigorous, restrained, and deeply scholarly—rooted in archival book typography, geometric clarity, and verifiable proofs with strictly zero calendar years or dated citations.

---
— Prompt by VibeFather · https://vibefather.ai/t/academic-research-paper-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
