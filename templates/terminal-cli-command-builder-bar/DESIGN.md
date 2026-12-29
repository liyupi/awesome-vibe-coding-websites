---
name: "Terminal CLI Command Builder Bar"
rounded: "full"
colors:
  deep_terminal_charcoal: "#080B11"
  console_surface_slate: "#0E131D"
  recessed_shell_well: "#090D14"
  technical_hairline_border: "#1E2738"
  terminal_frost_white: "#F8FAFC"
  shell_muted_slate: "#8B98AE"
  runner_sky_cyan: "#38BDF8"
  tailwind_teal_spark: "#2DD4BF"
  strict_iris_violet: "#A78BFA"
  copy_success_emerald: "#10B981"
typography:
  card_status_headers_dry_run_badge_controls_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  segmented_package_manager_tabs_copy_label_stage_chrome: { family: "Inter", weights: [400, 500, 600] }
  live_cli_command_line_flag_chips_dry_run_terminal_lines_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-viewport 100dvh centered flexbox studio stage positioning ONE sleek developer CLI command builder card dead-center on uniform #080B11 with generous deep terminal charcoal breathing room on all four sides. At 1440x900 desktop, the centered card uses authentic reusable developer-docs width: max-w-[660px] w-full, structured cleanly into four crisp horizontal bands — 52px package manager header bar, 72px live syntax-highlighted command line + Copy button well, 54px interactive CLI flag chips bar, and ~122px recessed live dry-run preview strip (total resting height ~320px) so the component commands crisp focus and frames cleanly under smart camera. At 390x844 mobile, the card fits cleanly inside calc(100vw - 24px), the command viewport scrolls horizontally internally without wrapping awkwardly, the 4 option chips wrap smoothly in a clean 2x2 or flex-wrap row, and outer horizontal overflow remains strictly 0px. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4)."
radius: "18px main CLI builder card container, 12px recessed command line viewport and dry-run output well, 10px segmented package manager track and Copy button, 9999px interactive CLI flag chips, status dots, and bottom-right corner chrome pill, 16px Controls popover, 14px left radius on Code drawer."
---

# Terminal CLI Command Builder Bar — Design System

