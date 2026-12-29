---
name: "Mobile Stacked Notification Center"
rounded: "full"
colors:
  alpine_mist_zenith: "#E6EEF7"
  glacial_horizon_tint: "#D8E4F2"
  lavender_cloud_blush: "#EAE6F5"
  frosted_card_glass: "#FFFFFF"
  deep_slate_ink: "#0F172A"
  mist_slate_secondary: "#475569"
  cobalt_indigo_badge: "#4F46E5"
  emerald_vault_badge: "#059669"
  amber_parcel_badge: "#D97706"
  rose_dismiss_accent: "#E11D48"
typography:
  notification_titles_body_previews_action_pills: { family: "Plus Jakarta Sans Variable", weights: [500, 600, 700] }
  relative_time_cues_count_badge_code_drawer: { family: "JetBrains Mono", weights: [500, 600] }
spacing: "Viewport fills 100svh with soft misty alpine gradient backdrop, centered flex layout, 12px horizontal safety padding (px-3) so the max-w-[392px] notification stack cluster fits 390px mobile with 0px horizontal overflow. Inline compact control strip sits 14px above the stack. Frosted notification cards maintain 14px vertical x 16px horizontal padding with 38px geometric app icon tiles; fanned vertical list uses 10px vertical gap while collapsed depth stack compresses each rear card vertically by 12px peeking offsets."
radius: "Frosted glass notification cards 22px (rounded-[22px]), geometric mini app icon tiles 11px (rounded-[11px]), Trigger Push / Show Less / Clear All action pills 9999px, empty-state card 24px, corner Controls & Code pill 9999px, collapsible drawers 20px."
---

# Mobile Stacked Notification Center — Design System

## Overview
A pure zero-chrome standalone UI component stage presenting the [BRAND] Mobile Stacked Notification Center centered over a soft misty alpine daylight gradient backdrop. Opens in its signature depth-compressed stack of 4 layered translucent frosted-glass push cards (featuring progressive scale, vertical peeking offsets, 24px backdrop blur, and crisp 1px specular white rims). Tapping the stack smoothly fans the cards into an interactive vertical list where individual banners support horizontal pointer swipe-to-dismiss with height reflow, 'Clear All' sweeps cards away in a staggered spring cascade, and an inline 'Trigger Push' demo pill spawns fresh fictional alerts from above. All extra playground controls, backdrop presets, TSX code export, and optional credit live strictly inside a compact fixed bottom-4 right-4 pill tagged with data-vf-stage-chrome.

- Audience: Mobile UI engineers, spatial interface designers, and design-system teams crafting translucent glass notification stacks, swipe physics, and layered spring list transitions.
- Tone: Refined translucent frosted glass, airy misty alpine stillness, crisp spring-physics clarity.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Alpine Mist Zenith** `#E6EEF7` — Upper misty alpine gradient stage wash providing soft cool luminosity behind translucent cards
- **Glacial Horizon Tint** `#D8E4F2` — Mid-stage atmospheric depth wash creating rich frosted glass refraction contrast
- **Lavender Cloud Blush** `#EAE6F5` — Soft lower-right ambient bloom adding organic alpine sky warmth to the studio backdrop
- **Frosted Card Glass** `#FFFFFF` — Translucent white glass notification surface (rgba(255,255,255,0.68) + 24px blur) with crisp 1px specular border
- **Deep Slate Ink** `#0F172A` — High-contrast notification titles, primary action pill text, and sender labels
- **Mist Slate Secondary** `#475569` — Readable notification body preview copy and relative arrival timestamps
- **Cobalt Indigo Badge** `#4F46E5` — Lead workspace notification geometric app icon tile and primary interactive focus highlight
- **Emerald Vault Badge** `#059669` — Finance settlement notification icon tile and positive confirmation accent
- **Amber Parcel Badge** `#D97706` — Courier delivery alert icon tile adding warm chromatic balance inside the stack
- **Rose Dismiss Accent** `#E11D48` — Calendar alert icon tile and subtle swipe-to-dismiss directional reveal cue

## Typography
- **Notification Titles, Body Previews & Action Pills** — Plus Jakarta Sans Variable (OFL), weights 500/600/700. Self-host the font files.
- **Relative Time Cues, Count Badge & Code Drawer** — JetBrains Mono (OFL), weights 500/600. Self-host the font files.

## Layout
- Spacing system: Viewport fills 100svh with soft misty alpine gradient backdrop, centered flex layout, 12px horizontal safety padding (px-3) so the max-w-[392px] notification stack cluster fits 390px mobile with 0px horizontal overflow. Inline compact control strip sits 14px above the stack. Frosted notification cards maintain 14px vertical x 16px horizontal padding with 38px geometric app icon tiles; fanned vertical list uses 10px vertical gap while collapsed depth stack compresses each rear card vertically by 12px peeking offsets.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% original code-drawn translucent frosted optical glass cards with subtle multi-layered specular borders, ambient misty alpine sky mesh gradient, and custom geometric vector app emblems (minimal prism spark, vaulted ring, isometric parcel cube, concentric schedule dial). Zero photographs, zero remote assets, zero fake phone frames.

## Shapes
- Border radius: Frosted glass notification cards 22px (rounded-[22px]), geometric mini app icon tiles 11px (rounded-[11px]), Trigger Push / Show Less / Clear All action pills 9999px, empty-state card 24px, corner Controls & Code pill 9999px, collapsible drawers 20px. (token: `full`)

