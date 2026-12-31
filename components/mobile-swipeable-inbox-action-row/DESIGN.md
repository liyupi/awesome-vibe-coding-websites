---
name: "Mobile Swipeable Inbox Action Row"
rounded: "full"
colors:
  pure_studio_white: "#FFFFFF"
  warm_rag_paper: "#FAF8F4"
  pressed_linen_surface: "#FFFEFC"
  warm_sand_hairline: "#E6DFD3"
  espresso_charcoal_ink: "#1C1917"
  stone_graphite_muted: "#78716C"
  ochre_amber_pin: "#D97706"
  botanical_sage_archive: "#15803D"
  dusk_indigo_snooze: "#4F46E5"
  vermilion_delete: "#DC2626"
typography:
  inbox_title_sender_names_message_subjects_preview_snippets_action_reveal_labels_and_undo_toast: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  relative_timestamps_2m_14m_38m_1h_3h_message_counters_threshold_telemetry_and_copyable_tsx_css_code_viewer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Optically centered zero-chrome crisp-white studio stage (min-h-[100dvh] w-full flex items-center justify-center p-4 py-8 overflow-x-hidden) with zero outer navbar, hero headline, sidebar, or visible footer. Standalone warm-paper inbox stack measures w-[min(412px,calc(100vw-32px))] with crisp 16px horizontal padding inside the card header, 5 generous 76px-tall touchable swipe rows with 14px internal padding and >=44px touch targets, a cleanly integrated Undo toast slot centered beneath the stack, and strict 0px horizontal overflow at both 390x844 mobile and 1440x900 desktop."
radius: "28px tactile warm-paper card enclosure (rounded-[28px]), 16px rounded card edge on the actively dragged foreground row so it lifts cleanly off the colored reveal rail, 12px squircle warm-toned sender monogram avatars, full pill (9999px) filter chips, category tags, Undo toast pill, and bottom-right Controls/Code floating trigger, and 18px upward popovers."
---

# Mobile Swipeable Inbox Action Row — Design System

