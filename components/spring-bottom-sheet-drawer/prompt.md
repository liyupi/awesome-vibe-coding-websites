# Spring Bottom Sheet Drawer

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure minimalist studio stage for [BRAND] rendered on a full-bleed 100dvh crisp studio white (#FFFFFF) canvas centering a single sculptural floating interactive Spring Bottom Sheet Drawer preview card at heroic scale. On initial paint, the sheet is ALREADY OPEN at its balanced 58% resting detent so the machined tactile grab handle, clickable 40% / 65% / 90% snap detent pills, continuous pointer drag-to-dismiss with upper rubber-band over-stretch resistance, live backdrop depth scale-down, and crisp interactive action rows are immediately tangible and playable. Dismissing the sheet reveals an instant centered Re-open Sheet pill for endless open/drag/snap loops. Zero top navbar, zero open preset racks, zero open code bar, and zero footer—only one compact bottom-right floating translucent pill (Controls + Code, <= 40px tall, collapsed by default) opening a glass Controls popover (one unified 4-finish switcher, physics sliders, gesture-gated Web Audio SFX toggle) and a slide-over 1-click Copy TSX drawer backed by a cleanly isolated standalone React 19 + Tailwind CSS 4 component.

- Audience: Frontend engineers, design engineers, and product teams building tactile gesture-driven bottom sheets, drawers, and spring modal surfaces in React.
- Goal: Let visitors immediately drag the open bottom sheet on first paint, feel velocity-aware snapping across 40% / 65% / 90% detents and rubber-band over-stretch, watch the depth backdrop scale down continuously, dismiss and re-open endlessly, tune live spring physics inside a collapsed floating popover, and copy a self-contained reusable React TSX module in one click.
- Tone: Museum-grade Swiss studio minimalism: crisp architectural white space, tactile hardware precision, silky damped spring physics, and zero chrome clutter.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: react (MIT), react-dom (MIT), motion (MIT), lucide-react (ISC), tailwindcss (MIT), @tailwindcss/vite (MIT), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false, minify: 'esbuild' }.
  - Import @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx so all fonts bundle locally with zero CDN requests.
  - Configure Tailwind CSS v4 @import "tailwindcss";, custom @theme font tokens, pure studio finish CSS custom properties, a touch-aware .kbd-chip rule (@media (hover: none), (pointer: coarse) { .kbd-chip { display: none !important; } }), and prefers-reduced-motion rules inside src/index.css.
  - Architect the codebase into 19 clean modular TypeScript and React files: src/main.tsx, src/App.tsx, src/index.css, src/content.ts, src/types/sheet.ts, src/data/presets.ts, src/lib/sheetPhysics.ts, src/lib/soundEngine.ts, src/lib/tsxGenerator.ts, src/lib/syntaxHighlight.ts, src/hooks/useReducedMotion.ts, src/hooks/useSheetDrag.ts, src/components/SpringBottomSheet.tsx, src/components/SheetBackdropScene.tsx, src/components/SheetActionList.tsx, src/components/StudioStage.tsx, src/components/FloatingStudioPill.tsx, src/components/ControlsPopover.tsx, and src/components/CodeSlideOverDrawer.tsx.
  - Isolate the standalone reusable component inside src/components/SpringBottomSheet.tsx with clean typed props (open, onOpenChange, initialDetent, snapDetents, stiffness, damping, rubberResistance, accentHex, finish, onSnap, onProgressChange, children) and zero demo chrome so developers can copy or import it directly.
  - Implement deterministic velocity-aware detent projection and logarithmic rubber-band ceiling resistance in src/lib/sheetPhysics.ts and continuous Pointer Capture dragging in src/hooks/useSheetDrag.ts so dragging feels locked to the pointer at 60fps on both mouse and touch.
  - Centralize [BRAND], [WORKSPACE_LABEL], [SHEET_TITLE], [PRIMARY_ACTION], [ACCENT_HEX], sample sheet actions, extended 90% detent settings, and finish tokens inside src/content.ts so variable swaps cleanly propagate to both the live component and generated Copy TSX output.

## Variables
- [BRAND] — Invented studio product name (default: "Vellum"). Short invented product name shown inside the preview card's depth workspace and TSX integration snippet.
- [WORKSPACE_LABEL] — Backdrop workspace header title (default: "Vellum Drafts"). Concise 2-3 word label shown on the live scaled-down depth layer behind the open sheet.
- [SHEET_TITLE] — Bottom sheet header heading (default: "Share & Export"). Primary heading rendered directly below the tactile grab handle inside the open sheet.
- [PRIMARY_ACTION] — Featured first action row label (default: "Publish Live Link"). Top interactive row inside the sheet that highlights with [ACCENT_HEX] and confirms on click.
- [ACCENT_HEX] — Primary interactive accent hex (default: "#2563EB"). High-contrast accent color applied to the active snap detent pill, primary action badge, and Copy TSX button.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/spring-bottom-sheet-drawer in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/spring-bottom-sheet-drawer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/spring-bottom-sheet-drawer · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
