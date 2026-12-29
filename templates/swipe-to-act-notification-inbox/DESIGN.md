---
name: "Swipe-to-Act Notification Inbox"
rounded: "full"
colors:
  crisp_porcelain_canvas: "#F7F8FA"
  frosted_alabaster_glass: "#FFFFFF"
  recessed_mist_rail: "#EEF1F6"
  specular_hairline_border: "#E2E6EE"
  deep_graphite_ink: "#111827"
  cool_pewter_secondary: "#5B6577"
  cobalt_unread_dot: "#2563EB"
  amber_archive_tray: "#D97706"
  warm_amber_wash: "#FEF3C7"
  emerald_mark_read_tray: "#059669"
  mint_emerald_wash: "#D1FAE5"
typography:
  popover_heading_segmented_tab_labels_drawer_headings: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  notification_headlines_excerpt_bodies_undo_banner_controls_ui: { family: "Inter", weights: [400, 500, 600] }
  live_unread_count_pill_relative_timestamps_2m_14m_mention_chips_tsx_code: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-bleed 100dvh centered flexbox studio stage placing ONE floating frosted porcelain notification popover dead-center over generous #F7F8FA whitespace. Desktop card width clamp(420px, 34vw, 480px) with 18px header padding, 14px row vertical / 16px horizontal padding, >=44px touch targets on segmented tabs and Mark-all-read/Undo controls, and comfortable swipe travel up to 132px. Mobile 390x844 spans calc(100vw - 24px) with crisp touch swipe gestures and 0px viewport horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4)."
radius: "22px floating porcelain glass popover shell with 1px specular border and soft multi-layer ceramic shadow; 12px segmented tab rail and undo toast pill; 10px active tab thumb and hover action buttons; 9999px unread count pill, status dots, avatar monograms, and bottom-right corner chrome capsule."
---

# Swipe-to-Act Notification Inbox — Design System

