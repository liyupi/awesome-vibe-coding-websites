# Floating Quick Action Island Toolbar

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A museum-grade standalone morphing floating quick-action island toolbar for [BRAND], centered on a pure uniform frosted-daylight studio stage (#F5F5F7). Opens directly in its signature expanded active state—combining a translucent frosted glass command capsule with an integrated contextual parameter tray, keyboard shortcut keycaps, spring-mounted tooltips, and magnetic press detents—and smoothly morphs into a compact glanceable status pill on toggle or keyboard shortcut. Includes a minimal bottom-right floating corner pill tagged with data-vf-stage-chrome for sound toggle, compact/expanded demo switcher, frosted theme preview, and a copyable React/Tailwind TSX drawer.

- Audience: Design engineers, canvas tool builders, and frontend developers adding tactile floating toolbars and morphing status islands to modern web applications.
- Goal: Showcase physical spring morphing, specular frosted daylight glass surfaces, real keyboard shortcut responsiveness, crisp 390px mobile fit, and clean drop-in React TSX.
- Tone: Crisp, luminous, tactile, and effortlessly fluid — optical daylight glass clarity paired with precision instrument detents.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), framer-motion (MIT), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build.sourcemap: false for portable static hosting.
  - Import self-hosted Fontsource CSS in src/main.tsx: @fontsource/space-grotesk/500.css, @fontsource/space-grotesk/600.css, @fontsource/space-grotesk/700.css, @fontsource/inter/400.css, @fontsource/inter/500.css, @fontsource/inter/600.css, @fontsource/jetbrains-mono/400.css, and @fontsource/jetbrains-mono/500.css.
  - Configure tailwind.config.js fontFamily tokens: display -> ['Space Grotesk', 'system-ui', 'sans-serif'], sans -> ['Inter', 'system-ui', 'sans-serif'], mono -> ['JetBrains Mono', 'monospace'].
  - Keep all default labels, tool actions, keyboard shortcuts, contextual tray controls, and status telemetry inside src/content.ts.
  - Implement src/sound.ts using pure Web Audio API synthesis (subtle crisp switch clicks, soft glass morph whoosh, and subtle completion chime; muted by default until user gesture enables audio).
  - Wrap the root in Framer Motion MotionConfig reducedMotion='user' so prefers-reduced-motion disables spring travel gracefully.

## Variables
- [BRAND] — Workspace or tool name (default: "Lumenis Canvas"). Fictional workspace shown in the island metadata and TSX drawer.
- [ACTIVE_MODE] — Default active selection pill (default: "3 Layers Selected"). Status readout shown inside the island header and compact pill.
- [PRIMARY_ACTION] — Primary CTA pill label (default: "Share Snapshot"). Highlighted cobalt pill button on the right edge of the island.
- [STATUS_LABEL] — Live sync indicator text (default: "Auto-saved"). Subtle status text displayed in the compact pill and tray header.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/floating-quick-action-island-toolbar in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Daylight Studio `#F5F5F7` — Uniform zero-chrome studio backdrop surrounding the centered floating island
- Frosted Pearl `#FFFFFF` — Translucent glass island capsule and contextual tray surface (84%-92% opacity with backdrop blur and specular inner rim)
- Mist Well `#E8ECF3` — Hovered tool pill wash, recessed shortcut keycap surface, and subtle segment tracks
- Deep Slate Ink `#141821` — Primary tool labels, active icons, keycap characters, and high-contrast titles
- Cool Steel `#5A6478` — Secondary metadata, shortcut badges, inactive icon strokes, and zoom readouts
- Optical Cobalt `#2563EB` — Active selected tool indicator, primary action button fill, and crisp keyboard focus rings
- Glacier Cyan `#0891B2` — Live pulse dot, active snap-to-grid badge, and subtle ambient prism highlight beneath the glass
- Emerald Ready `#059669` — Inline action execution confirmation pill and synced telemetry dot
- Specular Rim `#D6DCE8` — 1px outer hairline border separating frosted surfaces from the daylight studio canvas
- Midnight Glass Stage `#0F1218` — Optional dark frosted preview surface toggled exclusively via the corner chrome pill

