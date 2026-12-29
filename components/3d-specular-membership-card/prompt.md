## PURE MINIMALIST STUDIO STAGE (HIGHEST-PRIORITY VISUAL & ARCHITECTURE DIRECTIVE)
- **Full-Viewport Pure Gallery Presentation**: On initial load (both 1440×900 desktop and 390×844 mobile), render a calm, full-bleed 100dvh canvas in pure deep pitch obsidian black (#040507) so the 3D specular iridescent metal membership card commands the entire canvas.
- **Hero Focal Component Only (Zero Workbench Clutter)**: Center ONLY the single interactive component itself dead-center in the viewport at generous, sculptural hero scale (~55–68% visual dominance with abundant breathing room). Do NOT render a full-width top navigation header, do NOT render open multi-row preset/slider control panels below the stage, do NOT render an open code bar, and do NOT render any footer or "Template by VibeFather" text on the canvas.
- **Ultra-Clean Collapsible Floating Corner Pill**: Place ONE compact, refined floating translucent capsule in the bottom-right corner (`Controls` + `Code` icon buttons, <= 40px tall, collapsed by default on load). Clicking `Controls` opens a sleek floating glass popover with the unified finish/theme switcher, live parameters, and gesture-gated SFX toggle; clicking `Code` opens a sleek slide-over drawer with 1-click `Copy TSX` (self-contained React 19 + Tailwind CSS v4 code with ZERO external CDN links).

---

# 3D Specular Membership Card

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A museum-grade standalone atomic UI component studio centered on one generously scaled, immediately interactive 3D optical glass and brushed-metal membership card for [BRAND], complete with spring-damped cursor tilt, prismatic holographic foil sheen, 180-degree flip-to-back animation, live backdrop and finish customizers, synthesized Web Audio detents, and a slide-up copyable React TSX, Tailwind v4, and shadcn code drawer.

- Audience: Frontend developers, design engineers, and product designers seeking a drop-in tactile 3D membership pass or digital credential component.
- Goal: Let visitors immediately play with the 3D card physics above the fold, inspect all four optical and metallic material presets across Light, Dark, and Gradient studio backdrops, adjust live component props, and copy production-ready TSX and Tailwind code in one click.
- Tone: Precision optical hardware studio — crisp, tactile, uncluttered, gallery-grade.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: react (MIT), react-dom (MIT), motion (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1), tailwindcss (MIT), @tailwindcss/vite (MIT)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', @vitejs/plugin-react, @tailwindcss/vite, and build: { sourcemap: false, minify: 'esbuild' }.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) directly inside src/main.tsx so every font is bundled locally.
  - Define Tailwind CSS v4 @import 'tailwindcss'; and @theme font families, specular foil keyframes, 3D preserve-3d / backface-hidden utilities, and prefers-reduced-motion overrides inside src/index.css.
  - Structure the project cleanly across at least 16 modular TypeScript files: src/main.tsx, src/App.tsx, src/content.ts, src/types/card.ts, src/data/presets.ts, src/lib/audio.ts, src/lib/springPhysics.ts, src/lib/codeGenerator.ts, src/lib/syntaxHighlight.ts, src/hooks/useCardPhysics.ts, src/hooks/useReducedMotion.ts, src/components/StudioHeader.tsx, src/components/StudioBackdrop.tsx, src/components/SpecularCard.tsx, src/components/CardFrontFace.tsx, src/components/CardBackFace.tsx, src/components/CardEmblemSvg.tsx, src/components/CardControlDock.tsx, src/components/CustomSlider.tsx, and src/components/CodeExportDrawer.tsx.
  - Centralize all swappable brand copy, default card text, preset labels, and non-dated credential metadata in src/content.ts so changing the prompt variables updates the entire studio cleanly.

## Variables
- [BRAND] — Studio or club brand name (default: "MERIDIAN LAB"). Short uppercase-friendly invented organization or collective name etched onto the card.
- [STUDIO_TITLE] — Component studio header title (default: "Specular Card Studio"). Concise 2-4 word title shown in the minimal top studio bar.
- [MEMBER_NAME] — Default cardholder name (default: "Elena Vance"). Invented fictional member name embossed on the card front.
- [TIER_LABEL] — Membership tier badge (default: "FOUNDER KEY"). Short 1-2 word access tier printed inside the foil pill.
- [PASS_CODE] — Credential serial code (default: "MRD-8420-K9X"). Alphanumeric non-payment pass identifier (never a 16-digit card number and never a date).
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-specular-membership-card in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/3d-specular-membership-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-specular-membership-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
