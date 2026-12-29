---
name: "Resizable Split Code Preview Pane"
rounded: "full"
colors:
  alabaster_porcelain: "#F8FAFC"
  pure_architectural_white: "#FFFFFF"
  preview_stage_tint: "#F1F5F9"
  hairline_architectural_slate: "#E2E8F0"
  terminal_ink_surface: "#0F172A"
  deep_ink_primary: "#0F172A"
  porcelain_slate_muted: "#64748B"
  token_accent_indigo: "#4F46E5"
  token_accent_emerald: "#059669"
  token_accent_coral: "#E11D48"
typography:
  toolbar_title_preview_mini_card_heading_controls_titles: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  ratio_pills_preview_card_copy_copy_css_stage_chrome: { family: "Inter", weights: [400, 500, 600] }
  interactive_css_token_code_live_ratio_percentage_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-viewport 100dvh centered flexbox studio stage positioning ONE sleek porcelain-and-ink dual-pane split code preview workbench dead-center on uniform #F8FAFC with generous alabaster gallery breathing room on all four sides. At 1440x900 desktop, the centered workbench spans max-w-[780px] w-full with a compact 50px toolbar and a 388px tall horizontal split body (total height ~440px), giving both the left interactive CSS token pane and the right live mini-card preview generous legibility at 35/65, 50/50, and 65/35 ratios while keeping total footprint well below 75% for crisp smart-camera framing. At 390x844 mobile, the workbench fits cleanly inside calc(100vw - 24px), gracefully stacking the interactive CSS token pane above the live preview pane with zero horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4)."
radius: "20px main split workbench container, 14px live preview inner backdrop card (dynamically controlled 8px / 16px / 24px on the rendered mini UI card via --radius), 10px ratio pill group and code token chips, 9999px magnetic snap dots, drag handle pill, and bottom-right corner chrome capsule, 16px Controls popover, 14px left radius on Code drawer."
---

# Resizable Split Code Preview Pane — Design System

