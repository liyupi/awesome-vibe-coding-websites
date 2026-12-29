# Spatial File Tree Breadcrumb Bar

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A standalone, calm-workspace multi-level breadcrumb bar and anchored collapsible folder tree navigator for [BRAND] with clickable sibling menus, color-coded file badges, inline segment renaming, live slash-path copying, and keyboard quick-jump filtering—staged alone on a pure uniform warm-paper canvas with a minimal corner chrome pill for presets, subtle sound toggle, and copyable TSX code.

- Audience: Product designers, frontend engineers, and developer-tool teams building documentation portals, cloud file managers, or collaborative editors who need a refined drop-in spatial path navigator.
- Goal: Deliver an immediately interactive, keyboard-accessible workspace breadcrumb and folder tree that feels calm, fast, and tactile at both desktop and mobile sizes, with ready-to-copy React and Tailwind component code.
- Tone: Calm, editorial, uncluttered workspace craft with warm tactile restraint and sharp typographic hierarchy.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: framer-motion (MIT), lucide-react (ISC), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static builds resolve relative paths cleanly and never emit source maps.
  - Import @fontsource/inter (weights 400, 500, 600, 700) and @fontsource/jetbrains-mono (weights 400, 500, 600) in src/main.tsx and map them to Tailwind fontFamily sans and mono.
  - Centralize the default workspace tree, alternate workspace presets, file-type badge tokens, and copyable TSX source snippet in src/content.ts so swapping variables updates all visible paths cleanly.
  - Implement gentle mechanical UI ticks in src/lib/sound.ts purely via the browser Web Audio API, creating AudioContext only after the first pointer or keyboard gesture.
  - Wrap motion components in Framer Motion MotionConfig reducedMotion='user' and include a CSS @media (prefers-reduced-motion: reduce) fallback.

