## PURE MINIMALIST STUDIO STAGE (HIGHEST-PRIORITY VISUAL & ARCHITECTURE DIRECTIVE)
- **Full-Viewport Pure Gallery Presentation**: On initial load (both 1440×900 desktop and 390×844 mobile), render a calm, full-bleed 100dvh canvas in pure deep pitch obsidian black (#040507) with a whisper-soft optical rim aura behind the floating command bar.
- **Hero Focal Component Only (Zero Workbench Clutter)**: Center ONLY the single interactive component itself dead-center in the viewport at generous, sculptural hero scale (~55–68% visual dominance with abundant breathing room). Do NOT render a full-width top navigation header, do NOT render open multi-row preset/slider control panels below the stage, do NOT render an open code bar, and do NOT render any footer or "Template by VibeFather" text on the canvas.
- **Ultra-Clean Collapsible Floating Corner Pill**: Place ONE compact, refined floating translucent capsule in the bottom-right corner (`Controls` + `Code` icon buttons, <= 40px tall, collapsed by default on load). Clicking `Controls` opens a sleek floating glass popover with the unified finish/theme switcher, live parameters, and gesture-gated SFX toggle; clicking `Code` opens a sleek slide-over drawer with 1-click `Copy TSX` (self-contained React 19 + Tailwind CSS v4 code with ZERO external CDN links).
- **Drop-In Reusable Code First**: Keep the standalone component cleanly isolated in its own exported module so developers and AI agents can drop it straight into any codebase without ripping out demo scaffolding.

---

# Spring Command Palette Dialog

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A museum-grade standalone atomic UI component studio for [BRAND] spotlighting one generously scaled, centered Spring Command Palette Dialog that renders OPEN and immediately interactive on first paint. Features real-time fuzzy search with highlighted matched characters, a shared-layout spring gliding active highlight row, nested drill-down sub-pages (Themes, Shortcuts, Recent) with animated breadcrumbs and Escape/Backspace step-back, touch-aware keyboard shortcut chips, gesture-gated Web Audio navigation ticks, a single unified Obsidian/Porcelain/Glass backdrop theme switcher, live spring/density studio controls, and a slide-up copyable shadcn-compatible React TSX drawer.

- Audience: Frontend engineers, design engineers, and developer-tools teams crafting keyboard-first command launchers and high-craft interactive dialogs in React.
- Goal: Let visitors immediately type fuzzy queries, navigate with arrow keys, drill into Themes/Shortcuts/Recent sub-pages, test Cmd+K open/close physics, tune spring stiffness and row density, and copy self-contained React + Tailwind v4 + Motion TSX in one click.
- Tone: Precision Swiss instrument craft: calm, crisp, velvety studio depth, responsive tactile spring physics, zero visual clutter.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: react (MIT), react-dom (MIT), motion (MIT), lucide-react (ISC), tailwindcss (MIT), @tailwindcss/vite (MIT), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false, minify: 'esbuild' }.
  - Import @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx so all fonts are locally bundled with zero CDN requests.
  - Define Tailwind CSS v4 @import "tailwindcss";, custom @theme font tokens, calm studio radial backdrop tokens for Obsidian/Porcelain/Glass themes, a .kbd-chip utility hidden on touch via @media (hover: none), (pointer: coarse) { .kbd-chip { display: none !important; } }, and prefers-reduced-motion fallbacks inside src/index.css.
  - Organize the project into 20 clean modular TypeScript and React files: src/main.tsx, src/App.tsx, src/index.css, src/content.ts, src/types/palette.ts, src/data/commands.ts, src/data/themes.ts, src/lib/fuzzySearch.ts, src/lib/physics.ts, src/lib/sound.ts, src/lib/codeGenerator.ts, src/lib/syntaxHighlight.ts, src/hooks/useCommandPalette.ts, src/hooks/useReducedMotion.ts, src/components/StudioHeader.tsx, src/components/StudioBackdrop.tsx, src/components/CommandPaletteDialog.tsx, src/components/CommandRow.tsx, src/components/ActionToast.tsx, src/components/ControlDock.tsx, and src/components/CodeExportDrawer.tsx.
  - Implement deterministic subsequence fuzzy search in src/lib/fuzzySearch.ts returning ranked items plus matched character index arrays so matched characters render highlighted inside every command title and subtitle.
  - Centralize [BRAND], [WORKSPACE_NAME], [SEARCH_PLACEHOLDER], [PRIMARY_ACTION], [ACCENT_HEX], sample commands, shortcut rows, and relative recent-activity entries in src/content.ts so swapping variables updates both the live dialog and generated TSX snippets cleanly.

## Variables
- [BRAND] — Invented workspace studio name (default: "Meridian"). Short invented product name shown in the top bar, breadcrumb root, and TSX usage snippet.
- [WORKSPACE_NAME] — Active workspace context pill (default: "Meridian Core"). Invented project workspace name displayed inside action toast confirmations and sample commands.
- [SEARCH_PLACEHOLDER] — Command input placeholder text (default: "Search commands, pages, or themes..."). Concise single-line prompt shown inside the command palette search input.
- [PRIMARY_ACTION] — Featured top quick-action label (default: "Deploy Preview Branch"). First executable action highlighted on initial load inside the Quick Actions group.
- [ACCENT_HEX] — Primary focus and match highlight hex (default: "#2563EB"). Crisp high-contrast accent hex applied to the active highlight rim, fuzzy match emphasis, and primary CTA.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/spring-command-palette-dialog in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/spring-command-palette-dialog?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/spring-command-palette-dialog · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
