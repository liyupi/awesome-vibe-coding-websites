---
name: "Code Syntax Typing Spotlight FX"
rounded: "full"
colors:
  obsidian_stage_void: "#05070D"
  carbon_editor_chassis: "#0B0F1A"
  editor_chrome_header: "#101626"
  precision_hairline_border: "#1E293B"
  electric_cyan_beam: "#38BDF8"
  luminous_indigo_pulse: "#818CF8"
  mint_signal_token: "#34D399"
  ice_white_ink: "#F8FAFC"
  muted_slate_gutter: "#64748B"
typography:
  code_lines_line_numbers_timecode: { family: "JetBrains Mono", weights: [400, 500, 600] }
  callout_title_brand_pill: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  callout_detail_studio_drawer_ui: { family: "Inter", weights: [400, 500, 600] }
spacing: "Full-viewport 100vw x 100dvh locked zero-scroll studio canvas. The dark code editor frame + spotlight callout occupy 85%+ of the viewport cleanly across 16:9 (default), 1:1, and 9:16 ratios with >= 24px desktop safe margin and >= 12px mobile safe margin. On narrow viewports (390px mobile or 9:16 aspect), the font size scales cleanly and the explanatory callout pill docks neatly below the spotlighted line block so zero characters or pills clip."
radius: "18px dark IDE card frame, 10px spotlight highlight band, 14px floating explanatory callout pill, 9999px status chips and bottom-right control pill, 16px collapsible Studio drawer."
---

# Code Syntax Typing Spotlight FX — Design System

## Overview
A pure studio-stage 60fps precision-dark code editor typing and line-spotlight motion studio where a sleek minimal IDE window types customizable syntax-highlighted code behind a glowing cursor beam, smoothly dims surrounding lines to spotlight a key code range with a luminous rim highlight and animated explanatory callout pill, plays synthesized Web Audio mechanical switch keystrokes, supports Transparent/Solid backdrop switching, exports watermark-free 60fps WebM and 2x PNG locally, and provides Web / HyperFrames / Remotion code snippets.

- Audience: Developer-tool founders, API engineers, devrel educators, and product marketers creating polished code launch clips and tutorial openers.
- Tone: Precision dark SaaS minimalism: obsidian depth, calibrated syntax color harmony, surgical hairline borders, luminous cyan-indigo rim optics, and restrained motion craft.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Stage Void** `#05070D` — Default full-viewport precision-dark studio backdrop with subtle calibrated radial ambiance
- **Carbon Editor Chassis** `#0B0F1A` — Elevated dark IDE window card surface with crisp top-edge specular hairline
- **Editor Chrome Header** `#101626` — Minimalist top tab strip housing [FILE_NAME], language chip, and live [BRAND] badge
- **Precision Hairline Border** `#1E293B` — Crisp 1px structural outlines, gutter dividers, and inactive control pill strokes
- **Electric Cyan Beam** `#38BDF8` — Primary glowing typing caret beam, spotlight focus rail, Bezier connector trace, and function syntax glow
- **Luminous Indigo Pulse** `#818CF8` — Secondary ambient stage glow behind the code card and keyword syntax accent
- **Mint Signal Token** `#34D399` — String literal syntax color and live runtime ready indicator dot
- **Ice White Ink** `#F8FAFC` — High-contrast active identifiers, callout pill title, and active line numerals
- **Muted Slate Gutter** `#64748B` — Dimmed non-spotlight lines, inactive gutter indices, and secondary control labels

