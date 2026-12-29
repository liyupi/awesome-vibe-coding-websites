---
name: "Enterprise RBAC Permission Matrix Card"
rounded: "full"
colors:
  warm_parchment: "#F6F2EB"
  soft_linen: "#FFFDF9"
  sand_tint: "#F2ECE1"
  espresso_ink: "#231B15"
  warm_umber: "#66584B"
  stone_divider: "#E5DCCD"
  terracotta_amber: "#C85A2B"
  forest_moss: "#2D6A4F"
  ochre_gold: "#B87D14"
  deep_espresso_stage: "#1A1512"
typography:
  card_display_heading: { family: "Fraunces", weights: [500, 600] }
  ui_controls_permission_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  scope_keys_counters_tsx_code: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Uniform studio canvas padding 24px on desktop and 16px on mobile; centered RBAC card max-width 740px with 24px internal header/footer padding, 14px–16px vertical group rhythm, and 10px compact row spacing so the default expanded matrix sits comfortably inside a 1440x900 viewport with generous parchment breathing room."
radius: "20px outer card shell, 12px inner preset segmented bar and diff banner, 9999px tactile toggle tracks and role count pills, 10px action buttons, and 16px code drawer sheet."
---

# Enterprise RBAC Permission Matrix Card — Design System

## Overview
A museum-grade standalone B2B SaaS Role-Based Access Control (RBAC) permission matrix card for [BRAND], centered on a zero-chrome uniform warm-parchment studio stage. Opens directly in its highest-recognition active state with expanded permission groups, cascading role master switches (on, indeterminate, off), tactile spring toggle pills, subtle diff markers on modified cells, and a live unsaved-changes action bar with Reset and Save confirmation transitions. Includes a minimal bottom-right floating corner pill tagged with data-vf-stage-chrome for Web Audio toggle, studio theme preview, and a copyable React/Tailwind TSX code drawer.

- Audience: Frontend engineers, design systems teams, and B2B SaaS product builders integrating enterprise role and permission controls into workspace settings.
- Tone: Warm, authoritative, tactile, and meticulously crafted — humanist editorial clarity paired with enterprise security precision.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Parchment** `#F6F2EB` — Uniform zero-chrome studio canvas backdrop surrounding the centered RBAC card
- **Soft Linen** `#FFFDF9` — Primary standalone card surface and elevated interactive drawer background
- **Sand Tint** `#F2ECE1` — Group header bands, inactive toggle tracks, preset segmented tray, and hover row washes
- **Espresso Ink** `#231B15` — Primary serif heading, permission names, role column headers, and primary dark actions
- **Warm Umber** `#66584B` — Secondary permission descriptions, monospace scope keys, and muted metadata labels
- **Stone Divider** `#E5DCCD` — 1px hairline borders around the card shell, matrix rows, and control pills
- **Terracotta Amber** `#C85A2B` — Active Admin and Editor toggle tracks, primary Save Changes button, and active focus rings
- **Forest Moss** `#2D6A4F` — Viewer active toggle tracks, saved confirmation pill, and verified coverage indicators
- **Ochre Gold** `#B87D14` — Indeterminate partial group switch fill, unsaved change indicator dots, and pending diff badge
- **Deep Espresso Stage** `#1A1512` — Optional dark studio surface toggled exclusively from the corner preview chrome pill

## Typography
- **Card Display Heading** — Fraunces (OFL), weights 500/600. Self-host the font files.
- **UI Controls & Permission Copy** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Scope Keys, Counters & TSX Code** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Uniform studio canvas padding 24px on desktop and 16px on mobile; centered RBAC card max-width 740px with 24px internal header/footer padding, 14px–16px vertical group rhythm, and 10px compact row spacing so the default expanded matrix sits comfortably inside a 1440x900 viewport with generous parchment breathing room.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Pure code-drawn UI component craft using crisp Lucide icons (ShieldCheck, PenLine, Eye, ChevronDown, RotateCcw, Check, SlidersHorizontal, Volume2, VolumeX, Code2, Copy, Sun, Moon) and custom SVG indeterminate dash and subtle paper-grain surface depth. Zero external photos or raster dependencies.