## Overview
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform crisp alabaster porcelain solid canvas (#F8FAFC) with zero permanent headers, navbars, marketing copy, sidebars, or footers. Displays a sleek minimal-terminal bento dual-pane code-and-preview workbench card featuring: (1) a crisp top toolbar carrying the token filename ([TOKEN_FILE]), three clickable quick split-ratio pills ('35/65', '50/50', '65/35' with '50/50' active by default), a live split ratio indicator, and a 1-click 'Copy CSS' button; (2) an interactive left CSS token editor pane (#0F172A deep ink terminal contrast inside the crisp porcelain frame) displaying clean line-numbered CSS custom properties (--accent, --radius, --blur, --ring-opacity) where every token value is a clickable interactive pill/swatch directly inside the code lines: clicking --accent switches live between Indigo (#4F46E5), Emerald (#059669), Coral (#E11D48), and Amber (#D97706); clicking --radius switches between 8px, 16px, and 24px; and clicking --blur switches between 0px, 12px, and 24px, plus inline interactive swatch/value selectors right beneath the code lines so both clicking the inline code value and clicking the mini token chips work effortlessly; (3) a tactile draggable vertical resize handle (pointer-capture drag + keyboard ArrowLeft/ArrowRight support) featuring three subtle magnetic snap dots (35%, 50%, 65%) and a crisp floating ratio pill during drag; (4) a bright alabaster right live preview pane displaying a subtle layered geometric dot/ribbon backdrop behind a translucent mini UI component card ([PREVIEW_CARD_TITLE], [PREVIEW_METRIC], live accent CTA button, and accent status badge) that updates immediately with smooth transitions whenever any CSS token changes; and (5) subtle gesture-gated Web Audio magnetic snap detents and token toggle ticks, with Mute, Controls popover, and copyable shadcn/Tailwind React TypeScript Code drawer folded inside a bottom-right corner pill tagged with data-vf-stage-chrome.

- Audience: Design-system engineers, frontend component library authors, technical documentation writers, and SaaS product designers showcasing interactive code + preview sandboxes.
- Tone: Architectural porcelain clarity meets crisp dark-ink code precision — tactile, uncluttered, instantly legible, and satisfyingly responsive.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Alabaster Porcelain** `#F8FAFC` — Full-bleed 100dvh uniform pure solid studio backdrop canvas with zero gradients or grid patterns
- **Pure Architectural White** `#FFFFFF` — Primary centered split-pane workbench shell, top toolbar, and live preview mini card surface
- **Preview Stage Tint** `#F1F5F9` — Right live preview pane canvas bed and quick ratio pill track
- **Hairline Architectural Slate** `#E2E8F0` — Crisp 1px workbench frame border, resize track divider, and corner chrome border
- **Terminal Ink Surface** `#0F172A` — Left interactive CSS token code editor pane background creating sharp minimal-terminal contrast
- **Deep Ink Primary** `#0F172A` — Toolbar headings, active ratio pill text, and preview card typography
- **Porcelain Slate Muted** `#64748B` — Inactive ratio labels, CSS line numbers, and secondary metadata copy
- **Token Accent Indigo** `#4F46E5` — Default interactive --accent color token, active handle snap glow, and preview primary CTA
- **Token Accent Emerald** `#059669` — Selectable --accent swatch, CSS string/value highlight, and Copy CSS confirmation
- **Token Accent Coral** `#E11D48` — Selectable --accent swatch and warm contrast accent option

## Typography
- **Toolbar title, preview mini card heading & Controls titles** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Ratio pills, preview card copy, Copy CSS & stage chrome** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Interactive CSS token code, live ratio percentage & TSX code** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport 100dvh centered flexbox studio stage positioning ONE sleek porcelain-and-ink dual-pane split code preview workbench dead-center on uniform #F8FAFC with generous alabaster gallery breathing room on all four sides. At 1440x900 desktop, the centered workbench spans max-w-[780px] w-full with a compact 50px toolbar and a 388px tall horizontal split body (total height ~440px), giving both the left interactive CSS token pane and the right live mini-card preview generous legibility at 35/65, 50/50, and 65/35 ratios while keeping total footprint well below 75% for crisp smart-camera framing. At 390x844 mobile, the workbench fits cleanly inside calc(100vw - 24px), gracefully stacking the interactive CSS token pane above the live preview pane with zero horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% precision code-rendered porcelain bento workbench geometry, syntax-highlighted interactive CSS token code editor, geometric backdrop refraction shapes, live rendered frosted mini UI card, and Lucide vector icons (zero photographs, zero third-party logos, zero external network assets).

## Shapes
- Border radius: 20px main split workbench container, 14px live preview inner backdrop card (dynamically controlled 8px / 16px / 24px on the rendered mini UI card via --radius), 10px ratio pill group and code token chips, 9999px magnetic snap dots, drag handle pill, and bottom-right corner chrome capsule, 16px Controls popover, 14px left radius on Code drawer. (token: `full`)

## Components
- Pure Alabaster Porcelain Studio Stage (min-h-[100dvh] w-full bg-[#F8FAFC] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.)
- Workbench Toolbar & Quick Ratio Pills (Card wrapper: w-full max-w-[780px] rounded-[20px] border border-[#E2E8F0] bg-[#FFFFFF] shadow-[0_24px_60px_-22px_rgba(15,23,42,0.14),0_2px_8px_rgba(15,23,42,0.04)] overflow-hidden. Toolbar: flex flex-wrap items-center justify-between gap-2 px-4 py-2.5 border-b border-[#E2E8F0].)
- Interactive CSS Token Code Pane (Left) (Flex-col justify-between bg-[#0F172A] text-[#E2E8F0] p-4 sm:p-5 min-w-0 overflow-hidden; on desktop width is dynamically bound to splitPercent% (default 50%).)
- Tactile Magnetic Draggable Vertical Resize Handle (Hidden on narrow mobile (<640px) where panes stack vertically; on desktop w-3.5 -mx-1.5 z-20 cursor-col-resize flex flex-col items-center justify-center relative select-none touch-none.)
- Live Reactive Mini UI Card Preview Pane (Right) (Flex-1 min-w-0 bg-[#F1F5F9] p-5 sm:p-6 flex items-center justify-center relative overflow-hidden min-h-[260px] sm:min-h-[388px].)
- Corner Stage Chrome Pill (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome and pins fixed bottom-4 right-4 z-30.)

## Do's and Don'ts
- Don't: Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at 16px inset via bottom-4 right-4).
- Don't: Do NOT render any permanent top navbar, page heading, marketing paragraph, sidebar, open toolbar, or page footer anywhere on the studio stage.
- Don't: Do NOT add background gradients, spotlights, grid patterns, or ambient radial glows across the default #F8FAFC crisp alabaster porcelain studio canvas; keep the outer studio backdrop strictly uniform pure solid #F8FAFC.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Don't: Do NOT include any calendar years or date strings anywhere in visible UI copy, CSS comments, or preview card telemetry.
- Don't: Do NOT use real code editor, framework, or design-tool trademarks anywhere in the UI or preview content.
- Don't: Do NOT include external CDN URLs, Google Fonts links, third-party script URLs, or external audio files anywhere in HTML, CSS, JS, or inside the Code drawer's exported TSX string.
- Don't: Do NOT initialize or play Web Audio before the first direct user pointer or keyboard gesture.
- Don't: Do NOT allow horizontal overflow at 390x844 mobile or 1440x900 desktop, and never gate initial visibility behind scroll or IntersectionObserver opacity-0.

## Motion
- Magnetic draggable vertical split handle: smooth 60fps pointer-capture resizing between 30% and 70% with tactile snap lock at 35%, 50%, and 65% and live illuminated magnetic snap dots.
- Animated quick ratio pill glide: clicking '35/65', '50/50', or '65/35' transitions the split ratio smoothly over 260ms cubic-bezier(0.22, 1, 0.36, 1).
- Live CSS token reactivity: clicking --accent, --radius, or --blur inline inside the code pane flashes the edited code line over 220ms and smoothly morphs the right preview card's color, corners, and frosted blur over 240ms.
- Gesture-gated Web Audio snap ticks: crisp micro-detent tick on magnetic snap point crossing and delicate tap on CSS token selection, honoring mute and prefers-reduced-motion.

## Imagery
100% precision code-rendered porcelain bento workbench geometry, syntax-highlighted interactive CSS token code editor, geometric backdrop refraction shapes, live rendered frosted mini UI card, and Lucide vector icons (zero photographs, zero third-party logos, zero external network assets).

## Tone
Architectural porcelain clarity meets crisp dark-ink code precision — tactile, uncluttered, instantly legible, and satisfyingly responsive.

---
— Prompt by VibeFather · https://vibefather.ai/t/resizable-split-code-preview-pane · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
