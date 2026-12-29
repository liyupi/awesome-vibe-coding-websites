# Glass Contextual Right-Click Menu

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform deep midnight obsidian solid canvas (#090B10) with zero permanent headers, navbars, hero marketing copy, sidebars, or footers. Presents ONE ultra-crisp translucent refractive glass contextual menu ALREADY open and showcased gracefully dead-center on initial load, and smoothly re-spawning with spring physics wherever you right-click anywhere on the canvas (clamped cleanly within viewport bounds). Features hairline 1px Fresnel specular glass rims, grouped actions with monospace keyboard shortcuts (⌘C, ⌘D, ⇧⌘E, ⌘L, ⌫), an interactive hoverable and clickable nested glass submenu ('[SUBMENU_LABEL] →' offering PNG, SVG, and JSON export options), a 6-dot jewel-toned color tag selector row, a crimson-highlighted destructive action row, and crisp gesture-gated Web Audio hover and click feedback. Mute toggle, Controls popover, and copyable shadcn/Tailwind React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Design engineers, creative tool builders, and frontend teams crafting refined dark refractive glass context menus and nested flyout interactions in React and Tailwind CSS.
- Goal: Showcase one museum-grade translucent midnight glass right-click menu already open at center stage where Fresnel specular edges, spring right-click re-spawning, keyboard shortcuts, hoverable nested Export As submenu, color tag dots, destructive highlight, and crisp optical click audio feel native and tactile.
- Tone: Ultra-crisp nocturnal glass, luminous specular minimalism, desktop-instrument precision, and effortless kinetic spring craft.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: react (MIT), react-dom (MIT), lucide-react (ISC), tailwindcss (MIT), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false }.
  - Import self-hosted @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx; zero external CDN links.
  - Organize cleanly into modular files: src/content.ts, src/types/menu.ts, src/lib/glassAudio.ts, src/lib/exportTsx.ts, src/hooks/useReducedMotion.ts, src/components/GlassSubmenu.tsx, src/components/GlassContextMenu.tsx, src/components/StageCornerChrome.tsx, src/components/ControlsPopover.tsx, src/components/CodeDrawer.tsx, src/App.tsx, src/main.tsx, and src/index.css.
  - CRITICAL: Pin the outer bottom-right floating corner chrome container (holding the Mute toggle, Controls trigger/popover, and Code drawer trigger/slide-over) at fixed bottom-4 right-4 (16px inset) and ALWAYS put the exact HTML attribute data-vf-stage-chrome on that outer fixed wrapper so thumbnails and hover videos cleanly hide corner chrome while keeping it 100% interactive in the live demo.
  - Keep the outer 100dvh studio backdrop strictly pure uniform solid #090B10 with zero viewport-wide radial gradients, wide ambient blobs, or edge vignettes! Keep all refractive glass specular sheen, Fresnel rim highlights, and subtle color-tag tint strictly contained inside the menu and submenu shells.
  - Open ALREADY visible and gracefully centered dead-center on initial load (never hidden waiting for a right-click first!), with width 280px on desktop and responsive fit on 390x844 mobile (zero horizontal overflow).
  - Handle onContextMenu across the full-viewport #090B10 stage so right-clicking anywhere prevents the native menu and re-spawns the glass menu at the pointer coordinates (strictly clamped with 16px safe padding inside the viewport) with a crisp spring pop animation and incremented spawn key. If the user left-clicks the empty stage backdrop to dismiss the menu, reveal one quiet centered translucent pill ('Right-click anywhere · Click to reopen') so the stage always stays discoverable.
  - Build the menu with crisp grouped actions separated by hairline #273046 dividers: compact target header row showing the active color tag dot, '[TARGET_OBJECT]', and an ephemeral inline feedback pill when actions run; Group 1: 'Copy Element' (⌘C), 'Duplicate Layer' (⌘D), 'Copy Style Tokens' (⌥⌘C); Group 2: interactive hoverable AND clickable '[SUBMENU_LABEL]' row (⇧⌘E + ChevronRight) plus 'Lock Position' (⌘L, toggles live locked checkmark badge); Group 3: '[TAG_ROW_LABEL]' interactive 6-dot color tag selector row (Sky #60A5FA, Violet #A78BFA, Emerald #34D399, Amber #FBBF24, Rose #FB7185, Pearl #E2E8F0) with active spring ring; Group 4: crimson-highlighted destructive action '[DESTRUCTIVE_LABEL]' (⌫) with safe inline undo chip on click.
  - Build src/components/GlassSubmenu.tsx as an interactive floating translucent refractive glass flyout triggered on hover, click, or ArrowRight over '[SUBMENU_LABEL]', with a forgiving hover bridge so pointer movement never prematurely closes it. List 3 rich export actions: 'PNG · 2x Retina' (with Image icon), 'SVG · Crisp Vector' (with FileCode2 icon), and 'JSON · Style Tokens' (with Braces icon). Automatically flip the submenu to the left side if spawned near the right viewport edge on desktop, and expand cleanly inline/stacked inside the menu frame on narrow mobile screens (<640px) so 390px viewports stay 0px overflow.
  - Support full keyboard navigation (ArrowUp/ArrowDown across menu items, ArrowRight/ArrowLeft for submenu, Enter/Space to invoke, plus live ⌘C/Ctrl+C, ⌘D/Ctrl+D, ⇧⌘E/Ctrl+Shift+E shortcut bindings updating the inline feedback pill).
  - Build src/lib/glassAudio.ts using pure Web Audio API (zero external audio files, strictly gesture-gated on first user interaction): synthesize a delicate crystalline optical micro-tick on item hover/keyboard focus (throttled >=45ms), a refined higher glass chime on submenu open or export selection, a crisp soft spring pop on right-click spawn, and a subdued low caution detent on destructive action.
  - Keep GlassContextMenu.tsx and GlassSubmenu.tsx cleanly decoupled from StageCornerChrome so the Code drawer's 1-click Copy TSX exports a clean standalone shadcn/Tailwind + React TypeScript snippet.

## Variables
- [BRAND] — Fictional Creative Tool Name (default: "Vespera Studio"). Invented design software brand used in page title and exported TSX header.
- [TARGET_OBJECT] — Selected Layer Context Label (default: "Hero Frame · Glass Card"). Compact header caption inside the top of the context menu identifying the targeted element.
- [SUBMENU_LABEL] — Nested Submenu Trigger Label (default: "Export As"). Label of the interactive hoverable row opening the PNG/SVG/JSON nested glass submenu.
- [TAG_ROW_LABEL] — Color Tag Selector Row Label (default: "Color Tag"). Compact section label beside the 6 jewel-toned color tag dots.
- [DESTRUCTIVE_LABEL] — Destructive Action Label (default: "Delete Layer"). Crimson-highlighted destructive menu item placed in the bottom action group.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/glass-contextual-right-click-menu in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/glass-contextual-right-click-menu?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/glass-contextual-right-click-menu · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