## Typography
- **Code Lines, Line Numbers & Timecode** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.
- **Callout Title & Brand Pill** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Callout Detail & Studio Drawer UI** — Inter (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport 100vw x 100dvh locked zero-scroll studio canvas. The dark code editor frame + spotlight callout occupy 85%+ of the viewport cleanly across 16:9 (default), 1:1, and 9:16 ratios with >= 24px desktop safe margin and >= 12px mobile safe margin. On narrow viewports (390px mobile or 9:16 aspect), the font size scales cleanly and the explanatory callout pill docks neatly below the spotlighted line block so zero characters or pills clip.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D precision-dark UI art: calibrated micro-dot architectural grid, deep cyan-indigo dual radial glow blooms, crisp multi-layered dark glass IDE frame with top specular rim, custom procedural syntax color highlights, glowing caret beam with additive halo, animated Bezier spotlight connector, and dark glass callout pill. Zero external images and zero trademarked editor logos or OS window traffic lights.

## Shapes
- Border radius: 18px dark IDE card frame, 10px spotlight highlight band, 14px floating explanatory callout pill, 9999px status chips and bottom-right control pill, 16px collapsible Studio drawer. (token: `full`)

## Components
- Full-Viewport Code Typing Spotlight Canvas Stage (Fixed full-viewport centered stage (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 sm:p-6`). Responsive canvas scales smoothly for 16:9 (default), 1:1, and 9:16 within safe margins; on 390x844 mobile and 9:16 vertical mode, the code font scales legibly and the callout pill stacks cleanly beneath the spotlighted lines with zero clipping or horizontal overflow.)
- Corner Floating Control Pill & Collapsible Studio Drawer (Pinned `fixed bottom-4 right-4 z-30` on desktop and `fixed bottom-3 right-3 left-3 sm:left-auto z-30` on 390x844 mobile with crisp hairline borders (`#1E293B`), dark frosted surface, and zero overflow.)

## Do's and Don'ts
- Don't: Do not include any backend, external API calls, CDN fonts, CDN scripts, or external audio/image assets.
- Don't: Do not mention, imitate, or display any real code editor brands, IDE icons, cloud providers, or recognizable operating-system red/yellow/green window traffic-light dots.
- Don't: Do not display any calendar dates, years, or dated timestamps anywhere on the canvas or studio UI.
- Don't: Do not use non-deterministic Math.random() inside renderAt(t); drive cursor blink, typing cadence, specular sweep, and glow pulses deterministically from t so scrubbing and WebM capture stay frame-identical.
- Don't: Do not surround the studio stage with permanent sidebars, marketing navbars, documentation prose, or page footers.
- Don't: Do not omit the `data-vf-stage-chrome` attribute on the bottom-right corner chrome wrapper.
- Don't: Do not place the VibeFather credit directly on the open canvas stage; place [CREDIT] only inside the expanded Studio drawer footer.
- Don't: Do not ship source maps (`build.sourcemap: false`) or break relative paths (`base: './'`).
- Don't: Do not allow horizontal overflow, clipped code lines, clipped callout pills, or clipped drawers on 390x844 mobile or 1440x900 desktop.
- Don't: Do not auto-play Web Audio before a user gesture; start muted by default with an obvious unmute toggle in the floating pill.

## Motion
- Deterministic 60fps renderAt(t) timeline looping seamlessly over 8.0 seconds. Initial live playback begins at t = 2.65s (mid-to-late typing flowing straight into the dramatic line spotlight and callout reveal within 0.8s–1.4s of load so first-frame and early QA screenshots immediately showcase the complete glowing code card, active beam, spotlight focus band, and explanatory callout pill). When prefers-reduced-motion is active, render cleanly at t = 4.9s.
- Window settle (0.0s to 0.55s): dark code editor chassis glides upward 20px with spring scale (0.94 -> 1.005 -> 1.0), top-edge diagonal specular sweep, and soft ambient cyan/indigo halo blooming behind the frame.
- Syntax typing phase (0.55s to 3.25s): all 8 lines of syntax-highlighted TypeScript type smoothly character by character with deterministic rhythm pauses at punctuation and line breaks; a tall glowing [ACCENT_COLOR] vertical cursor beam with trailing phosphor fade leads the active character while active line background subtly brightens.
- Spotlight lock-in & callout reveal (3.25s to 6.95s): surrounding lines outside [SPOTLIGHT_RANGE] smoothly ease down to 26% opacity and gentle visual recession over 420ms while lines 5–7 remain 100% razor-sharp inside a luminous translucent spotlight band bordered by a 3px glowing [ACCENT_COLOR] left rail and subtle horizontal shimmer sweep. Simultaneously, a crisp glowing Bezier pointer draws from the spotlight band to an animated dark glass explanatory callout pill displaying [CALLOUT_TITLE] ('Zero-Hop Edge Verify') and [CALLOUT_SUBLINE] ('Sub-5ms cryptographic check + live fanout.') with spring scale-in.
- Loop reset (6.95s to 8.0s): callout pill and spotlight dim gently release back into neutral syntax clarity with a smooth 300ms fade reset before looping cleanly at t = 0.0s.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D precision-dark UI art: calibrated micro-dot architectural grid, deep cyan-indigo dual radial glow blooms, crisp multi-layered dark glass IDE frame with top specular rim, custom procedural syntax color highlights, glowing caret beam with additive halo, animated Bezier spotlight connector, and dark glass callout pill. Zero external images and zero trademarked editor logos or OS window traffic lights.

## Tone
Precision dark SaaS minimalism: obsidian depth, calibrated syntax color harmony, surgical hairline borders, luminous cyan-indigo rim optics, and restrained motion craft.

---
— Prompt by VibeFather · https://vibefather.ai/t/code-syntax-typing-spotlight-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
