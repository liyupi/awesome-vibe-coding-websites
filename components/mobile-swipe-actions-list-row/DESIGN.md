---
name: "Mobile Swipe Actions List Row"
rounded: "none"
colors:
  studio_daylight: "#F6F7F9"
  porcelain_surface: "#FFFFFF"
  hairline_mist: "#E6E9EF"
  graphite_ink: "#0F172A"
  slate_muted: "#64748B"
  vivid_coral: "#F43F5E"
  warm_amber: "#F59E0B"
  indigo_tray: "#4F46E5"
  emerald_done: "#10B981"
typography:
  card_list_header_row_sender_titles: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  message_snippets_action_pill_labels_controls_popover: { family: "Inter", weights: [400, 500, 600] }
  order_reference_codes_relative_times_tsx_code_snippet: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-viewport centered studio stage (min-h-screen w-full flex flex-col items-center justify-center px-4 py-8 overflow-x-hidden) with ZERO outer headers, navbars, or footers. Standalone list card measures w-full max-w-[440px] (358px wide on 390px mobile with 0px horizontal overflow), with a 48px compact internal card strip, four 84px–88px tall swipeable rows divided by 1px #E6E9EF hairlines, and a dedicated 52px slot cleanly below the card for the floating Undo toast pill."
radius: "List card shell 20px, floating action pills inside reveal trays 12px (or flush 0px in Flush Trays mode), sender monogram badges 12px, Undo toast pill 9999px, corner Controls & Code pills 9999px, Code modal 18px."
---

# Mobile Swipe Actions List Row — Design System