## Variables
- [BRAND] — Workspace name (default: "Cedarbase"). Fictional workspace name shown in the root breadcrumb pill and tree header.
- [ROOT_FOLDER] — Primary top-level folder (default: "Product Specs"). Top-level directory shown expanded in the default breadcrumb trail.
- [ACTIVE_FILE] — Initially selected file (default: "billing-engine.mdx"). Default highlighted leaf document inside the active folder branch.
- [PATH_PREFIX] — Copied path root slug (default: "cedarbase"). Lowercase slug prefix used when copying the full slash-separated file path.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/spatial-file-tree-breadcrumb-bar in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Warm Paper Canvas `#FBFBF9` — Flat uniform full-viewport daylight studio backdrop with zero patterns or outer chrome
- Crisp Sheet `#FFFFFF` — Primary breadcrumb rail and anchored spatial folder tree popover surface
- Warm Charcoal `#1C1917` — Primary file names, active breadcrumb segment text, and crisp heading labels
- Quiet Indigo `#4338CA` — Active selected tree node accent bar, keyboard focus highlight, and TSX badge ink
- Indigo Whisper `#EEF2FF` — Soft highlight wash behind the active tree item and TSX file type badge
- Forest Sage `#15803D` — Path-copied confirmation badge, synced status indicator dots, and SVG file badge ink
- Terracotta Ink `#C2410C` — MDX document file-type badge accent paired with warm apricot wash (#FFF7ED)
- Stone Well `#F5F4F0` — Quick-jump filter well, subtle row hover fill, and keyboard shortcut keycap pills
- Stone Muted `#57534E` — Parent breadcrumb segments, file size metadata, and keyboard hint captions (>= 7:1 WCAG AA contrast)
- Hairline Stone `#E7E5E0` — 1px outer card borders, nested folder vertical guide rails, and subtle dividers

### Typography
- Workspace UI & Folder Labels: Inter (OFL), weights 400/500/600/700
- Paths, File Badges, Keycaps & TSX Code: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Full-viewport centered stage (min-h-[100dvh] flex items-center justify-center p-4 sm:p-8) holding a single unified component assembly constrained to max-w-[660px] w-full, with a 52px-tall breadcrumb rail separated by an 8px spatial gap from the anchored folder tree panel (max-h-[440px] internal list), and 16px inset for the bottom-right corner chrome pill.
- Radius: 16px outer breadcrumb rail and folder tree card radius, 10px search input and active tree row radius, 6px file-type badge and keycap radius, and full pill radius (9999px) for status indicators and corner chrome.
- Motion: Folder expand/collapse uses smooth height and opacity spring transitions (220ms cubic-bezier(0.22, 1, 0.36, 1)) with 90-degree chevron rotation.
- Motion: Active tree selection indicator glides smoothly between items with Framer Motion shared layoutId (stiffness 480, damping 36).
- Motion: Breadcrumb trail segments animate in gently from right (x: 8 to 0, 180ms) whenever navigation descends into a deeper folder or switches sibling files.
- Motion: Copy path button morphs from Copy icon to Forest Sage Check badge for 1800ms with a crisp micro-scale spring.
- Motion: All spring transitions collapse to instant clean state swaps under prefers-reduced-motion.
- Imagery: Pure code-crafted vector UI: custom inline SVG geometric workspace emblem for [BRAND], crisp 1.5px stroke icons from lucide-react, semantic color-coded monospace extension badges (MDX, TSX, JSON, SVG, SQL), and zero external bitmaps.

## Pages & Sections
### [BRAND] — Spatial File Tree Breadcrumb Bar (`index.html`)
1. **Pure Studio Canvas Stage** — A completely flat, uniform warm-paper studio backdrop (#FBFBF9) centering solely the Spatial File Tree Breadcrumb Bar assembly (rail + default-expanded spatial tree card) and the tucked bottom-right floating corner chrome pill. Zero top page navbars, zero OS window traffic lights, zero marketing copy, and zero footers.
   Layout: Full viewport height flex container (min-h-[100dvh] w-full flex items-center justify-center bg-[#FBFBF9] px-4 py-8 sm:px-8) centering the component at realistic reusable workspace dimensions (w-full max-w-[660px]) with zero horizontal overflow on 1440x900 desktop and 390x844 mobile.
   Motion: Static zero-distraction backdrop; component renders fully visible immediately on first paint with its folder tree expanded.
2. **Multi-Level Spatial Breadcrumb Rail** — Elevated Crisp Sheet (#FFFFFF) horizontal bar showing the active workspace path: custom geometric emblem + '[BRAND]' / '[ROOT_FOLDER]' / 'Core Release' / '[ACTIVE_FILE]' with crisp slash separators and subtle sibling-switcher chevrons. Clicking any ancestor segment opens a compact floating sibling dropdown menu to jump laterally across folders. Double-clicking the active segment (or tapping its inline edit icon) converts it into a focused inline rename input (Enter commits across both breadcrumb and tree; Escape cancels). Right-aligned utility controls include a live 'Copy Path' button (copying '[PATH_PREFIX]/product-specs/core-release/billing-engine.mdx' with a Forest Sage 'Copied' state), a '⌘K' quick-jump focus button, and a tree expand/collapse toggle button.
   Layout: Single-row flex rail (min-h-[52px] px-3 py-2 flex items-center justify-between gap-2) with overflow-safe truncation; on mobile (< 640px), intermediate folders collapse automatically into an interactive '…' dropdown chip so root, active file, copy, and tree toggle remain spacious with >= 44px tap targets.
   Motion: Active segment pill transitions gently on path change (180ms); sibling dropdown pops cleanly below the clicked segment (scale 0.97 to 1, 150ms).
3. **Quick-Jump Filter & Collapsible Folder Tree Panel** — Anchored directly below the breadcrumb rail and OPEN BY DEFAULT on initial load so the component immediately displays its signature active state. Header contains an instant filter input ('Jump to file or folder…' with '/' shortcut badge, Cmd/Ctrl+K global shortcut support, and match count pill) plus a quick '+ New File' inline creator button. Below sits an interactive 3-level workspace hierarchy pre-populated with realistic fictional product documents and code modules across 3 folders: '[ROOT_FOLDER]' (expanded: 'Core Release' expanded containing '[ACTIVE_FILE]' selected + 'tier-pricing.tsx' + 'webhook-schema.json'; 'Architecture' expanded containing 'event-stream.sql' + 'diagram-nodes.svg') and 'Design Tokens' (collapsed by default, expandable on click to reveal 'palette-tokens.json' + 'motion-curves.tsx'). Each row shows an indentation guide rail, disclosure chevron for folders, crisp Lucide icon, semantic color-coded monospace extension badge (MDX / TSX / JSON / SVG / SQL), status dot ('Synced' in Forest Sage, 'Draft' in Amber, 'Pinned' star), file size in JetBrains Mono ('14 KB', '6.2 KB'), and hover quick-actions for inline rename and pin.
   Layout: Crisp Sheet (#FFFFFF) rounded-16px card with 1px Hairline Stone (#E7E5E0) border, soft architectural shadow, internal 8px padding, and crisp 1px vertical indent lines at each tree depth; keyboard arrow keys (ArrowUp / ArrowDown / ArrowLeft / ArrowRight / Enter) traverse visible nodes seamlessly with visible focus ring.
   Motion: Shared-element Indigo Whisper (#EEF2FF) highlight with a 3px Quiet Indigo (#4338CA) left pill bar glides smoothly between rows; folder subtrees expand/collapse fluidly over 220ms.
4. **Spatial Tree Status & Keyboard Hint Strip** — Subtle 34px footer strip tucked inside the bottom edge of the folder tree card showing live active path preview in monospace ('[PATH_PREFIX]/product-specs/core-release/[ACTIVE_FILE]'), live item count ('8 files · 4 folders'), and minimal keycap hints ('↑↓ Move', '↵ Open', '⌘K Jump', 'Double-click Rename').
   Layout: Compact flex strip (px-3.5 py-2 border-t border-[#E7E5E0] bg-[#FAF9F6] rounded-b-[16px] flex items-center justify-between gap-2 text-xs text-[#57534E]); keycap hints hide gracefully on narrow 390px screens while keeping the live path count clean.
   Motion: Static grounding rail with crisp tabular numeral count updates whenever files are filtered or added.
5. **Corner Stage Chrome Pill & TSX Code Drawer** — Minimal floating pill tucked into the outer bottom-right corner carrying the mandatory HTML attribute data-vf-stage-chrome on both the pill container and its collapsible code drawer overlay. Provides three clean controls: (1) a workspace preset cycler ('Product Specs' / 'Design Monorepo' / 'Research Vault') that swaps the live tree hierarchy, (2) a tactile Web Audio mute/unmute icon button, and (3) a 'TSX Code' button opening a right slide-over drawer with syntax-highlighted copyable SpatialBreadcrumbTree.tsx React + Tailwind + shadcn-style component source and TypeScript props reference.
   Layout: Fixed bottom-right wrapper (fixed bottom-4 right-4 z-40) carrying data-vf-stage-chrome='' styled as a translucent porcelain pill (bg-white/90 backdrop-blur-md border border-[#E7E5E0] rounded-full p-1 shadow-sm flex items-center gap-1). The code drawer stays closed by default and opens as a clean 460px sheet (full-width on 390px mobile) also tagged with data-vf-stage-chrome=''.
   Motion: Drawer glides smoothly from right over 240ms cubic-bezier(0.22, 1, 0.36, 1); copy button confirms with a Forest Sage check icon for 1800ms.

## Assets
- font: Self-host Inter (weights 400, 500, 600, 700, OFL) via @fontsource/inter.
- font: Self-host JetBrains Mono (weights 400, 500, 600, OFL) via @fontsource/jetbrains-mono.
- icon: Use lucide-react (ISC license) for crisp 1.5px stroke icons (Folder, FolderOpen, FileCode2, FileText, FileJson, Database, Image, ChevronRight, ChevronDown, Search, Copy, Check, Pencil, Plus, Star, Volume2, VolumeX, Code2, MoreHorizontal, X) plus a custom inline SVG geometric mark for [BRAND].

## Don'ts
- Do not surround the breadcrumb and tree component with marketing headers, landing copy, sidebars, desktop OS window frames, or footers—keep the viewport a pure uniform #FBFBF9 daylight canvas.
- Do not omit the exact attribute data-vf-stage-chrome on the bottom-right corner chrome pill wrapper and its collapsible TSX code drawer overlay.
- Do not open the component with the folder tree collapsed; always open directly in its signature active state with the breadcrumb rail and expanded 3-level folder tree visible.
- Do not stretch the component across 1440px; keep realistic reusable workspace dimensions (max-w-[660px]) centered cleanly on the studio canvas.
- Do not reference real IDE, design tool, or note-taking brand names, proprietary file icon names, competitor names, or calendar years/dates anywhere in copy or file names.
- Do not load Google Fonts, remote CDN scripts, or external audio/image assets; self-host all Fontsource packages and synthesize subtle UI clicks solely via the Web Audio API.
- Do not emit source maps or require any backend filesystem API; configure base: './' and build.sourcemap: false in vite.config.ts.
- Do not allow horizontal overflow at 390x844 mobile; collapse middle breadcrumb segments into an interactive ellipsis popover on small screens and maintain >= 44px touch targets.

---
— Prompt by VibeFather · https://vibefather.ai/t/spatial-file-tree-breadcrumb-bar · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