## Shapes
- Border radius: 20px outer card shell, 12px inner preset segmented bar and diff banner, 9999px tactile toggle tracks and role count pills, 10px action buttons, and 16px code drawer sheet. (token: `full`)

## Components
- Pure Studio Stage Canvas (min-h-screen w-full flex items-center justify-center bg-[#F6F2EB] px-4 py-8 sm:px-8 transition-colors duration-300 (switches smoothly to Deep Espresso Stage #1A1512 when dark mode is toggled inside the corner chrome pill).)
- RBAC Card Header & Policy Preset Bar (Flex column on mobile, clean horizontal space-between row on sm+ desktop with hairline bottom border #E5DCCD; zero wrapping overflow at 390px.)
- Role Column Header & Cascading Permission Matrix (On sm+ (>=640px): sticky internal header row with 4-column CSS grid `grid-cols-[minmax(0,1fr)_86px_86px_86px]` aligning role badges and live enabled counts (e.g. '8/9') directly above toggle columns. On <640px mobile: crisp stacked permission rows where each rule shows its title + scope key above a compact 3-column grid (`grid-cols-3 gap-2`) of labeled tactile toggle chips ('Admin', 'Editor', 'Viewer') with >=44px touch target height and zero horizontal overflow.)
- Live Unsaved Diff Count Bar & Save Confirmation (Card footer band (`px-5 py-3.5 sm:px-6 bg-[#F8F4EC] border-t border-[#E5DCCD] rounded-b-[20px]`) using responsive flex layout (`flex-col gap-3 sm:flex-row sm:items-center sm:justify-between`).)
- Minimal Corner Stage Chrome & Copyable TSX Drawer (Compact floating pill (`rounded-full px-2 py-1.5 bg-[#FFFDF9]/92 backdrop-blur-md border border-[#E5DCCD] shadow-md flex items-center gap-1`); modal drawer max-w-[640px] with scrollable monospace code block and clean close control.)

## Do's and Don'ts
- Don't: Never add a top navigation bar, marketing hero headline, sidebar, outer browser window mockup, or page footer around the component — keep the studio backdrop pure and uniform.
- Don't: Never omit the `data-vf-stage-chrome` attribute on the outermost fixed wrapper of the bottom-right floating corner controls pill.
- Don't: Never mention real SaaS, enterprise software, cloud, or identity brand names anywhere in copy, code, or sample scope keys.
- Don't: Never include calendar dates, timestamps, or year strings anywhere in the UI, code comments, or sample data.
- Don't: Never load external fonts, CDNs, analytics, or external audio/image URLs; all icons, fonts, and synthesized Web Audio sounds must be 100% local.
- Don't: Never allow horizontal overflow or clipped labels at 390x844 mobile viewport; always use the responsive stacked 3-column mobile toggle strip below 640px.
- Don't: Never ship source maps in dist/ (keep build.sourcemap: false) or include any backend API calls.

## Motion
- Toggle switches animate thumb translation with crisp spring physics (stiffness: 520, damping: 32, mass: 0.7) plus a subtle 90ms press detent scaling thumb width slightly on pointer down.
- Cascading group master switches trigger a 28ms staggered ripple across child row toggles in that role column.
- Collapsible permission groups animate height and opacity smoothly over 220ms cubic-bezier(0.22, 1, 0.36, 1) with chevron rotation.
- Unsaved-changes diff footer morphs smoothly between resting audit summary, ochre pending-diff bar (animated numeric badge roll), and forest-moss saved confirmation state for 1800ms.
- All motion respects prefers-reduced-motion by snapping cleanly to instant state transitions.

## Imagery
Pure code-drawn UI component craft using crisp Lucide icons (ShieldCheck, PenLine, Eye, ChevronDown, RotateCcw, Check, SlidersHorizontal, Volume2, VolumeX, Code2, Copy, Sun, Moon) and custom SVG indeterminate dash and subtle paper-grain surface depth. Zero external photos or raster dependencies.

## Tone
Warm, authoritative, tactile, and meticulously crafted — humanist editorial clarity paired with enterprise security precision.

---
— Prompt by VibeFather · https://vibefather.ai/t/enterprise-rbac-permission-matrix-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
