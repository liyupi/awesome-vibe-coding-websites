# Elastic Kanban Column Drag Card

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform crisp porcelain solid canvas (#F6F7F9) with zero permanent headers, navbars, hero marketing copy, sidebars, or footers. Presents ONE tactile, sleek 3-column mini sprint Kanban widget ('To Do', 'In Progress', 'Shipped') pre-populated with 5 crisp fictional task cards supporting real pointer drag-and-drop across all three columns (with physical spring lift, velocity-driven micro-tilt, and magnetic drop-slot indicator) AND accessible click-to-advance/retreat arrows on every card, live tabular column counter pills, color-coded priority dot chips ('Urgent', 'High', 'Normal'), an inline '+ [QUICK_ADD_LABEL]' composer directly inside the To Do lane, and subtle gesture-gated Web Audio mechanical pickup/drop click acoustics. Mute toggle, Controls popover (Spring Tilt intensity, Compact/Comfortable density, Reset Board), and copyable shadcn/Tailwind + React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Design engineers, SaaS product teams, and frontend developers building tactile Kanban boards and spring drag-and-drop cards in React and Tailwind CSS.
- Goal: Showcase one museum-grade tactile 3-column mini sprint Kanban card centered on a pure #F6F7F9 porcelain stage where pointer dragging, velocity spring tilt, click-to-advance arrows, inline quick task entry, live column counts, and mechanical drop clicks feel instantaneous and physical.
- Tone: Crisp porcelain precision, refined bento geometry, tactile industrial minimalism, and snappy physical responsiveness.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: react (MIT), react-dom (MIT), lucide-react (ISC), tailwindcss (MIT), @tailwindcss/vite (MIT), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false }.
  - Import self-hosted @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx; zero external CDN links.
  - Structure into clean modular files: src/content.ts, src/types/kanban.ts, src/lib/kanbanAudio.ts, src/lib/exportTsx.ts, src/hooks/useReducedMotion.ts, src/components/KanbanCardItem.tsx, src/components/QuickTaskComposer.tsx, src/components/ElasticKanbanCard.tsx, src/components/StageCornerChrome.tsx, src/components/ControlsPopover.tsx, src/components/CodeDrawer.tsx, src/App.tsx, src/main.tsx, and src/index.css.
  - CRITICAL: Pin the outer bottom-right floating corner chrome container (holding the Mute toggle, Controls trigger/popover, and Code drawer trigger/slide-over) at fixed bottom-4 right-4 (16px inset) and ALWAYS put the exact HTML attribute data-vf-stage-chrome on that outer fixed wrapper so thumbnails and hover videos cleanly hide corner chrome while keeping it 100% interactive in the live demo.
  - Keep the outer 100dvh studio backdrop strictly pure uniform solid #F6F7F9 with zero viewport-wide radial gradients, dot grids, noise borders, or vignette edges.
  - Populate src/content.ts with 5 crisp, fictional engineering tasks distributed cleanly across the 3 columns on initial load (ZERO calendar dates or years anywhere!): To Do (2 cards: 'VLT-104' 'Refine spring drawer detent curve' priority 'high' tag 'Motion' pts '3pt'; 'VLT-108' 'Audit dark surface hairline contrast' priority 'normal' tag 'Tokens' pts '2pt'), In Progress (2 cards: 'VLT-101' 'Pointer drag hit-test across lanes' priority 'urgent' tag 'Core' pts '5pt'; 'VLT-105' 'Synthesize soft mechanical click' priority 'high' tag 'Audio' pts '2pt'), Shipped (1 card: 'VLT-099' 'Zero-layout-shift tabular counters' priority 'normal' tag 'UI' pts '1pt').
  - Implement smooth, rock-solid custom Pointer Events drag-and-drop (pointerdown/pointermove/pointerup with pointer capture + 4px drag threshold so clicks never accidentally start a drag): when dragging a card, render a floating elevated ghost portal following the pointer smoothly with scale(1.035), crisp layered studio drop shadow, and subtle velocity-proportional horizontal tilt clamped to [-6deg, +6deg] (damped back to 0deg as pointer slows, disabled under prefers-reduced-motion). Leave a recessed dashed magnetic placeholder slot in the source/hovered target column and highlight the active drop lane with a crisp #3B82F6 ring tint.
  - Every task card ALSO includes tactile click-to-advance/retreat icon buttons (ChevronLeft when not in To Do, ChevronRight when not in Shipped, with accessible aria-label like 'Move task to In Progress') so keyboard users, touch users, and automated click interactions can advance tasks smoothly between columns with a crisp spring settle animation.
  - Each column header displays a color-keyed status dot (Slate #64748B for 'To Do', Cobalt #2563EB for 'In Progress', Emerald #059669 for 'Shipped'), crisp column title, and a live animated tabular counter pill showing the current card count.
  - Include an interactive '+ [QUICK_ADD_LABEL]' inline trigger at the bottom of the 'To Do' column: clicking opens a sleek inline composer inside the lane with a clean title input, one-click priority cycle chip ('Normal' / 'High' / 'Urgent'), and Add/Cancel controls (Enter submits, Escape cancels). Adding a task inserts a fresh card with auto-incremented issue key (e.g. 'VLT-109'), increments the live counter pill immediately, and plays a crisp tactile tick.
  - Build src/lib/kanbanAudio.ts using pure Web Audio API (zero external audio files, strictly gesture-gated on first user interaction): synthesize a tiny dry mechanical pickup tick (780Hz 16ms triangle burst) on drag lift, a gentle column-hover detent click (520Hz 10ms) when crossing lanes, a gratifying precision mechanical drop click (dual-layer 260Hz low body thud + 1240Hz crisp 24ms snap) on drop or arrow advance, and a soft chime double-tick when moving a card into 'Shipped' or creating a Quick Task.
  - Keep ElasticKanbanCard.tsx cleanly decoupled from StageCornerChrome so the Code drawer exports a copy-ready standalone shadcn/Tailwind + React TypeScript snippet with 1-click Copy TSX.

## Variables
- [BRAND] — Fictional Product Studio Name (default: "Veltrix Labs"). Invented software studio name used in the page title, compact board eyebrow, and exported TSX header.
- [BOARD_TITLE] — Mini Sprint Widget Title (default: "Core UI Sprint"). Concise title displayed in the top-left header bar of the Kanban card.
- [SPRINT_CODE] — Cycle Badge Label (default: "SPRINT 14"). Compact monospace sprint identifier with zero calendar years.
- [QUICK_ADD_LABEL] — Inline Task Composer Trigger (default: "Quick Task"). Button label prefixed with '+' at the bottom of the To Do column.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/elastic-kanban-column-drag-card in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/elastic-kanban-column-drag-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/elastic-kanban-column-drag-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
