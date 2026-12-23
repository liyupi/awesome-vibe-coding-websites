---
name: "Toast & Modal Overlays Kit"
rounded: "full"
colors:
  studio_mist: "#F6F8FB"
  night_slate: "#080C14"
  ink_slate: "#0F172A"
  mint_accent: "#10B981"
  sky_accent: "#0EA5E9"
  rose_danger: "#F43F5E"
typography:
  display: { family: "Inter", weights: [600, 700] }
  body: { family: "Inter", weights: [400, 500] }
  mono: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "24px grid gutters, 24px card stage padding, crisp 16px modal margins."
radius: "18px modal sheets, 14px stacked toasts, 999px action pills."
---

# Toast & Modal Overlays Kit — Design System

## Overview
Build a crisp, immediately interactive **10-Component Spring Overlay & Notification Studio** for '[KIT_NAME]' featuring live demo triggers for '[PROJECT_NAME]' (sample toast '[TOAST_TITLE]'). Top studio toolbar includes Light/Dark mode toggle, Motion Physics preset (`Snappy / Smooth / Bouncy`), Toast Corner selector (`Top-Right / Bottom-Right / Bottom-Center`), and `Fire Demo Sequence` button. Displays **10 interactive preview cards** in a 2-column / 3-column bento showcase where each overlay is BOTH live-previewed inside its card stage AND launchable full-viewport on demand: (1) **Stacked Expandable Toast Deck** (hover fans stacked notifications apart, click fires Info/Success/Warning/Promise toasts, swipe/click dismiss); (2) **Draggable Bottom Sheet Drawer** (pointer drag handle with snap detents Half/Full/Close); (3) **Shared-Origin Morphing Dialog** (card smoothly expands into modal); (4) **4-Step Interactive Spotlight Tour** (darkened SVG cutout highlight stepping across UI controls); (5) **Contextual Anchored Popover** (auto-flipping arrow + quick settings); (6) **Hold-to-Confirm Destructive Modal** (radial ring fills while pressing for 1.2s); (7) **Async Promise Lifecycle Toast** (Loading spinner → morphs width smoothly into Success check); (8) **Slide-Over Detail Inspector Drawer** with nested tabs; (9) **Floating Batch-Undo Notification Pill** with countdown ring; (10) **Right-Click / Button Context Menu** with nested sub-menu flyout. Every card has a clean `Copy TSX` and `Copy AI Prompt` modal.

- Audience: Frontend engineers and design-system authors perfecting notification, dialog, and drawer UX.
- Tone: Crisp design-system craftsmanship: calm backdrop scrims, spring-weighted elevation, effortless Esc-key dismissal.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Studio Mist** `#F6F8FB` — Light mode gallery ground
- **Night Slate** `#080C14` — Dark mode ground and crisp modal backdrop
- **Ink Slate** `#0F172A` — Primary dialog titles and icons
- **Mint Accent** `#10B981` — Success toasts and primary confirmation buttons
- **Sky Accent** `#0EA5E9` — Spotlight tour ring and info indicators
- **Rose Danger** `#F43F5E` — Hold-to-confirm destructive action accent

## Typography
- **Display** — Inter (OFL), weights 600/700. Self-host the font files.
- **Body** — Inter (OFL), weights 400/500. Self-host the font files.
- **Mono** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: 24px grid gutters, 24px card stage padding, crisp 16px modal margins.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Pure crisp UI surfaces, layered elevation shadows, and SVG spotlight cutouts; zero external images.

## Shapes
- Border radius: 18px modal sheets, 14px stacked toasts, 999px action pills. (token: `full`)

## Components
- Overlay Physics Control Header (Sticky studio top bar)
- 10 Interactive Overlay Stage Cards (Responsive 2/3-column gallery)
- Live Viewport Toast Host & Code Modal (Portal layer + centered modal)

## Do's and Don'ts
- Don't: Never include external CDN links (no unpkg, jsdelivr, cdnjs, or Google Fonts URLs) even inside display-only code snippets.
- Don't: Never use real company, OS, or commercial hardware brand names or calendar years.
- Don't: Never emit <a href='./'> or broken relative routes; keep every interactive state self-contained.
- Don't: Never trap focus permanently or leave overlays un-dismissable; ESC key and close button must always work.

## Motion
- Spring depth stacking (`scale`, `translateY`, `opacity`) on notification deck
- Pointer-tracked velocity snap on draggable bottom sheet

## Imagery
Pure crisp UI surfaces, layered elevation shadows, and SVG spotlight cutouts; zero external images.

## Tone
Crisp design-system craftsmanship: calm backdrop scrims, spring-weighted elevation, effortless Esc-key dismissal.

---
— Prompt by VibeFather · https://vibefather.ai/t/toast-modal-overlays-kit · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
