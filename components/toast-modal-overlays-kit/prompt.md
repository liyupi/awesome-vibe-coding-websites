# Toast & Modal Overlays Kit

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a crisp, immediately interactive **10-Component Spring Overlay & Notification Studio** for '[KIT_NAME]' featuring live demo triggers for '[PROJECT_NAME]' (sample toast '[TOAST_TITLE]'). Top studio toolbar includes Light/Dark mode toggle, Motion Physics preset (`Snappy / Smooth / Bouncy`), Toast Corner selector (`Top-Right / Bottom-Right / Bottom-Center`), and `Fire Demo Sequence` button. Displays **10 interactive preview cards** in a 2-column / 3-column bento showcase where each overlay is BOTH live-previewed inside its card stage AND launchable full-viewport on demand: (1) **Stacked Expandable Toast Deck** (hover fans stacked notifications apart, click fires Info/Success/Warning/Promise toasts, swipe/click dismiss); (2) **Draggable Bottom Sheet Drawer** (pointer drag handle with snap detents Half/Full/Close); (3) **Shared-Origin Morphing Dialog** (card smoothly expands into modal); (4) **4-Step Interactive Spotlight Tour** (darkened SVG cutout highlight stepping across UI controls); (5) **Contextual Anchored Popover** (auto-flipping arrow + quick settings); (6) **Hold-to-Confirm Destructive Modal** (radial ring fills while pressing for 1.2s); (7) **Async Promise Lifecycle Toast** (Loading spinner → morphs width smoothly into Success check); (8) **Slide-Over Detail Inspector Drawer** with nested tabs; (9) **Floating Batch-Undo Notification Pill** with countdown ring; (10) **Right-Click / Button Context Menu** with nested sub-menu flyout. Every card has a clean `Copy TSX` and `Copy AI Prompt` modal.

- Audience: Frontend engineers and design-system authors perfecting notification, dialog, and drawer UX.
- Goal: Let developers test tactile overlay motion physics live and copy accessible React/Tailwind patterns without boilerplate.
- Tone: Crisp design-system craftsmanship: calm backdrop scrims, spring-weighted elevation, effortless Esc-key dismissal.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Self-host all @fontsource font packages imported in src/main.tsx; zero external font or CDN requests.
  - Architect 18+ modular files across src/components/overlays/ (10 dedicated interactive overlay & toast components with ESC and backdrop dismissal), src/data/ (overlaySnippets.ts TSX & prompt exports), and src/components/ (OverlayToolbar.tsx, LiveToastHost.tsx, CodeModal.tsx).
  - Pre-render crisp visual miniatures of each overlay inside its showcase card so the initial screenshot looks alive and expressive before any click.
  - In any copyable code snippet UI, always show clean npm/ESM imports (e.g. `import ... from 'react'`) and NEVER include external CDN URLs (no jsdelivr, unpkg, cdnjs, or fonts.googleapis strings anywhere in source).
  - Zero console errors, zero calendar years, zero trademarked brand names, and zero <a href='./'> links. Ensure clean responsive alignment on both 1440x900 desktop and 390x844 mobile viewports.

## Variables
- [KIT_NAME] — Overlay kit name (default: "LayerCraft"). Invented component library name
- [TOAST_TITLE] — Sample toast message (default: "Design tokens synced cleanly"). Headline inside the live toast stack
- [PROJECT_NAME] — Demo project name (default: "Orbit Console"). Shown inside modal & drawer headers
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/toast-modal-overlays-kit in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/toast-modal-overlays-kit?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/toast-modal-overlays-kit · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
