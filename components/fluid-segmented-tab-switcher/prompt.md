# Fluid Segmented Tab Switcher

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure-stage minimalist atomic UI component studio showcasing one generously scaled (~60% viewport width on desktop) sculptural floating liquid-pill segmented tab switcher for [BRAND] dead-center on a pure deep pitch obsidian (#040507) 100dvh canvas: velocity-aware spring overshoot sliding highlight capsule with directional liquid stretch, optical specular top rim refraction, smooth icon-and-label morphing across four workspace views (Canvas, Motion, Tokens, Ship), a compact synchronized micro-status pill nestled right inside the floating unit, gesture-gated Web Audio tactile click acoustics, and one compact collapsed bottom-right floating pill opening unified Controls (4 finishes, live spring sliders, SFX toggle) and a 1-click Copy TSX drawer.

- Audience: [AUDIENCE] crafting high-precision dark and light workspace toolbars, view switchers, and tactile segmented controls in React 19 and Tailwind CSS 4.
- Goal: Deliver an unmistakably museum-grade pure pitch obsidian stage on load with zero navbars, open docks, or footers, letting visitors click, scrub, or arrow-key across Canvas, Motion, Tokens, and Ship to experience real velocity-based spring stretch, specular rim tracking, live inline status sync, and mechanical click acoustics before copying self-contained TSX in one click.
- Tone: Machined, nocturnal, optical-glass crisp, and physically damped — like an anodized aluminum and sapphire rotary control floating in dark studio air.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', @tailwindcss/vite plugin, and build.sourcemap: false so static builds deploy cleanly with relative asset paths and zero source maps.
  - Import self-hosted @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx; never add external CDN font links to index.html.
  - Organize the application into 17 clean modular TypeScript and CSS files: src/content.ts, src/types/switcher.ts, src/lib/finishes.ts, src/lib/springEngine.ts, src/lib/soundEngine.ts, src/lib/codeHighlight.ts, src/lib/exportTsx.ts, src/hooks/useReducedMotion.ts, src/hooks/useSpringCapsule.ts, src/hooks/useRimTracker.ts, src/components/OpticalRimBezel.tsx, src/components/MicroStatusPill.tsx, src/components/FluidSegmentedTabs.tsx, src/components/FloatingCornerPill.tsx, src/components/ControlsPopover.tsx, src/components/CodeDrawer.tsx, src/App.tsx, src/main.tsx, and src/index.css.
  - Keep src/components/FluidSegmentedTabs.tsx (together with its pure sub-units OpticalRimBezel.tsx and MicroStatusPill.tsx, and cleanly consolidated inside exportTsx.ts) 100% isolated from demo chrome (FloatingCornerPill, ControlsPopover, CodeDrawer) so developers can copy/paste the standalone TSX module directly into any React 19 + Tailwind CSS 4 codebase.
  - Bind all four studio finishes (pitch-obsidian, titanium-graphite, indigo-void, studio-porcelain) to CSS custom properties on a single root [data-finish] attribute in src/index.css so canvas background, recessed track well, liquid capsule glass gradient, specular rim luminance, primary ink, and mode accents synchronize atomically with zero duplicate theme controls.
  - Run a real-time requestAnimationFrame second-order spring solver inside useSpringCapsule.ts that measures each tab button's DOMRect (via ResizeObserver + layout ref), animates capsule translateX and width smoothly, computes directional horizontal velocity to apply liquid stretch/squish (scaleX up to 1.14, scaleY down to 0.92 calibrated by the Overshoot Stretch slider), and updates DOM transforms directly at 60fps without React re-render churn.
  - Track pointer hover coordinates across the switcher bezel inside useRimTracker.ts to steer a radial specular hairline top rim (--rim-x) while softly blending with the active capsule's live position so the top glass edge catches light organically on both mouse hover and keyboard navigation.
  - Add @media (hover: none), (pointer: coarse) rules in src/index.css to hide all keyboard shortcut keycap hints (.kbd-hint) on touchscreens, plus full @media (prefers-reduced-motion: reduce) fallbacks that replace spring overshoot and liquid stretch with crisp 130ms glides.
  - Keep all workspace tab metadata, synchronized micro-status telemetry strings, and default variable values centralized in src/content.ts so swapping variables updates both the live component and the exported Copy TSX source seamlessly.

## Variables
- [BRAND] — Studio / Tool Brand Name (default: "Nocturne Craft"). Invented product or workspace brand referenced in the page title and exported TSX header comments.
- [CANVAS_STATUS] — Canvas Mode Micro-Status (default: "60 fps · 4 artboards"). Compact tabular telemetry string shown in the inline micro-status pill when Canvas is active.
- [MOTION_STATUS] — Motion Mode Micro-Status (default: "Spring 320 / 24"). Compact tabular telemetry string shown in the inline micro-status pill when Motion is active.
- [TOKENS_STATUS] — Tokens Mode Micro-Status (default: "48 tokens synced"). Compact tabular telemetry string shown in the inline micro-status pill when Tokens is active.
- [SHIP_STATUS] — Ship Mode Micro-Status (default: "Ready · dist clean"). Compact tabular telemetry string shown in the inline micro-status pill when Ship is active.
- [AUDIENCE] — Target Builder Audience (default: "Frontend engineers and design systems teams"). Describes the intended developer audience in the brief and component notes.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/fluid-segmented-tab-switcher in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Pure Pitch Obsidian `#040507` — Default full-bleed 100dvh pitch-black studio canvas with zero visual noise
- Recessed Track Well `#0B0E14` — Deep machined interior channel of the floating liquid-pill chassis with inner top shadow depth
- Liquid Capsule Glass `#1A202C` — Elevated sliding active highlight capsule base layered with translucent mercury-glass sheen and crisp top edge catch
- Optical Specular White `#F8FAFC` — Active tab label ink, crisp specular rim highlight peak, and primary drawer headings (>18:1 contrast on #040507)
- Recessed Platinum Ink `#8B95A7` — Inactive tab labels, secondary popover metadata, and monospace readout captions (>5.8:1 WCAG AA contrast)
- Canvas Cyan Accent `#38BDF8` — Mode-specific optical rim refraction tint and pulsing micro-status dot for the Canvas view
- Motion Violet Accent `#A78BFA` — Mode-specific optical rim refraction tint and pulsing micro-status dot for the Motion view
- Tokens Amber Accent `#FBBF24` — Mode-specific optical rim refraction tint and pulsing micro-status dot for the Tokens view
- Ship Emerald Accent `#34D399` — Mode-specific optical rim refraction tint and pulsing micro-status dot for the Ship view
- Titanium Graphite Finish `#0D1117` — Alternate brushed dark graphite studio canvas paired with #161C26 track and crisp cool silver specular rim
- Deep Indigo Void Finish `#070916` — Alternate twilight obsidian studio canvas paired with #11152B track and #818CF8 cobalt-violet optical rim
- Studio Porcelain Finish `#F7F8FA` — Alternate daylight high-contrast studio finish paired with #E8ECF2 recessed track, #FFFFFF elevated pill capsule, and #0F172A deep ink

### Typography
- Tab Labels & Drawer Titles: Space Grotesk (OFL), weights 500/600/700
- Controls & Descriptions: Inter (OFL), weights 400/500/600
- Micro-Status Telemetry & TSX Code: JetBrains Mono (OFL), weights 400/500

### Layout & motion
- Spacing: Full-bleed 100dvh single-stage composition centering one sculptural floating liquid-pill unit at ~60% viewport width on 1440×900 desktop (width clamp(660px, 60vw, 880px), chassis height 80px with 8px inner track padding so the active capsule sits 64px tall); adapts gracefully on 390×844 mobile into a full-bleed floating rounded-[28px] unit (width calc(100vw - 24px)) housing the 4-tab pill track directly above an integrated 38px synchronized micro-status bar inside the same continuous obsidian glass shell with 0px horizontal overflow; 20px inset corner clearance for the bottom-right floating pill.
- Radius: Full pill capsules (9999px) for the desktop chassis, sliding liquid highlight capsule, inline micro-status pill, and bottom-right floating corner pill; 28px continuous shell radius on compact mobile (<640px); 22px for the floating Controls popover; 16px left radius for the slide-over Code drawer.
- Motion: Velocity-aware spring overshoot capsule: real-time Hooke's-law spring solver (default stiffness 320, damping 24, mass 1) drives sliding capsule translateX and width; peak horizontal travel velocity dynamically elongates scaleX (up to 1.14x) and subtly compresses scaleY (down to 0.92x) for fluid mercury-pill momentum before settling with a crisp elastic overshoot detent.
- Motion: Optical specular top rim refraction: a 1px luminous hairline gradient along the upper outer shell and inner capsule top edge dynamically tracks the active capsule center and blends with pointer X position at 60fps via CSS custom properties (--rim-x, --capsule-x), subtly tinted by the active tab's accent color.
- Motion: Synchronized icon + label morphing: selecting a tab triggers a crisp 220ms spring micro-pop and stroke-emphasis morph on its Lucide glyph (Layers for Canvas, Sparkles/Activity for Motion, Sliders/SwatchBook for Tokens, Rocket/Send for Ship), smoothly intensifies label luminance and optical weight, and softly scales down inactive icons to 0.94.
- Motion: Inline micro-status vertical cross-roll: changing tabs smoothly rolls the integrated micro-status readout vertically (10px translateY + opacity crossfade in 180ms) while shifting the pulsing status dot and subtle outer ambient bloom underneath the chassis to match the active mode color.
- Motion: Gesture-gated tactile click SFX: Web Audio API synthesizes a dual-stage optical detent click (filtered micro-transient burst + subtle pitch-stepped harmonic body rising softly across tabs 1→4) strictly initialized on first user interaction, with instant mute toggle in Controls.
- Motion: Reduced-motion compliance: under prefers-reduced-motion: reduce, velocity stretch, spring overshoot, and ambient pulse loops deactivate cleanly in favor of crisp 120ms direct state transitions.
- Imagery: 100% code-crafted optical dark-glass geometry, layered CSS specular gradients, recessed bezel shadows, and crisp Lucide vector glyphs — zero photographs, zero raster images, and zero external URLs.

## Pages & Sections
### [BRAND] — Fluid Segmented Tab Switcher (`index.html`)
1. **Pure Pitch Obsidian Canvas & Sculptural Floating Liquid-Pill Switcher** — A pure full-bleed 100dvh pitch obsidian (#040507) studio canvas free of any top navbar, permanent open control panels, open code bar, footer, or VibeFather credit string. Centered dead-center at generous hero scale (~60% viewport width on desktop) sits the single sculptural floating liquid-pill segmented tab switcher unit. Its outer machined glass chassis wraps four interactive tab triggers—Canvas (Layers icon), Motion (Activity icon), Tokens (Component icon), and Ship (Send icon)—sliding beneath a velocity-responsive mercury-glass highlight capsule with luminous optical top rim refraction. Each tab trigger supports full WAI-ARIA tablist semantics, pointer click, horizontal pointer drag-scrubbing across tabs, and ArrowLeft / ArrowRight / Home / End / number keys 1–4 (subtle keycap index hints hidden automatically on touch devices via .kbd-hint).
   Layout: Full-bleed 100dvh flexbox stage centering the floating unit horizontally and vertically with abundant pitch-black negative space around it. On desktop (>=768px), the continuous rounded-full unit spans clamp(660px, 60vw, 880px) at 80px height, combining the 4 equal-rhythm segmented tabs on the left (~70% width) with a subtle 1px vertical optical hairline divider and the synchronized micro-status pill nestled seamlessly on the right (~30% width). On mobile (390×844), the continuous rounded-[28px] floating shell fits calc(100vw - 24px) with a crisp 4-tab rounded-full track on top (compact icon + concise label, 44px+ hit height, zero wrapping or clipping) and the integrated synchronized micro-status pill cleanly centered inside the lower half of the same floating chassis, maintaining 0px horizontal overflow.
   Motion: Visible at full opacity immediately on load with Canvas selected by default. Switching tabs launches the Hooke's-law spring capsule with velocity-driven liquid stretch and overshoot, morphs icon scale and luminance, sweeps the top optical rim hotspot smoothly, subtly shifts the soft under-chassis floor reflection tint, and fires a pitch-stepped Web Audio tactile click after first user gesture.
2. **Synchronized Inline Micro-Status Pill** — Built directly inside the right side of the floating liquid-pill unit (not a separate navbar or detached panel) is a sleek recessed micro-status pill synchronized instantaneously with the active view: Canvas displays a pulsing #38BDF8 dot + [CANVAS_STATUS]; Motion displays a pulsing #A78BFA dot + [MOTION_STATUS]; Tokens displays a pulsing #FBBF24 dot + [TOKENS_STATUS]; Ship displays a pulsing #34D399 dot + [SHIP_STATUS]. Clicking the micro-status pill triggers a satisfying micro-verification pulse (briefly confirming 'Synced ✓' with a soft harmonic tick) so even the telemetry capsule feels tactile and alive.
   Layout: Inline recessed pill inside the continuous floating switcher chassis (h-[46px] px-4 rounded-full on desktop; h-[36px] w-full justify-between px-3.5 rounded-full inside the mobile shell footer strip) using tabular JetBrains Mono numerals so width never jitters during transitions.
   Motion: 180ms vertical slip-and-fade text swap synchronized with the sliding capsule launch, accompanied by a gentle 2.2s breathing glow on the active mode indicator dot.
3. **Bottom-Right Collapsed Floating Pill** — Anchored unobtrusively in the bottom-right corner on initial load is ONE sleek translucent dark-glass capsule pill (height 38px, strictly <= 40px) containing exactly two crisp actions divided by a 1px hairline rule: 'Controls' (SlidersHorizontal icon) and 'Code' (Code2 icon). Collapsed by default on load so the pitch obsidian canvas stays 98%+ uninterrupted.
   Layout: Fixed bottom-5 right-5 z-30 inline-flex h-[38px] items-center rounded-full border border-white/12 bg-[#0D1117]/75 backdrop-blur-xl shadow-[0_10px_32px_rgba(0,0,0,0.55)] adapting smoothly when switched to Studio Porcelain finish.
   Motion: 160ms optical rim brighten on hover and crisp 0.97 press detent; reflects active state cleanly when either Controls or Code is open.
4. **Floating Controls Glass Popover** — Clicking 'Controls' opens a sleek translucent frosted-glass popover directly above the bottom-right pill (collapsed by default on initial load). Contains: (1) ONE unified Finish switcher with 4 swatch chips (Pitch Obsidian #040507, Titanium Graphite #0D1117, Deep Indigo Void #070916, Studio Porcelain #F7F8FA — zero duplicate theme toggles anywhere else); (2) 3 live physics sliders with tabular monospace readouts: Spring Stiffness (160–520, default 320), Spring Damping (14–40, default 24), and Overshoot Stretch (0.0x–1.8x, default 1.0x); (3) Gesture-gated Web Audio Click SFX toggle (On/Off with Volume2/VolumeX icon); and (4) a crisp Reset Defaults button.
   Layout: Fixed bottom-[68px] right-5 z-40 w-[312px] max-w-[calc(100vw-24px)] rounded-[22px] p-4 border backdrop-blur-2xl shadow-[0_24px_64px_rgba(0,0,0,0.65)]. Dismisses cleanly on Escape or clicking outside.
   Motion: 180ms spring pop-in anchored to bottom-right origin; adjusting any slider immediately tunes the live Hooke's-law spring integrator and optionally fires a soft micro-tick preview.
5. **Copy TSX Slide-Over Code Drawer** — Clicking 'Code' opens a sleek slide-over drawer presenting the complete, self-contained, zero-CDN React 19 + Tailwind CSS 4 TSX implementation of the isolated FluidSegmentedTabs component (dynamically embedding the user's current spring stiffness, damping, stretch multiplier, finish palette tokens, and [BRAND] micro-status entries). Includes a 1-click 'Copy TSX' button with instant 'Copied TSX ✓' confirmation, a 'Standalone TSX · Zero CDN' badge, and lightweight local TypeScript syntax highlighting.
   Layout: Fixed right-0 top-0 bottom-0 z-50 w-full max-w-[540px] flex flex-col border-l backdrop-blur-2xl over a subtle translucent backdrop scrim; header bar shows 'FluidSegmentedTabs.tsx', 1-click Copy TSX button, and Close button above a cleanly scrollable monospace code viewport.
   Motion: Smooth 240ms slide-in from the right edge paired with 180ms scrim opacity fade; Escape or scrim click dismisses cleanly.

## Assets
- icon: lucide-react (ISC license) installed locally via npm for workspace tab glyphs (Layers, Activity, Component, Send) and compact floating studio triggers (SlidersHorizontal, Code2, Copy, Check, X, Volume2, VolumeX, RotateCcw).
- font: Self-hosted via @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), and @fontsource/jetbrains-mono (OFL-1.1) imported in src/main.tsx; zero CDN font links.

## Don'ts
- Do NOT render any full-width top navbar, studio header, permanent open multi-row control/preset panel, permanent open code bar, or footer anywhere on the live stage.
- Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage atomic component.
- Do NOT add duplicate theme or dark/light toggles — keep ONLY the single unified 4-finish switcher inside the collapsed Controls popover.
- Do NOT use real brand names, trademarks, proprietary app icons, commercial hardware silhouettes, or any calendar dates or copyright years anywhere in the UI or data.
- Do NOT load any external CDN stylesheets, scripts, analytics, audio files, or remote fonts; self-host every font via Fontsource and bundle locally with Vite base: './' and build.sourcemap: false.
- Do NOT use real external URLs on interactive elements; use native button elements for tabs and controls, and href='#' only if an anchor element is ever needed.
- Do NOT initialize or trigger Web Audio before the first user pointer or keyboard gesture, and never ship external .mp3 or .wav files.
- Do NOT show keyboard shortcut hints on touch devices — hide .kbd-hint with @media (hover: none), (pointer: coarse).
- Do NOT allow any horizontal overflow at 390×844 mobile or 1440×900 desktop, and never hide the floating tab switcher behind scroll or IntersectionObserver opacity-0 gating.
- Do NOT import demo chrome (FloatingCornerPill, ControlsPopover, CodeDrawer) inside the standalone FluidSegmentedTabs component or exported Copy TSX module.
- Do NOT include any backend code, API calls, source maps, or restricted third-party UI kit code.

---
— Prompt by VibeFather · https://vibefather.ai/t/fluid-segmented-tab-switcher · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