## Overview
Build a standalone, zero-chrome Mobile Swipe Actions List Row UI component for [BRAND] centered on a pure solid light studio canvas (#F6F7F9). The centerpiece is a single crisp mobile list card displaying [LIST_TITLE] with 4 sleek inbox and order rows separated by razor-thin 1px dividers. Dragging left reveals spring-expanding amber Pin, indigo [SECONDARY_SWIPE_ACTION], and vivid coral [PRIMARY_SWIPE_ACTION] pills with a full-swipe elastic snap threshold; dragging right reveals an emerald Read/Done and gold Starred tray. Includes a floating Undo toast pill, a Restore Demo button, and a compact floating Controls & Code pill strictly at fixed bottom-4 right-4 tagged with data-vf-stage-chrome.

- Audience: Frontend engineers, mobile web builders, and interaction designers looking for a tactile, drop-in swipe-to-act list row component with crisp spring physics and zero external dependencies.
- Tone: Calm daylight precision — whisper-clean white surfaces, razor-thin 1px hairline dividers, and vivid coral, amber, and emerald gesture trays.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Studio Daylight** `#F6F7F9` — Pure solid full-viewport zero-chrome studio canvas backdrop
- **Porcelain Surface** `#FFFFFF` — Standalone mobile list card surface and foreground swipeable rows
- **Hairline Mist** `#E6E9EF` — Razor-thin 1px horizontal row dividers and card border
- **Graphite Ink** `#0F172A` — Primary sender names, unread titles, and floating Undo toast surface
- **Slate Muted** `#64748B` — Message snippets, order codes, and relative time stamps
- **Vivid Coral** `#F43F5E` — Left-swipe Delete action pill and full-swipe elastic takeover tray
- **Warm Amber** `#F59E0B` — Left-swipe Pin action pill and pinned row indicator badge
- **Indigo Tray** `#4F46E5` — Left-swipe Archive action pill and unread dot accent
- **Emerald Done** `#10B981` — Right-swipe Read/Done reveal tray and completion confirmation

## Typography
- **Card list header & row sender titles** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Message snippets, action pill labels & controls popover** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Order reference codes, relative times & TSX code snippet** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full-viewport centered studio stage (min-h-screen w-full flex flex-col items-center justify-center px-4 py-8 overflow-x-hidden) with ZERO outer headers, navbars, or footers. Standalone list card measures w-full max-w-[440px] (358px wide on 390px mobile with 0px horizontal overflow), with a 48px compact internal card strip, four 84px–88px tall swipeable rows divided by 1px #E6E9EF hairlines, and a dedicated 52px slot cleanly below the card for the floating Undo toast pill.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn UI surfaces, soft geometric monogram badges, razor-thin hairline dividers, and Lucide vector icons—zero external images, photos, or CDN requests.

## Shapes
- Border radius: List card shell 20px, floating action pills inside reveal trays 12px (or flush 0px in Flush Trays mode), sender monogram badges 12px, Undo toast pill 9999px, corner Controls & Code pills 9999px, Code modal 18px. (token: `none`)

## Components
- Zero-Chrome Pure Studio Daylight Stage (Full-viewport centered flex column (min-h-screen w-full bg-[#F6F7F9] flex flex-col items-center justify-center px-4 py-8 overflow-x-hidden) fitting cleanly at 1440x900 desktop and 390x844 mobile with 0px horizontal overflow.)
- Standalone Swipe-to-Act List Card (Centered w-full max-w-[440px] card with overflow-hidden on each row shell so translated foreground rows and proportional behind-row action trays never spill outside card bounds or cause horizontal scroll on 390px screens.)
- Floating Undo Toast Pill (Centered below the list card (w-full max-w-[440px] h-12 flex items-center justify-center mt-4) keeping clear vertical separation from the fixed bottom-4 right-4 chrome pills.)
- Floating Bottom-Right Controls & Code Pill (Fixed bottom-4 right-4 z-50 flex items-center gap-2 wrapper tagged with data-vf-stage-chrome; Controls popover and Code modal stay strictly inside viewport width on 390px mobile.)

## Do's and Don'ts
- Don't: Do NOT render any outer page header, hero title, description text, navigation bar, sidebar, or visible page footer outside the standalone list card—keep the #F6F7F9 studio canvas 100% zero-chrome.
- Don't: Do NOT forget the exact attribute data-vf-stage-chrome on the fixed bottom-4 right-4 Controls & Code pill wrapper, and keep the optional [CREDIT] link inside the Controls popover rather than floating directly on the stage.
- Don't: Do NOT draw fake phone hardware bezels, status bars, notches, or OS frames around the list card.
- Don't: Do NOT mention real brand names, mail apps, or operating systems (no Apple, iOS, Gmail, Outlook, WhatsApp, etc.).
- Don't: Do NOT display any calendar dates, month/day stamps, or years anywhere in the UI—use only relative durations like 2m, 14m, 1h, 3h and order codes.
- Don't: Do NOT leave all 4 rows closed on initial paint—start Row 2 smoothly pre-revealed to the left so the amber Pin, indigo Archive, and vivid coral Delete swipe pills read unmistakably in static frames and live preview.
- Don't: Do NOT allow horizontal overflow on 390x844 mobile viewports; clamp reveal tray widths cleanly inside the card width with overflow-hidden on every row.
- Don't: Do NOT load external CDN fonts, images, or audio files; bundle fonts via Fontsource, synthesize optional tactile clicks via Web Audio API, set base: './' and sourcemap: false in vite.config.ts, and document packages in ASSETS.md.

## Motion
- 1:1 pointer-tracked horizontal row translation with smooth damped rubber-band resistance beyond 82% of card width.
- Left-swipe action pills (Pin #F59E0B, Archive #4F46E5, Delete #F43F5E) expand proportionally with drag offset and spring-settle to their open reveal width (-192px on desktop, -176px on narrow mobile viewports) when released past -68px.
- Full-swipe elastic threshold (default 58% left drag): crossing the threshold snaps the coral Delete pill to fill the entire revealed tray width with a subtle 1.08x icon scale pop and Web Audio detent tick; releasing commits the action and collapses row height smoothly over 260ms.
- Right-swipe reveal uncovers emerald Read/Done (#10B981) and gold Star (#D97706) actions; dragging past 46% right triggers instant Read/Done toggle with crisp spring snap-back.
- All transitions respect prefers-reduced-motion by disabling elastic overshoot and collapsing state updates to crisp 120ms fades.

## Imagery
100% code-drawn UI surfaces, soft geometric monogram badges, razor-thin hairline dividers, and Lucide vector icons—zero external images, photos, or CDN requests.

## Tone
Calm daylight precision — whisper-clean white surfaces, razor-thin 1px hairline dividers, and vivid coral, amber, and emerald gesture trays.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-swipe-actions-list-row · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
