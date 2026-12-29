# Package Manager CLI Install Tabs

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a museum-grade standalone UI component for [BRAND]: an ultra-crisp stark-grid developer CLI install bar with a spring-sliding active tab indicator across pnpm, npm, yarn, bun, and curl, syntax-highlighted package tokens and interactive flag chips, and a tactile copy-to-clipboard checkmark morph with subtle synthesized Web Audio click feedback. Present ONLY this single centered component on a pure uniform gallery-white studio backdrop (#FAFAFA) with zero headers, sidebars, marketing paragraphs, or footers, and fold optional controls plus a copyable React/Tailwind TSX code drawer into a minimal bottom-right floating corner pill tagged with data-vf-stage-chrome.

- Audience: Open-source maintainers, developer-tool founders, and frontend engineers adding a refined copy-paste install widget to documentation or product pages.
- Goal: Deliver an iconic, zero-clutter stark-grid CLI install card (max-width 600px) with measured spring-sliding tab geometry, vivid syntax highlighting, dynamic flag rewriting across 5 package managers, crisp 390px mobile responsiveness, and copyable TSX code inside its corner drawer.
- Tone: Swiss-grid technical precision, crisp, zero-fluff, tactile hardware detent.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts for subpath-safe static hosting without source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/ibm-plex-mono (400, 500, 600) in src/main.tsx.
  - Centralize package variables, manager command generators, syntax token builders, and toggleable flag definitions in src/content.ts so swapping [PACKAGE_NAME] or [CURL_ORIGIN] updates every tab and the exported TSX snippet automatically.
  - Measure tab button DOM rects (offsetLeft and offsetWidth with ResizeObserver) to animate a smooth spring-sliding indicator pill behind the active package manager tab across both desktop and 390px mobile.
  - Synthesize subtle Web Audio API mechanical switch clicks (for tab changes and flag toggles) plus a crisp double-tone confirmation chime (for clipboard copy) in src/sound.ts strictly after user gesture.

## Variables
- [BRAND] — Developer tool name (default: "Kestrel Kit"). Fictional developer library or CLI brand name shown in the subtle top-right package badge.
- [PACKAGE_NAME] — Scoped npm package name (default: "@kestrel-kit/core"). Package identifier rendered in pnpm, npm, yarn, and bun install commands.
- [CURL_ORIGIN] — Fictional install script domain (default: "get.kestrelkit.dev/install.sh"). Fictional HTTPS path shown when the curl tab is selected (never fetched).
- [VERSION_META] — Package version & bundle size (default: "v2.4.0 · 14.2 kB gzip"). Compact technical readout displayed in the utility strip (no dates or years).
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/package-manager-cli-install-tabs in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Gallery Studio Canvas `#FAFAFA` — Flat uniform full-viewport studio backdrop behind the centered stark-grid component
- Pure Architectural Card `#FFFFFF` — Primary component shell and inactive chip surfaces
- Obsidian Grid Ink `#09090B` — Primary borders, active sliding tab fill, and high-contrast command copy
- Architectural Rule `#D4D4D8` — Crisp 1px structural dividers separating header rail, command well, and flag bar
- Electric Cobalt Token `#1D4ED8` — Syntax color for package runner binary and active flag outlines
- Emerald Signal Flag `#059669` — Syntax color for CLI flags (--save-dev, --yes), copied checkmark, and active state dot
- Warm Amber Scope `#B45309` — Syntax color for scoped package identifier (@kestrel-kit/core) and curl URL
- Steel Muted Label `#52525B` — Inactive tab labels, prompt glyph, and utility descriptors (WCAG AA compliant)

### Typography
- Card Header & Active Labels: Space Grotesk (OFL), weights 500/600/700
- Flag Chips & Controls: Inter (OFL), weights 400/500/600
- CLI Command Line & TSX Drawer: IBM Plex Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Centered studio stage (min-h-screen flex items-center justify-center p-4 sm:p-8). Standalone component constrained to max-w-[600px] w-full with crisp 1px horizontal section seams and balanced 16px–20px horizontal padding.
- Radius: 14px crisp outer card corners with 1px architectural border (#18181B/15) and subtle 4px offset structural shadow; 8px active sliding tab pill and copy button; 6px flag chips; 9999px bottom-right corner chrome pill.
- Motion: Spring-sliding active tab indicator translating smoothly along X with width morphing (280ms cubic-bezier(0.22, 1.18, 0.36, 1)) across pnpm, npm, yarn, bun, and curl
- Motion: Subtle directional token fade-slide (160ms ease-out) whenever command tokens update on tab switch or flag toggle
- Motion: Tactile copy button press detent (scale 0.96) morphing clipboard icon into a stroke-animated SVG checkmark (stroke-dashoffset draw over 240ms) with emerald 'Copied' pill feedback for 1.8s
- Motion: Instant surface polarity swap (Light Stark Grid ↔ Obsidian Stark Grid) controlled from the bottom-right corner chrome pill
- Motion: Full prefers-reduced-motion compliance replacing spring travel and icon morphs with crisp instant state transitions
- Imagery: 100% crisp geometric typography, custom minimal inline-SVG checkmark/terminal glyphs, and Lucide icons. Zero bitmap images or trademarked third-party package-manager logos.

## Pages & Sections
### [BRAND] — Package Manager CLI Install Tabs (`index.html`)
1. **Pure Studio Stage Canvas** — A flat uniform gallery-white studio backdrop (#FAFAFA) framing ONLY the centered Package Manager CLI Install Tabs component and the minimal bottom-right floating corner chrome pill. No site header, no documentation sidebar, no marketing prose, and no footer.
   Layout: Full viewport flex container (min-h-screen w-full flex items-center justify-center bg-[#FAFAFA] p-4 sm:p-8 overflow-x-hidden) centering the widget container marked data-vf-component-root (max-w-[600px] w-full).
   Motion: Immediately rendered at full opacity on frame one with the pnpm tab active and syntax-highlighted flags visible.
2. **Spring-Sliding Package Manager Tab Rail** — Top architectural rail featuring five crisp runner tabs ('pnpm', 'npm', 'yarn', 'bun', 'curl') with subtle geometric monochrome glyphs on the left and a compact technical readout badge ('[BRAND]') on the right (hidden or tucked cleanly on 390px mobile so all 5 tabs fit comfortably without clipping). Supports full ARIA tablist semantics and ArrowLeft/ArrowRight keyboard switching.
   Layout: Single-row header bar with px-3.5 py-2.5 border-b border-[#E4E4E7] bg-[#F4F4F5]/70 flex items-center justify-between gap-2. Inner tablist uses relative positioning with a measured spring-sliding dark indicator pill (#09090B) behind the active tab.
   Motion: Measured DOM sliding pill moves with crisp elastic spring easing on tab click or keyboard arrow press, paired with a subtle Web Audio tactile click if enabled.
3. **Syntax-Highlighted Command Well & Tactile Copy Action** — Primary monospace command surface displaying a muted '$' shell prompt followed by individually colored syntax tokens: runner binary in Electric Cobalt (#1D4ED8, e.g. 'pnpm'), install subcommand in Obsidian Ink (#09090B, e.g. 'add'), scoped package identifier in Warm Amber (#B45309, e.g. '[PACKAGE_NAME]'), and active CLI flags in Signal Emerald (#059669, e.g. '-D --save-exact' or '--global' or '-fsSL' for curl). Default initial state has 'Dev (-D)' active so vibrant syntax-highlighted flags are immediately showcased on first load. Right side holds a crisp tactile Copy button ('Copy' with clipboard icon -> morphs into emerald 'Copied' with animated SVG checkmark).
   Layout: Spacious horizontal command well (px-4 sm:px-5 py-5 bg-[#FFFFFF]) pairing a scrollable-if-needed single-line or clean-wrapping monospace command container (text-[13.5px] sm:text-[14.5px] font-mono leading-relaxed) with a fixed-width shrink-0 Copy button so layout never jumps on state swap.
   Motion: Animated SVG checkmark path draws smoothly on copy; subtle border highlight flash in #059669 confirms clipboard write (with graceful fallback if clipboard API is restricted).
4. **Interactive CLI Flag Toggle & Metadata Strip** — Bottom architectural utility strip separated by a 1px crisp divider. Left side provides four live flag toggle chips ('Dev (-D)', 'Global (-g)', 'Exact', 'Auto Yes')—with 'Dev (-D)' toggled ON by default—that dynamically transform the command string across pnpm, npm, yarn, bun, and curl (disabling incompatible pairs like Dev + Global intelligently with instant mutual exclusion). Right side displays '[VERSION_META]' in subtle tabular mono.
   Layout: Compact utility bar (px-4 sm:px-5 py-3 bg-[#FAFAFA] border-t border-[#E4E4E7] flex flex-wrap items-center justify-between gap-2). Each flag chip has crisp 1px border, active emerald dot indicator, and >=30px hit height.
   Motion: Flag chips respond with crisp 140ms background/border tinting and subtle scale detent, playing a soft mechanical tick when sound is enabled.
5. **Corner Stage Chrome & TSX Code Drawer** — Minimal floating pill pinned to the bottom-right viewport corner (16px inset) tagged with data-vf-stage-chrome on its outer wrapper. Offers three controls: (1) Surface theme toggle switching the component card & studio stage between 'Stark Light' (#FAFAFA) and 'Stark Dark' (#09090B), (2) Web Audio micro-sound mute/unmute toggle, and (3) 'Code' button opening a collapsible drawer (inside the same data-vf-stage-chrome wrapper) displaying clean, copy-ready React + Tailwind TSX source code for the CLI Install Tabs component with one-click Copy TSX.
   Layout: Outer wrapper fixed bottom-4 right-4 z-50 with data-vf-stage-chrome. Compact pill stays out of the component's footprint; Code drawer opens cleanly above the pill (max-w-[520px] w-[calc(100vw-32px)] max-h-[70vh]).
   Motion: 220ms spring popover animation on the code drawer and checkmark confirmation on Copy TSX.

## Assets
- font: Self-host Space Grotesk (@fontsource/space-grotesk), Inter (@fontsource/inter), and IBM Plex Mono (@fontsource/ibm-plex-mono) via npm; zero CDN stylesheet links.
- icon: Use lucide-react (ISC) for Copy, Check, Terminal, Volume2, VolumeX, Sun, Moon, Code2, and X icons plus a bespoke stroke-animated inline SVG checkmark.

## Don'ts
- Do NOT render any documentation sidebar, header navbar, hero title block, feature grid, or page footer outside the centered CLI install component.
- Do NOT omit data-vf-stage-chrome on the outer wrapper of the bottom-right floating chrome pill and TSX code drawer.
- Do NOT draw trademarked third-party package manager logos or reference any real SaaS, cloud, or framework brand names anywhere in copy or code.
- Do NOT display any calendar years or release dates anywhere in the widget.
- Do NOT stretch the component past realistic reusable UI proportions (keep max-w-[600px]).
- Do NOT make external network requests, load CDN fonts/scripts, or emit source maps in dist/.

---
— Prompt by VibeFather · https://vibefather.ai/t/package-manager-cli-install-tabs · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