## Overview
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform crisp porcelain solid canvas (#F7F8FA) with zero permanent headers, navbars, hero marketing copy, sidebars, or footers. Presents ONE tactile floating frosted-porcelain notification center popover card featuring 'All / Unread / Mentions' segmented tabs with a sliding pill indicator, a live unread pill count badge, and a 'Mark all read' cascading sweep trigger. Each of the 6 realistic workspace notification rows supports genuine pointer drag/swipe left (revealing an amber Archive action tray) or right (revealing an emerald Mark-Read/Unread action tray) PLUS crisp desktop quick hover action buttons, smooth collapse-out height animation on archive, an inline bottom undo banner ('Archived · Undo'), and soft gesture-gated Web Audio tactile ticks. Mute toggle, Controls popover (Simulate Incoming Alert, Show Swipe Hint, Reset Inbox), and copyable shadcn/Tailwind + React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Product designers, SaaS builders, and frontend engineers crafting gesture-native notification popovers and tactile triage lists in React and Tailwind CSS.
- Tone: Crisp porcelain minimalism, frosted tactile glass, featherweight spring physics, and high-signal workspace clarity.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Crisp Porcelain Canvas** `#F7F8FA` — Default uniform 100dvh pure solid studio stage backdrop
- **Frosted Alabaster Glass** `#FFFFFF` — Translucent floating notification popover surface (with backdrop blur) and active segmented tab thumb
- **Recessed Mist Rail** `#EEF1F6` — Segmented tab track, subtle hover surface, and avatar chip backing
- **Specular Hairline Border** `#E2E6EE` — 1px outer popover glass rim, row dividers, and corner chrome capsule border
- **Deep Graphite Ink** `#111827` — Popover heading, unread actor names, active tab text, and primary copy (>15:1 contrast)
- **Cool Pewter Secondary** `#5B6577` — Read notification excerpts, relative timestamps, and inactive tab labels (>5.7:1 contrast)
- **Cobalt Unread Dot** `#2563EB` — Live unread indicator dot, unread pill counter highlight, and @mention badge accent
- **Amber Archive Tray** `#D97706` — Left-swipe reveal Archive action icon, label, and hover archive accent
- **Warm Amber Wash** `#FEF3C7` — Left-swipe exposed Archive action tray background
- **Emerald Mark-Read Tray** `#059669` — Right-swipe reveal Mark-Read action icon, sweep highlight, and copy-confirmed state
- **Mint Emerald Wash** `#D1FAE5` — Right-swipe exposed Mark-Read action tray background

## Typography
- **Popover heading, segmented tab labels & drawer headings** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Notification headlines, excerpt bodies, undo banner & Controls UI** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Live unread count pill, relative timestamps (2m/14m), @mention chips & TSX code** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh centered flexbox studio stage placing ONE floating frosted porcelain notification popover dead-center over generous #F7F8FA whitespace. Desktop card width clamp(420px, 34vw, 480px) with 18px header padding, 14px row vertical / 16px horizontal padding, >=44px touch targets on segmented tabs and Mark-all-read/Undo controls, and comfortable swipe travel up to 132px. Mobile 390x844 spans calc(100vw - 24px) with crisp touch swipe gestures and 0px viewport horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code frosted porcelain glass elevation, tinted geometric monogram chips, directional swipe trays, and Lucide vector icons — zero raster images, external avatar URLs, or external fonts.

## Shapes
- Border radius: 22px floating porcelain glass popover shell with 1px specular border and soft multi-layer ceramic shadow; 12px segmented tab rail and undo toast pill; 10px active tab thumb and hover action buttons; 9999px unread count pill, status dots, avatar monograms, and bottom-right corner chrome capsule. (token: `full`)

## Components
- Crisp Porcelain Studio Stage (min-h-[100dvh] w-full bg-[#F7F8FA] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.)
- Popover Header, Segmented Tabs & Mark All Read (px-4 pt-4 pb-3 sm:px-5 sm:pt-5 border-b border-[#E2E6EE]; segmented rail mt-3 grid grid-cols-3 p-1 rounded-xl bg-[#EEF1F6] relative.)
- Swipeable Notification Feed with Dual Action Trays & Hover Controls (divide-y divide-[#E2E6EE]/80 max-h-[430px] overflow-y-auto overflow-x-hidden relative.)
- Inline Footer Gesture Legend & Floating Undo Banner (relative px-4 py-2.5 sm:px-5 border-t border-[#E2E6EE] bg-[#FAFBFD] min-h-[46px] flex items-center justify-between.)
- Corner Stage Chrome Pill, Controls & Copyable TSX Drawer (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.)

## Do's and Don'ts
- Don't: Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Don't: Do NOT render any permanent top navbar, app sidebar, marketing hero copy, or page footer outside the centered floating notification popover card.
- Don't: Do NOT paint viewport-wide radial gradients, blurred pastel orbs touching edges, or dark vignettes around the #F7F8FA crisp porcelain stage; keep the outer viewport strictly uniform solid #F7F8FA.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Don't: Do NOT display any calendar years (e.g. 2024, 2025, 2026) or absolute calendar dates anywhere in notifications; use relative timestamps like 2m, 14m, 2h.
- Don't: Do NOT use real SaaS brand names, external avatar image URLs, or copied notification center source code.
- Don't: Do NOT load external audio files, CDN fonts, or external network requests; synthesize tactile ticks purely via gesture-gated Web Audio API and bundle fonts locally with Vite base: './' and build.sourcemap: false.
- Don't: Do NOT break vertical scrolling or allow horizontal viewport overflow at 390x844 mobile or 1440x900 desktop during row swipes.
- Don't: Do NOT import demo chrome inside SwipeNotificationInbox.tsx or the exported Copy TSX snippet.

## Motion
- Pointer drag/swipe physics: 1:1 horizontal pointer tracking with deadzone lock, elastic rubber-band damping past 115px, dynamic action icon scale (0.82 to 1.12) across threshold, and 240ms cubic-bezier(0.22, 1, 0.36, 1) spring snap-back if released early.
- Archive collapse-out transition: 200ms horizontal glide-out followed seamlessly by 240ms smooth height/opacity collapse so remaining notifications rise gracefully without layout jump.
- Segmented tab thumb glide: 220ms cubic-bezier(0.22, 1, 0.36, 1) sliding glass pill across All / Unread / Mentions.
- Mark all read sweep: staggered 55ms per-row emerald luminance wave fading out unread dots cleanly from top to bottom.
- Undo banner entrance: 200ms upward slide-fade inside the card footer with linear countdown hairline; under prefers-reduced-motion: reduce, all transitions resolve cleanly without spring overshoot.

## Imagery
100% pure code frosted porcelain glass elevation, tinted geometric monogram chips, directional swipe trays, and Lucide vector icons — zero raster images, external avatar URLs, or external fonts.

## Tone
Crisp porcelain minimalism, frosted tactile glass, featherweight spring physics, and high-signal workspace clarity.

---
— Prompt by VibeFather · https://vibefather.ai/t/swipe-to-act-notification-inbox · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