## Overview
A pure zero-chrome standalone Mobile Dual-Threshold Swipeable Inbox Action Row stack component for [BRAND] ('[INBOX_TITLE]') centered cleanly on a crisp-white minimalist studio canvas (#FFFFFF). Five warm-paper tactile message rows support bidirectional Pointer Event swiping with logarithmic rubber-band spring resistance, two-stage progressive threshold color reveals (right: [STAGE1_RIGHT_LABEL] -> [STAGE2_RIGHT_LABEL]; left: [STAGE1_LEFT_LABEL] -> Delete) with snapping icon scale pops, smooth height-collapse dismissal, and an instant floating Undo toast pill — paired with ONE compact collapsed floating Controls & Code pill strictly at fixed bottom-4 right-4 tagged with data-vf-stage-chrome.

- Audience: Design engineers, mobile interaction designers, and frontend developers building native-feeling swipe-to-triage list gestures, rubber-band spring rows, and tactile warm-paper UI components in React, TypeScript, and Tailwind CSS.
- Tone: Minimalist tactile warm-paper stationery precision — crisp off-white linen cards on a pure white studio stage, calibrated semantic action hues, weighty spring mechanics, and zero visual clutter.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Pure Studio White** `#FFFFFF` — Pure crisp-white zero-chrome full-viewport minimalist studio canvas
- **Warm Rag Paper** `#FAF8F4` — Standalone tactile inbox stack outer housing, header strip, and subtle footer tint
- **Pressed Linen Surface** `#FFFEFC` — Individual foreground swipeable message row cards resting over the action rails
- **Warm Sand Hairline** `#E6DFD3` — 1px outer chassis border, delicate row separators, and subtle pill outlines
- **Espresso Charcoal Ink** `#1C1917` — Primary sender names, inbox title, unread subject lines, and Undo toast body
- **Stone Graphite Muted** `#78716C` — Message preview snippets, relative timestamps ('2m', '14m', '1h'), and gesture legend
- **Ochre Amber Pin** `#D97706` — Right-swipe Stage 1 ([STAGE1_RIGHT_LABEL]) reveal rail, pinned ribbon badge, and unread dot
- **Botanical Sage Archive** `#15803D` — Right-swipe Stage 2 ([STAGE2_RIGHT_LABEL]) deep threshold reveal rail and completion badge
- **Dusk Indigo Snooze** `#4F46E5` — Left-swipe Stage 1 ([STAGE1_LEFT_LABEL]) reveal rail and snoozed count pill
- **Vermilion Delete** `#DC2626` — Left-swipe Stage 2 (Delete) destructive deep threshold reveal rail

## Typography
- **Inbox title, sender names, message subjects, preview snippets, action reveal labels, and Undo toast** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Relative timestamps ('2m', '14m', '38m', '1h', '3h'), message counters, threshold telemetry, and copyable TSX/CSS code viewer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Optically centered zero-chrome crisp-white studio stage (min-h-[100dvh] w-full flex items-center justify-center p-4 py-8 overflow-x-hidden) with zero outer navbar, hero headline, sidebar, or visible footer. Standalone warm-paper inbox stack measures w-[min(412px,calc(100vw-32px))] with crisp 16px horizontal padding inside the card header, 5 generous 76px-tall touchable swipe rows with 14px internal padding and >=44px touch targets, a cleanly integrated Undo toast slot centered beneath the stack, and strict 0px horizontal overflow at both 390x844 mobile and 1440x900 desktop.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-drawn warm-paper editorial UI craft with zero external image requests. Combines a custom [BRAND] geometric folded-envelope mark SVG, warm muted duotone squircle sender monograms (terracotta, sage, slate-blue, ochre, plum), subtle paper-grain top rim highlight, crisp Lucide 1.75px stroke icons, and a minimal SVG botanical stamp for the Inbox Zero state.

## Shapes
- Border radius: 28px tactile warm-paper card enclosure (rounded-[28px]), 16px rounded card edge on the actively dragged foreground row so it lifts cleanly off the colored reveal rail, 12px squircle warm-toned sender monogram avatars, full pill (9999px) filter chips, category tags, Undo toast pill, and bottom-right Controls/Code floating trigger, and 18px upward popovers. (token: `full`)

## Components
- Zero-Chrome Pure White Studio Stage (min-h-[100dvh] w-full overflow-x-hidden bg-[#FFFFFF] flex flex-col items-center justify-center p-4 py-8 relative.)
- Standalone Dual-Threshold Swipeable Inbox Stack (w-[min(412px,calc(100vw-32px))] rounded-[28px] bg-[#FAF8F4] border border-[#E6DFD3] shadow-[0_24px_64px_-22px_rgba(28,25,23,0.12),inset_0_1px_0_rgba(255,255,255,0.9)] overflow-hidden flex flex-col.)
- Collapsed Bottom-Right Controls & Code Corner Pill (fixed bottom-4 right-4 z-50 flex flex-col items-end gap-2 with data-vf-stage-chrome. Popovers constrain to min(344px, calc(100vw - 32px)) for Controls and min(440px, calc(100vw - 32px)) for Code, max-h-[72dvh] overflow-y-auto, strict 0px horizontal overflow at 390x844 mobile.)

## Do's and Don'ts
- Don't: Do NOT render any outer page navbar, hero headline, marketing description, left/right sidebar, or visible page footer outside the standalone warm-paper swipeable inbox card on the #FFFFFF canvas.
- Don't: Do NOT open the Controls or Code drawer by default on initial load; keep them collapsed inside the compact bottom-4 right-4 floating pill, and ALWAYS place the data-vf-stage-chrome attribute on that floating wrapper and its open popovers, keeping [CREDIT] ('Template by VibeFather') tucked strictly at the bottom of the Controls drawer.
- Don't: Do NOT draw a commercial smartphone bezel, hardware frame, notch, Dynamic Island, or mobile OS status bar around the component.
- Don't: Do NOT render calendar years (e.g. 2024, 2025, 2026, 2027), full calendar dates, or month/day strings (e.g. 'Oct 14', 'Dec 30') anywhere in the interface — use ONLY short relative durations ('2m', '14m', '38m', '1h', '3h').
- Don't: Do NOT use any real mail, messaging, or OS brand names (no Apple, iOS, Gmail, Outlook, Superhuman, Hey, Spark, WhatsApp, Slack, etc.).
- Don't: Do NOT let the initial showcase peek on Row 2 cause clipped/garbled text or awkward wrapping at 390px mobile width; ensure text truncates cleanly with ellipsis and that the revealed Archive icon and label fit comfortably inside the 104px exposed rail.
- Don't: Do NOT make external network requests, load CDN fonts or scripts, emit source maps in dist/, or leave any horizontal overflow at 390x844 mobile or 1440x900 desktop.

## Motion
- Horizontal drag tracks pointer displacement 1:1 up to 180px, then applies smooth logarithmic rubber-band resistance while subtly lifting the shifted foreground card edge with an ambient elevation shadow.
- Crossing the Stage 1 threshold (default 60px) snaps the revealed action icon with an elastic overshoot pop (scale 0.72 -> 1.28 -> 1.04) and smooth opacity fade-in of the action label.
- Crossing the Stage 2 threshold (default 148px) smoothly crossfades the action rail hue (Ochre -> Botanical Sage on right; Dusk Indigo -> Vermilion on left), fires a secondary tactile detent pulse, and swaps the action icon with a crisp spring bounce.
- Releasing past a dismissive threshold slides the foreground row cleanly off-axis (220ms cubic-bezier(0.22, 1, 0.36, 1)) followed immediately by a buttery 260ms height-and-margin collapse so remaining rows glide upward without layout jank.
- Triggering Undo smoothly pops the row back into its exact original list index via a 280ms height-expand and fade-in spring while dismissing the floating Undo toast pill.
- All swipe springs, detent pops, height collapses, and Auto-Swipe Demo motions respect prefers-reduced-motion: reduce with clean immediate state updates.

## Imagery
100% pure code-drawn warm-paper editorial UI craft with zero external image requests. Combines a custom [BRAND] geometric folded-envelope mark SVG, warm muted duotone squircle sender monograms (terracotta, sage, slate-blue, ochre, plum), subtle paper-grain top rim highlight, crisp Lucide 1.75px stroke icons, and a minimal SVG botanical stamp for the Inbox Zero state.

## Tone
Minimalist tactile warm-paper stationery precision — crisp off-white linen cards on a pure white studio stage, calibrated semantic action hues, weighty spring mechanics, and zero visual clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-swipeable-inbox-action-row · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
