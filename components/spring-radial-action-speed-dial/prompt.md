# Spring Radial Action Speed Dial

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform deep obsidian solid canvas (#070910) with zero permanent headers, navbars, marketing hero copy, sidebars, or footers. Presents ONE floating circular luminous '+' action speed dial ALREADY bloomed open gracefully on initial load (and toggleable open/closed with real spring snap physics!), revealing 6 radially arranged translucent glass tool buttons ('Frame', 'Vector', 'Type', 'Shader', 'Audio', 'Export') along a crisp concentric orbital guide ring, pointer-hover elastic focus scaling, a floating glass action label badge with shortcut chip, and soft gesture-gated harmonic bloom Web Audio. Audio mute, Controls popover (Spring Snappiness preset, Orbit Radius toggle, Toggle Open/Closed), and a copyable shadcn/Tailwind + React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Design engineers, creative tool builders, and product teams crafting expressive spatial menus and floating quick-action speed dials in React and Tailwind CSS.
- Goal: Present one luminous glass radial speed dial centered on a pure #070910 obsidian stage that opens immediately in its iconic 6-petal bloomed constellation, responds elastically to pointer hover and clicks with spring snap physics and harmonic bloom audio, and collapses/expands effortlessly via the central luminous orb.
- Tone: Playful luminous glass precision, responsive spring physics, sleek spatial minimalism, and tactile audio polish.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: react (MIT), react-dom (MIT), lucide-react (ISC), tailwindcss (MIT), @tailwindcss/vite (MIT), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false }.
  - Import self-hosted @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx; zero external CDN links.
  - Structure into clean modular files: src/content.ts, src/types/dial.ts, src/lib/harmonicAudio.ts, src/lib/exportTsx.ts, src/hooks/useReducedMotion.ts, src/components/RadialSpeedDial.tsx, src/components/StageCornerChrome.tsx, src/components/ControlsPopover.tsx, src/components/CodeDrawer.tsx, src/App.tsx, src/main.tsx, and src/index.css.
  - CRITICAL: Pin the outer bottom-right floating corner chrome container (holding the Mute toggle, Controls trigger/popover, and Code drawer trigger/slide-over) at fixed bottom-4 right-4 (16px inset) and ALWAYS put the exact HTML attribute data-vf-stage-chrome on that outer fixed wrapper so thumbnails and hover videos cleanly hide corner chrome while keeping it 100% interactive in the live demo.
  - Keep the outer 100dvh studio backdrop strictly pure uniform solid #070910 with zero viewport-wide radial gradients, background grids touching edges, or vignette borders! Keep all luminous aura glows tightly bounded inside the centered radial component assembly (<= 440px diameter).
  - CRITICAL DEFAULT STATE: Initialize the radial speed dial ALREADY BLOOMED OPEN (isOpen = true) on initial load so visitors immediately see the full luminous 6-petal glass constellation around the concentric ring! Clicking the central circular trigger orb smoothly collapses all 6 petals to the center with spring snap physics (rotating the center icon smoothly between '+' when collapsed and '×' when bloomed), and clicking again blooms them right back open.
  - Define the 6 radial tool buttons in src/content.ts at exact 60-degree intervals starting from top (-90 deg) clockwise: (1) 'Frame' (shortcut 'F', accent #38BDF8 sky cyan, hint 'Responsive artboard layout'), (2) 'Vector' (shortcut 'V', accent #A78BFA luminous violet, hint 'Precision Bezier paths'), (3) 'Type' (shortcut 'T', accent #FBBF24 warm amber, hint 'Optical display typography'), (4) 'Shader' (shortcut 'S', accent #FB7185 coral rose, hint 'Procedural GLSL surface'), (5) 'Audio' (shortcut 'A', accent #34D399 mint emerald, hint 'Synthesized tactile chime'), and (6) 'Export' (shortcut 'E', accent #60A5FA electric cobalt, hint 'Clean production bundle'). Default active tool is '[DEFAULT_TOOL]' ('Frame').
  - Render a precision inline SVG concentric guide ring centered behind the 6 petals (main dashed/hairline orbital circle at the exact petal radius, 12 delicate degree tick marks, subtle inner halo ring, and a smooth animated SVG arc highlight that rotates/orients toward the currently hovered or active petal with that tool's luminous accent tint).
  - Engineer elastic pointer-hover focus scaling on the 6 translucent glass tool buttons: each 56px–60px circular frosted glass petal (bg-[#121827]/85 backdrop-blur-xl border border-white/15 inner specular highlight) springs smoothly to scale(1.18) and shifts +8px radially outward on hover/focus with its colored luminous border glow, while non-hovered neighbor petals subtly yield to scale(0.95) for genuine physical hierarchy.
  - Position a sleek floating frosted-glass action label badge directly above the radial wheel (inside the centered compact assembly, ~36px–40px tall pill) showing the currently hovered (or selected) tool's colored dot, crisp name (e.g. 'Frame'), short studio action hint ('Responsive artboard layout'), and monospace shortcut badge ('F'), smoothly crossfading whenever the user hovers or clicks another tool, or displaying 'Click + to bloom radial tools' when collapsed.
  - Support full keyboard accessibility: clicking or pressing Space/Enter on the central '+' orb toggles bloom/collapse; pressing Escape collapses; keys F, V, T, S, A, E (or Arrow keys) focus/select tools directly.
  - Build src/lib/harmonicAudio.ts using pure Web Audio API (zero external audio files, strictly gesture-gated on first user interaction): synthesize gentle luminous harmonic tones — ascending glass pentatonic bloom arpeggio (C5-E5-G5-B5) on open, soft descending filtered sine swell on collapse, delicate tool-pitched harmonic glass ticks (pentatonic scale across the 6 petals) on hover, and a warm crystalline confirm chime on tool click.
  - Keep RadialSpeedDial.tsx cleanly decoupled from StageCornerChrome so the Code drawer exports a copy-ready standalone shadcn/Tailwind + React TypeScript component snippet.

## Variables
- [BRAND] — Fictional Creative Tool Brand (default: "LumaCanvas"). Invented creative software name used in the document title and exported TSX header.
- [STUDIO_MODE] — Compact Radial Hub Eyebrow (default: "STUDIO DIAL"). Short uppercase micro-label shown in the floating badge when idle.
- [DEFAULT_TOOL] — Default Active Radial Tool (default: "Frame"). Initial highlighted tool from the 6 radial options (Frame, Vector, Type, Shader, Audio, Export).
- [PRIMARY_ACCENT] — Central Trigger Orb Glow Name (default: "Luminous Sky"). Descriptive label for the central circular '+' button's luminous halo.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/spring-radial-action-speed-dial in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/spring-radial-action-speed-dial?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/spring-radial-action-speed-dial · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
