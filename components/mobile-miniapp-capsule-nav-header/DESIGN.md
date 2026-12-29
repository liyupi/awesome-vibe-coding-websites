---
name: "Mobile Miniapp Capsule Nav Header"
rounded: "full"
colors:
  cool_daylight_stage: "#F5F7FA"
  porcelain_surface: "#FFFFFF"
  mist_hairline: "#E2E8F0"
  slate_obsidian: "#0F172A"
  cool_slate: "#64748B"
  cobalt_frost: "#2563EB"
  glacier_sky_wash: "#E0F2FE"
  mint_glass_wash: "#DCFCE7"
  midnight_immersion: "#1E293B"
  emerald_verified: "#10B981"
typography:
  navigation_titles_headings: { family: "Plus Jakarta Sans", weights: [600, 700] }
  ui_controls_body_copy: { family: "Inter", weights: [400, 500, 600] }
  pass_ids_code_drawer: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Centered studio stage with 16px mobile / 24px desktop padding; standalone mini-app frame max-width 404px (0px overflow at 390px), sticky top header height 56px with symmetrical 88px left/right action slots so the centered title never drifts, and >= 44px effective touch targets on navigation triggers and action sheet tiles."
radius: "28px standalone component frame, 9999px right dual-action capsule pill and left Back/Home pill, 24px top corners on the slide-up frosted action sheet, 18px rounded action tiles and preview cards."
---

# Mobile Miniapp Capsule Nav Header — Design System