## Overview
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform deep terminal charcoal solid canvas (#080B11) with zero permanent headers, navbars, marketing paragraphs, sidebars, or footers. Presents a razor-sharp developer CLI installer and flag composer bar featuring: (1) a compact top header bar with a 4-option segmented package manager switcher ('pnpm', 'npm', 'bun', 'yarn') featuring a gliding active background pill that updates the runner prefix live (pnpm dlx / npx / bunx / yarn dlx), plus a subtle live flag counter badge; (2) a recessed dark-terminal live syntax-highlighted command line viewport rendering the full composed command (e.g. 'pnpm dlx [CLI_PKG]@latest [CLI_VERB] [APP_DIR] --ts --tailwind') with color-coded tokens, smooth character/token highlight flash animations on every change, and a high-contrast 1-click Copy button that triggers an animated checkmark burst with SVG micro-spark ticks and a 'Copied' confirmation badge; (3) four toggleable interactive CLI option chips ('--ts', '--tailwind', '--strict', '--edge') with '--ts' and '--tailwind' pre-active on load so the resting state looks rich and authentic, updating the command and manifest immediately on click; (4) an integrated recessed live dry-run preview strip inside the card bottom displaying live computed scaffold telemetry (active module list, estimated install speed tailored to pnpm/npm/bun/yarn, target runtime badge) plus a clickable 'Dry Run' micro-button that animates 3 crisp terminal output lines with zero dates/years; and (5) subtle gesture-gated Web Audio terminal chirp and tactile key-click synthesis, with Mute, Controls popover, and copyable shadcn/Tailwind React TypeScript Code drawer folded inside a bottom-right corner pill tagged with data-vf-stage-chrome.

- Audience: Developer-tools founders, open-source maintainers, documentation engineers, and frontend designers building high-conversion CLI quickstart widgets.
- Tone: Razor-sharp dark terminal engineering craft — crisp tabular geometry, high-contrast syntax tokens, snappy tactile detents, and zero clutter.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Deep Terminal Charcoal** `#080B11` — Full-bleed 100dvh uniform solid studio backdrop canvas with zero gradients or grid patterns
- **Console Surface Slate** `#0E131D` — Primary centered CLI command builder card container with hairline top sheen
- **Recessed Shell Well** `#090D14` — Live command input viewport, segmented switcher track, and dry-run terminal strip bed
- **Technical Hairline Border** `#1E2738` — Crisp 1px card outline, section dividers, inactive chip border, and chrome pill edge
- **Terminal Frost White** `#F8FAFC` — Package identifier token, active package manager label, and Copy button text
- **Shell Muted Slate** `#8B98AE` — Inactive package manager labels, prompt glyph, helper counts, and secondary dry-run text
- **Runner Sky Cyan** `#38BDF8` — Package runner prefix (pnpm dlx / npx / bunx / yarn dlx), --ts active chip, and focus ring
- **Tailwind Teal Spark** `#2DD4BF` — --tailwind active chip accent and live command highlight shimmer
- **Strict Iris Violet** `#A78BFA` — --strict active chip accent and dry-run type-check tag
- **Copy Success Emerald** `#10B981` — Animated Copy check burst, --edge active chip, and dry-run ready status indicator

## Typography
- **Card status headers, Dry Run badge & Controls titles** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Segmented package manager tabs, Copy label & stage chrome** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Live CLI command line, flag chips, dry-run terminal lines & TSX code** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport 100dvh centered flexbox studio stage positioning ONE sleek developer CLI command builder card dead-center on uniform #080B11 with generous deep terminal charcoal breathing room on all four sides. At 1440x900 desktop, the centered card uses authentic reusable developer-docs width: max-w-[660px] w-full, structured cleanly into four crisp horizontal bands — 52px package manager header bar, 72px live syntax-highlighted command line + Copy button well, 54px interactive CLI flag chips bar, and ~122px recessed live dry-run preview strip (total resting height ~320px) so the component commands crisp focus and frames cleanly under smart camera. At 390x844 mobile, the card fits cleanly inside calc(100vw - 24px), the command viewport scrolls horizontally internally without wrapping awkwardly, the 4 option chips wrap smoothly in a clean 2x2 or flex-wrap row, and outer horizontal overflow remains strictly 0px. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% precision code-rendered dark terminal interface geometry, custom tokenized command syntax highlighting, animated inline SVG copy spark burst, and Lucide vector icons (zero photographs, zero third-party logos, zero external network assets).

## Shapes
- Border radius: 18px main CLI builder card container, 12px recessed command line viewport and dry-run output well, 10px segmented package manager track and Copy button, 9999px interactive CLI flag chips, status dots, and bottom-right corner chrome pill, 16px Controls popover, 14px left radius on Code drawer. (token: `full`)

## Components
- Pure Terminal Charcoal Studio Stage (min-h-[100dvh] w-full bg-[#080B11] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.)
- Package Manager Switcher & Command Bar Header (Card wrapper: w-full max-w-[660px] rounded-[18px] border border-[#1E2738] bg-[#0E131D] shadow-[0_28px_68px_-20px_rgba(0,0,0,0.88),inset_0_1px_0_rgba(255,255,255,0.05)] overflow-hidden. Header row: flex flex-wrap items-center justify-between gap-2 px-4 py-3 border-b border-[#1E2738].)
- Live Syntax-Highlighted Command Line & Copy Burst (Px-4 pt-4 pb-3; inner well flex items-center justify-between gap-3 rounded-[12px] border border-[#1E2738] bg-[#090D14] pl-4 pr-2.5 py-2.5; command line container uses flex-1 min-w-0 overflow-x-auto whitespace-nowrap font-mono text-[13px] sm:text-[14px].)
- Toggleable Interactive CLI Option Chips (Px-4 pb-4 flex flex-wrap items-center justify-between gap-2; chips sit in flex flex-wrap items-center gap-2.)
- Live Dry-Run Preview Strip (Border-t border-[#1E2738] bg-[#090D14] px-4 py-3.5 font-mono text-[12px] leading-[1.6].)
- Corner Stage Chrome Pill (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome and pins fixed bottom-4 right-4 z-30.)

## Do's and Don'ts
- Don't: Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at 16px inset via bottom-4 right-4).
- Don't: Do NOT render any permanent top navbar, page heading, marketing paragraph, sidebar, open toolbar, or page footer anywhere on the studio stage.
- Don't: Do NOT add background gradients, spotlights, grid patterns, or ambient radial glows across the default #080B11 deep terminal charcoal studio canvas; keep the outer studio backdrop strictly uniform pure solid #080B11.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Don't: Do NOT include any calendar years or date strings anywhere in the CLI command, dry-run preview lines, or exported code comments.
- Don't: Do NOT use real framework, cloud host, or SaaS trademarks in the fictional CLI package slug or dry-run output (only standard package managers pnpm, npm, bun, yarn).
- Don't: Do NOT include external CDN URLs, Google Fonts links, third-party script URLs, or external audio files anywhere in HTML, CSS, JS, or inside the Code drawer's exported TSX string.
- Don't: Do NOT initialize or play Web Audio before the first direct user pointer or keyboard gesture.
- Don't: Do NOT allow horizontal overflow at 390x844 mobile or 1440x900 desktop, and never gate initial visibility behind scroll or IntersectionObserver opacity-0.

## Motion
- Gliding segmented manager switch: switching pnpm / npm / bun / yarn glides the active indicator pill over 200ms cubic-bezier(0.22, 1, 0.36, 1) and flashes the updated runner prefix token.
- Token highlight flash on flag toggle: clicking --ts, --tailwind, --strict, or --edge smoothly pops the flag token into or out of the live command string with a subtle 280ms luminous underline sweep.
- Copy checkmark burst: clicking Copy morphs the icon to a crisp emerald checkmark with an 8-ray animated SVG spark burst over 420ms and smooth 'Copied' pill state.
- Interactive Dry Run stream: clicking 'Dry Run' sequentially reveals 3 realistic scaffold preview lines over ~950ms with a subtle pulsing emerald terminal indicator.
- Gesture-gated Web Audio terminal chirp: soft tactile switch ticks on manager/flag clicks and a crisp dual-tone chime on Copy, obeying mute and prefers-reduced-motion.

## Imagery
100% precision code-rendered dark terminal interface geometry, custom tokenized command syntax highlighting, animated inline SVG copy spark burst, and Lucide vector icons (zero photographs, zero third-party logos, zero external network assets).

## Tone
Razor-sharp dark terminal engineering craft — crisp tabular geometry, high-contrast syntax tokens, snappy tactile detents, and zero clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/terminal-cli-command-builder-bar · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