### Typography
- Island Status & Section Titles: Space Grotesk (OFL), weights 500/600/700
- Tool Labels, Tooltips & Controls: Inter (OFL), weights 400/500/600
- Shortcut Keycaps, Metrics & Code: JetBrains Mono (OFL), weights 400/500

### Layout & motion
- Spacing: Uniform studio viewport padding 24px on desktop and 16px on mobile; centered floating island stack max-width 660px on desktop (morphing cleanly down to 264px compact status pill) and max-width 358px on 390px mobile with 10px gap between contextual tray and primary glass capsule.
- Radius: 9999px full capsule on the primary floating toolbar and compact status pill, 22px soft squircle on the docked contextual tray, 12px inner action chips, 6px monospace keyboard shortcut keycaps, and 16px corner code drawer.
- Motion: Compact-to-expanded island morph uses shared Framer Motion layout spring (stiffness: 420, damping: 32, mass: 0.85) so width, height, and border-radius interpolate as one physical liquid-glass body.
- Motion: Hovering any toolbar action spawns a spring-mounted floating tooltip 10px above the capsule (y: 6 -> 0, opacity: 0 -> 1, stiffness: 500, damping: 30) displaying the full command name and shortcut keycap.
- Motion: Every action button applies a tactile pointer-down press detent (scale: 0.94, 80ms) and glides an optical-cobalt active highlight pill via shared layoutId.
- Motion: Triggering any quick action or primary CTA morphs a crisp inline emerald feedback chip ('Aligned horizontally · 16px gap', 'Snapshot link copied') inside the contextual strip for 1800ms.
- Motion: Real keyboard shortcuts (V, C, A, I, S for tools; Space or Escape to morph between expanded and compact states) trigger identical tactile button detents and state updates.
- Imagery: Pure code-drawn frosted daylight glass craft with subtle CSS multi-layer elevation shadows, top specular 1px white highlight edge, tiny ambient cobalt/cyan radial sheen strictly behind the pill (keeping the surrounding studio uniform #F5F5F7), and Lucide icons. Zero external image or video assets.

## Pages & Sections
### [BRAND] — Floating Quick Action Island (`index.html`)
1. **Pure Daylight Studio Stage** — A full-viewport uniform Daylight Studio (#F5F5F7) backdrop with zero navigation header, zero marketing copy, zero fake phone or monitor bezel, and zero page footer. Houses strictly the centered morphing Floating Quick Action Island assembly and the discreet bottom-right corner chrome pill.
   Layout: min-h-screen w-full flex items-center justify-center bg-[#F5F5F7] px-4 py-8 transition-colors duration-300 (switches smoothly to #0F1218 when dark glass preview is toggled from corner chrome).
   Motion: Clean initial spring settle on mount; all controls are immediately visible and interactive on first paint.
2. **Contextual Quick-Action Sub-Tray (Expanded State)** — Docked seamlessly 10px directly above the main action capsule whenever the island is expanded (its default high-recognition state). Displays a crisp single-row contextual bar tailored to the currently active tool: e.g., when 'Align' (default active tool) or 'Select' is active, shows [ACTIVE_MODE] with a Glacier Cyan live dot, quick tactile alignment chips ('Align Left', 'Center', 'Distribute'), a Snap-to-Grid toggle pill, and an interactive zoom detent stepper ('75% / 100% / 125%'); switching tools to 'Comment', 'Inspect', or 'Style' dynamically swaps the tray controls (e.g., quick pin color dots, live token/spacing readout chip, or opacity detent slider) with smooth crossfade. Also displays the live emerald confirmation toast ('Distributed evenly') whenever a command fires.
   Layout: Centered frosted glass tray (`w-full max-w-[600px] rounded-[22px] bg-white/86 backdrop-blur-xl border border-[#D6DCE8] px-4 py-3 shadow-[0_14px_36px_-14px_rgba(20,24,33,0.14)]`); wraps cleanly into two neat compact rows on 390px mobile with zero horizontal overflow.
   Motion: Framer Motion AnimatePresence height + scale-y spring (stiffness: 440, damping: 32) as the tray expands from or folds into the main island capsule.
3. **Morphing Primary Floating Action Island Capsule** — The signature centered frosted-glass capsule. In its default Expanded state: left cluster holds a crisp morph-collapse toggle pill with a pulsing Glacier Cyan sync dot + workspace tag ([BRAND] · [STATUS_LABEL]); center cluster holds 5 tactile action triggers — 'Select' (V), 'Align' (A — active by default with Optical Cobalt highlight and open spring tooltip badge), 'Comment' (C), 'Inspect' (I), and 'Layers' (L) — each featuring crisp icons, monospace shortcut keycaps on desktop, spring hover tooltips, and magnetic press detents; right cluster holds the Optical Cobalt [PRIMARY_ACTION] pill button with instant checkmark confirmation feedback. Clicking the collapse handle (or pressing Space) smoothly morphs the entire capsule into the Compact Status Pill (~264px wide) displaying only the pulsing live dot, [ACTIVE_MODE], [STATUS_LABEL], and an 'Expand' shortcut chip ('Space') — clicking anywhere on the compact pill springs it cleanly back to the full toolbar.
   Layout: Desktop: single-row horizontal capsule (`max-w-[660px] rounded-full p-2 flex items-center gap-1.5 bg-white/88 backdrop-blur-2xl border border-[#D6DCE8] shadow-[0_2px_6px_rgba(20,24,33,0.05),0_20px_48px_-14px_rgba(20,24,33,0.16)]`). Mobile (<640px): compact rounded-[26px] two-tier capsule (`w-full max-w-[358px]`) placing the 5 tactile 44px icon buttons evenly across a 5-column strip above a slim status + [PRIMARY_ACTION] row so zero labels clip or scroll horizontally.
   Motion: Shared-layout spring morph between compact pill and expanded capsule, gliding active-tool indicator pill, spring tooltips on hover/focus, and subtle pointer-down scale detents.
4. **Minimal Corner Stage Chrome & Copyable TSX Drawer** — Discreet floating utility pill pinned to the bottom-right corner (`fixed bottom-4 right-4 z-40`) with `data-vf-stage-chrome` on its outermost wrapper element so automated thumbnails and hover video capture only the pure floating island. Houses: (1) Compact/Expanded state quick toggle, (2) Web Audio tactile click mute/unmute toggle, (3) Daylight / Midnight Frosted glass preview toggle, and (4) 'Copy TSX' drawer trigger opening a clean sheet with copyable standalone React + TypeScript + Tailwind code for `<FloatingActionIsland />`.
   Layout: Compact frosted pill (`rounded-full px-2 py-1.5 bg-white/90 backdrop-blur-md border border-[#D6DCE8] shadow-md flex items-center gap-1`); modal code drawer max-w-[640px] with one-click copy confirmation.
   Motion: 200ms opacity + scale spring for the code drawer and tactile hover pills.

## Assets
- icon: Install lucide-react (ISC) for all crisp vector icons (MousePointer2, AlignHorizontalSpaceAround, MessageSquarePlus, ScanSearch, Layers, Sparkles, Share2, Check, Minimize2, Maximize2, Magnet, ZoomIn, ZoomOut, Volume2, VolumeX, Sun, Moon, Code2, Copy, X).
- font: Self-host Space Grotesk (OFL), Inter (OFL), and JetBrains Mono (OFL) via @fontsource packages bundled locally into dist/.

## Don'ts
- Never place a top navbar, marketing heading, explanatory paragraph, sidebar, fake device frame, or page footer on the studio canvas — keep the backdrop pure uniform #F5F5F7.
- Never omit the `data-vf-stage-chrome` attribute on the outermost fixed wrapper of the bottom-right floating corner controls pill.
- Never mention real design tools, operating systems, hardware makers, or commercial software brand names anywhere in copy, shortcuts, or code.
- Never draw recognizable commercial hardware silhouettes (such as phone notches or specific desktop docks).
- Never include calendar dates, timestamps, or year strings anywhere in the UI or code.
- Never load external fonts, CDNs, analytics, or external audio/image URLs.
- Never cause horizontal overflow or clipped labels at 390x844 mobile viewport.
- Never emit source maps in dist/ (keep build.sourcemap: false) or include any backend API calls.

---
— Prompt by VibeFather · https://vibefather.ai/t/floating-quick-action-island-toolbar · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