## Components
- Misty Alpine Studio Stage & Stacked Frosted Notification Center (Full-viewport min-h-screen w-full flex items-center justify-center px-3 sm:px-6 py-8 overflow-x-hidden relative styled with a refined multi-stop misty alpine radial/linear gradient (#E6EEF7 -> #D8E4F2 -> #EAE6F5) plus subtle soft atmospheric light orbs. Centered cluster w-full max-w-[392px] flex flex-col gap-3.5. Frosted cards use rounded-[22px] bg-white/[0.68] backdrop-blur-2xl border border-white/80 shadow-[0_14px_34px_-12px_rgba(15,23,42,0.12),inset_0_1px_0_rgba(255,255,255,0.92)] px-4 py-3.5 select-none touch-pan-y. Guarantees 0px horizontal overflow at both 390x844 mobile and 1440x900 desktop.)
- Corner Controls & Code Pill (data-vf-stage-chrome) (Fixed outer wrapper at fixed bottom-4 right-4 z-50 with exact attribute data-vf-stage-chrome. Compact 40px rounded-full bg-white/82 backdrop-blur-xl border border-white/80 shadow-[0_8px_24px_-6px_rgba(15,23,42,0.12)] text-[#0F172A]. Collapsible drawers anchored at absolute bottom-12 right-0 with widths w-[min(324px,calc(100vw-32px))] (Controls) and w-[min(460px,calc(100vw-32px))] (Code), max-h-[72vh] overflow-y-auto, guaranteeing 0px overflow on 390px mobile. Outside click or Escape dismisses active drawer.)

## Do's and Don'ts
- Don't: No outer page headers, hero headlines, marketing blurbs, permanent sidebars, or visible stage footers outside the compact bottom-right data-vf-stage-chrome pill and its collapsible Controls drawer.
- Don't: Never draw a fake smartphone hardware frame, device bezel, notch, dynamic island, lock-screen date/clock header, status bar, or battery icon around the notification stack.
- Don't: Never mention any real mobile OS, messaging, email, or consumer app brand names or trademarks (no Apple, iOS, Android, WhatsApp, WeChat, Slack, or Gmail anywhere in copy, labels, aria text, or code).
- Don't: Always pin the floating Controls & Code pill strictly at fixed bottom-4 right-4 with the exact HTML attribute data-vf-stage-chrome on its outer wrapper, keeping both drawers closed by default on load.
- Don't: Place the optional [CREDIT] link strictly inside the bottom of the collapsible Controls drawer (within data-vf-stage-chrome), never directly on the misty alpine gradient stage.
- Don't: No calendar dates or years anywhere in UI copy, notification timestamps (use relative cues like 'now', '3m ago', '9m ago' only), or code snippets.
- Don't: No backend, no external push APIs, no CDN scripts or fonts, no external image requests, and no external audio files; render all glass surfaces and icons locally and synthesize subtle audio via Web Audio API only after first user gesture.
- Don't: No competitor names anywhere in copy, comments, or metadata.
- Don't: No source maps in production build (build.sourcemap: false) and always use relative asset base path (base: './').
- Don't: Ensure 0px horizontal overflow at both 1440x900 desktop and 390x844 mobile viewports, and ensure the 4-card frosted notification stack renders immediately visible on load without hiding behind IntersectionObserver triggers.
- Don't: Respect prefers-reduced-motion across perspective depth stacking, tap-to-fan expansion, horizontal swipe flings, Clear All cascade sweeps, and Trigger Push drop-ins.

## Motion
- Perspective depth stack compression: in collapsed mode, cards 0..3 transform smoothly with progressive scale (1.00, 0.95, 0.90, 0.85), vertical depth offsets (0px, 14px, 26px, 36px), and ambient opacity (1.0, 0.88, 0.74, 0.56) over 420ms cubic-bezier(0.22, 1, 0.36, 1).
- Tap-to-fan spring expansion: tapping the stacked cluster releases every card simultaneously into its natural vertical list slot at scale 1.0 and full opacity with gentle 35ms per-card stagger, while revealing the 'Show Less' pill.
- Horizontal swipe-to-dismiss: dragging any card left or right applies live pointer translation, subtle tilt (deltaX * 0.018deg), progressive opacity attenuation, and a frosted dismiss icon reveal; crossing 92px flings the card smoothly off-axis over 260ms while collapsing its row height smoothly.
- Spring-cascade Clear All: clicking 'Clear All' sweeps visible notifications outward sequentially with 55ms staggered horizontal spring exits before fading in the serene frosted empty-state card.
- Live Trigger Push drop-in: pressing '[PUSH_BUTTON_LABEL]' inserts a new notification at index 0 entering from translateY(-24px) scale(0.92) opacity(0) with 360ms spring overshoot while gracefully compressing lower cards downward.
- Under prefers-reduced-motion: reduce, perspective fanning, swipe flings, cascade sweeps, and drop-in springs degrade cleanly to crisp instant opacity/state updates.

## Imagery
100% original code-drawn translucent frosted optical glass cards with subtle multi-layered specular borders, ambient misty alpine sky mesh gradient, and custom geometric vector app emblems (minimal prism spark, vaulted ring, isometric parcel cube, concentric schedule dial). Zero photographs, zero remote assets, zero fake phone frames.

## Tone
Refined translucent frosted glass, airy misty alpine stillness, crisp spring-physics clarity.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-stacked-notification-center · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