## Overview
Build a standalone, zero-chrome Mobile Miniapp Capsule Nav Header UI component centered on a clean cool studio backdrop (#F5F7FA). It presents a translucent frosted-glass navigation bar with adaptive Back/Home navigation, spring-animated route title transitions, and a signature right dual-action capsule pill (More three-dot ellipsis | hairline divider | Close concentric ring) wired to a frosted spring Action Sheet (Share, Pin, Copy Link, Reload, Floating Bubble, Permissions), an adaptive light/dark scroll-aware header state, Web Audio tactile clicks, and a minimal fixed bottom-4 right-4 Controls/Code pill tagged with data-vf-stage-chrome.

- Audience: Mobile web engineers, design-system builders, and embedded mini-app developers crafting native-grade navigation headers in React.
- Tone: Calm, crystalline, precise, and optically balanced—relying on subtle frost, hairline borders, and smooth spring physics.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Cool Daylight Stage** `#F5F7FA` — Pure uniform studio canvas surrounding the standalone mini-app frame.
- **Porcelain Surface** `#FFFFFF` — Primary mini-app viewport surface, active cards, and frosted light nav bar base.
- **Mist Hairline** `#E2E8F0` — 1px outer frame border, subtle card dividers, and capsule ring stroke.
- **Slate Obsidian** `#0F172A` — High-contrast navigation titles, capsule glyphs in light mode, and primary copy.
- **Cool Slate** `#64748B` — Secondary metadata, route breadcrumbs, and action sheet tile captions.
- **Cobalt Frost** `#2563EB` — Primary interactive highlight, active route badge, and focus indicators.
- **Glacier Sky Wash** `#E0F2FE` — Soft ambient translucent wash behind the frosted navigation bar.
- **Mint Glass Wash** `#DCFCE7` — Secondary soft organic wash paired with Glacier Sky behind the header blur.
- **Midnight Immersion** `#1E293B` — Dark hero gradient base for the adaptive dark-frost capsule route.
- **Emerald Verified** `#10B981` — Pinned mini-app indicator dot, live toast confirmation, and permission toggles.

## Typography
- **Navigation Titles & Headings** — Plus Jakarta Sans (OFL), weights 600/700. Self-host the font files.
- **UI Controls & Body Copy** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Pass IDs & Code Drawer** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Centered studio stage with 16px mobile / 24px desktop padding; standalone mini-app frame max-width 404px (0px overflow at 390px), sticky top header height 56px with symmetrical 88px left/right action slots so the centered title never drifts, and >= 44px effective touch targets on navigation triggers and action sheet tiles.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure CSS frosted glass gradients, custom geometric SVG capsule glyphs (asymmetrical 3-dot ellipsis & concentric close circle), crisp Lucide icons, and subtle SVG botanical/abstract ambient mesh accents behind the translucent bar. Zero raster photos or external requests.

## Shapes
- Border radius: 28px standalone component frame, 9999px right dual-action capsule pill and left Back/Home pill, 24px top corners on the slide-up frosted action sheet, 18px rounded action tiles and preview cards. (token: `full`)

## Components
- Pure Cool Daylight Studio Stage (min-h-screen w-full flex items-center justify-center p-4 sm:p-6 bg-[#F5F7FA] overflow-x-hidden.)
- Translucent Frosted Capsule Navigation Header (Sticky top-0 z-20 h-14 px-3.5 grid grid-cols-[92px_1fr_92px] items-center backdrop-blur-xl transition-colors.)
- Interactive Scrollable Mini-App Preview Viewport (Relative h-[456px] overflow-y-auto px-4 pt-16 pb-5 space-y-3 bg-white.)
- Spring-Animated Frosted Capsule Action Sheet & Toast (Absolute inset-0 z-30 inside the component frame so the action sheet stays cleanly scoped to the mobile surface with 24px top corners and balanced 4-column tile grids.)
- Corner Studio Chrome Pill & Drawers (data-vf-stage-chrome) (fixed bottom-4 right-4 z-40 flex items-center gap-1.5; popovers stay safely inside 390px viewports with zero horizontal overflow.)

## Do's and Don'ts
- Don't: Do not add any outer page header, navbar, hero headline, marketing description, sidebar, or canvas footer outside the standalone component frame.
- Don't: Do not draw a fake smartphone hardware bezel, notch, dynamic cutout, signal/battery status bar, or commercial device silhouette around the component.
- Don't: Do not omit data-vf-stage-chrome on the fixed bottom-4 right-4 Controls/Code pill wrapper or its open drawer/modal elements.
- Don't: Do not place the VibeFather [CREDIT] link on the open canvas; keep it strictly inside the collapsible Controls drawer.
- Don't: Do not mention or imitate any real super-app, payment platform, messaging platform, or mobile operating-system brand names, logos, or trademarks anywhere in UI copy or code.
- Don't: Do not display calendar dates, timestamps, or years anywhere on the frontend UI.
- Don't: Do not load external fonts, images, scripts, or audio over the network; synthesize all UI clicks locally with the Web Audio API.
- Don't: Do not allow horizontal overflow at 390px viewport width or ship source maps in dist/.
- Don't: Do not hide initial content with opacity-0 or clip-path scroll triggers; render immediately in the active frosted nested-route state.

## Motion
- Route navigation transitions smoothly slide incoming views horizontally (24px travel + opacity cross-fade, spring stiffness 380, damping 32) while the header title animates vertically with subtle mask fade.
- Scrolling the internal mini-app viewport interpolates header background frost opacity (0.45 -> 0.86), backdrop-blur depth, and hairline bottom border smoothly at 60fps.
- Tapping the three-dot capsule trigger springs open the frosted bottom Action Sheet from the bottom edge of the frame with a subtle staggered tile entrance (20ms cadence).
- Tapping the concentric Close ring smoothly scales the component card into a compact centered 'Reopen [BRAND]' pill (or floating bubble mode), springing seamlessly back open on tap.
- Every motion sequence gracefully degrades to instant crisp opacity transitions under prefers-reduced-motion.

## Imagery
100% pure CSS frosted glass gradients, custom geometric SVG capsule glyphs (asymmetrical 3-dot ellipsis & concentric close circle), crisp Lucide icons, and subtle SVG botanical/abstract ambient mesh accents behind the translucent bar. Zero raster photos or external requests.

## Tone
Calm, crystalline, precise, and optically balanced—relying on subtle frost, hairline borders, and smooth spring physics.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-miniapp-capsule-nav-header · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
