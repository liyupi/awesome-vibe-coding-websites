---
name: "Pilates Reformer Class Booking Mini-App"
rounded: "full"
colors:
  warm_paper_linen: "#F6F2EB"
  alabaster_card: "#FCFBF8"
  honed_travertine: "#ECE5D8"
  botanical_sage: "#4A6352"
  deep_moss: "#394E40"
  fired_terracotta: "#B96446"
  soft_clay_tint: "#F4E4DC"
  espresso_ink: "#1F1B18"
  warm_stone_ink: "#635B53"
  sand_hairline: "#DFD7C8"
typography:
  editorial_display_headlines_studio_titles_posture_score: { family: "Newsreader", weights: [400, 500, 600] }
  body_copy_class_titles_filter_pills_buttons: { family: "DM Sans", weights: [400, 500, 600, 700] }
  class_times_reformer_ids_credit_counts_alignment_metrics: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "Full-bleed responsive app shell with zero fake phone bezels. Mobile (<768px): 16px horizontal padding, 12px vertical rhythm, 76px bottom clearance above the fixed bottom tab bar, minimum 44px touch targets on every weekday chip, class action, and reformer carriage button. Tablet & Desktop (>=768px): 248px fixed left navigation rail (84px compact rail at 768px–1023px), 24px–32px fluid workspace gutters, and a 340px sticky right-hand Studio Booking & Credits Summary column at >=1120px."
radius: "18px rounded architectural corners on photographic hero frames and the interactive studio floorplan stage; 14px on class schedule rows, instructor cards, and credit packs; 10px on reformer carriage spots; 9999px pill radius on weekday chips, discipline filters, and status badges."
---

# Pilates Reformer Class Booking Mini-App — Design System

## Overview
A serene, warm-paper minimal editorial Pilates reformer studio class booking and posture wellness mini-app for [BRAND] in [NEIGHBORHOOD]. Built with a true three-breakpoint responsive app shell (mobile bottom tab bar and slide-up sheets under 768px; tablet/desktop left navigation rail and persistent booking summary rail at 768px and above), relative-weekday live schedule filtering, an interactive 8-reformer architectural studio floorplan spot picker, instructor bios, an interactive 5-axis SVG posture self-assessment radar chart, and class-pack credit balance with waitlist management persisted in localStorage.

- Audience: Boutique Pilates members booking weekly reformer spots, wellness enthusiasts tracking posture and mobility alignment, and independent studio founders launching a calm modern booking experience.
- Tone: Calm, architectural, grounded editorial wellness — warm human guidance with precise movement cues and zero aggressive fitness hype.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Paper Linen** `#F6F2EB` — Primary full-viewport sunlit editorial canvas
- **Alabaster Card** `#FCFBF8` — Elevated schedule cards, interactive reformer floorplan container, and posture panels
- **Honed Travertine** `#ECE5D8` — Nested pill tracks, inactive weekday chips, and subtle surface elevation
- **Botanical Sage** `#4A6352` — Primary conversion CTA, selected reformer carriage, active nav indicator, and open spot accent
- **Deep Moss** `#394E40` — Hover and pressed state for primary sage buttons and active floorplan rings
- **Fired Terracotta** `#B96446` — Secondary warm accent for hero discipline tag, waitlist toggle, posture target line, and credit pack callout
- **Soft Clay Tint** `#F4E4DC` — Delicate wash for waitlist badges, prenatal/tower tags, and posture focus callouts
- **Espresso Ink** `#1F1B18` — High-contrast primary editorial headings and body text
- **Warm Stone Ink** `#635B53` — Secondary metadata, instructor notes, durations, and subtle captions
- **Sand Hairline** `#DFD7C8` — 1px architectural rules, card borders, and floorplan wall outlines

## Typography
- **Editorial display headlines, studio titles & posture score** — Newsreader (OFL), weights 400/500/600. Self-host the font files.
- **Body copy, class titles, filter pills & buttons** — DM Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Class times, reformer IDs, credit counts & alignment metrics** — IBM Plex Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full-bleed responsive app shell with zero fake phone bezels. Mobile (<768px): 16px horizontal padding, 12px vertical rhythm, 76px bottom clearance above the fixed bottom tab bar, minimum 44px touch targets on every weekday chip, class action, and reformer carriage button. Tablet & Desktop (>=768px): 248px fixed left navigation rail (84px compact rail at 768px–1023px), 24px–32px fluid workspace gutters, and a 340px sticky right-hand Studio Booking & Credits Summary column at >=1120px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Three cohesive sunlit warm-paper architectural studio photographs shot in matching morning daylight (public/images/studio-floor.webp, public/images/tower-alcove.webp, public/images/sanctuary-lounge.webp) with delicate bottom tonal gradients for effortless reading contrast. The interactive 8-reformer floorplan and 5-axis posture radar chart are rendered as crisp, scalable inline React SVG architecture diagrams.

## Shapes
- Border radius: 18px rounded architectural corners on photographic hero frames and the interactive studio floorplan stage; 14px on class schedule rows, instructor cards, and credit packs; 10px on reformer carriage spots; 9999px pill radius on weekday chips, discipline filters, and status badges. (token: `full`)

## Components
- Adaptive Studio Shell (Mobile Bottom Tabs & Desktop Rail) (Never placed inside a fake phone frame or narrow desktop box. Below 768px: sticky 56px warm-paper header (#F6F2EB/95 backdrop-blur, 1px #DFD7C8 border) + fixed bottom tab bar (4 equal destinations, 64px height + safe-area inset, crisp sage active indicator). At 768px–1023px: compact left rail + spacious main workspace. At >=1024px: 248px editorial left navigation rail + fluid center workspace + sticky 340px right-hand Live Booking & Credit Summary rail.)
- Sunlit Studio Spotlight Hero (Full-width rounded-2xl sunlit photograph (230px height on mobile, 270px on desktop) with soft warm-espresso lower-left readability gradient so ivory/alabaster text maintains high contrast while keeping the oak reformers and arched windows luminous and clear.)
- Relative Weekday Strip & Discipline Filter Bar (Clean single-row horizontal scroll chips on mobile (minimum 44px height) and wrapped editorial filter bar on desktop inside #FCFBF8 card framing.)
- Live Class Timetable Cards & Instant Waitlist Controls (Clean vertical list of Alabaster (#FCFBF8) bordered editorial cards on mobile and tablet; generous spacious timetable rows with aligned time rail, middle details, and right-aligned availability & CTA controls on desktop.)
- Interactive 8-Reformer Architectural Spot Picker (Centered architectural blueprint card (#FCFBF8 with subtle grid paper rules) with legend pills above and spot detail + instant confirmation bar below (and synced live with the desktop right-hand summary rail). Minimum 48px clickable hit areas for every reformer on mobile.)
- Guided Posture Self-Assessment & Live SVG Radar Chart (Responsive 1-column stack on mobile (live radar chart above compact sliders so visual feedback is immediate) and balanced 2-column editorial studio card on tablet/desktop.)

## Do's and Don'ts
- Don't: Never wrap the app in a fake phone bezel, device shell, notch bar, or narrow fixed mobile container on desktop — the browser viewport itself IS the responsive app.
- Don't: Never hardcode calendar years (such as 2024, 2025, 2026, or 2027) or absolute numeric calendar dates (like 'May 14') anywhere in the timetable, passes, posture logs, or footer; always use relative weekday labels ('Mon'–'Sun', 'Today') and sequential check-in labels.
- Don't: Never use real Pilates franchise brands, real fitness studios, real reformer equipment trademarks, or third-party booking software names.
- Don't: Never load external CDN scripts, stylesheets, Google Fonts, or hotlinked images; every font and image must be local inside the Vite bundle or public/images/.
- Don't: Never add backend code, real payment gateways, or forms that submit to external servers; persist all credits, bookings, waitlists, and posture snapshots locally in browser localStorage.
- Don't: Never render an empty first screen; pre-populate the weekly schedule, 8 reformer statuses, 7 initial class credits, 2 upcoming bookings, 1 waitlist item, and an initial posture check-in from src/content.ts.
- Don't: Never hide sections with clip-path or opacity: 0 waiting on IntersectionObserver triggers; keep all primary content visible immediately.
- Don't: Never ship source maps in dist/, never allow horizontal overflow at 390x844 mobile or 1440x900 desktop, and never mention VibeFather inside the app copy except an optional subtle [CREDIT] link.

## Motion
- View switches between Classes, Studio Map, Posture, and Credits use a gentle 180ms opacity + 5px vertical ease-out settle with zero opacity-0 scroll gating.
- Reformer carriages on the studio floorplan respond with a tactile 130ms scale(0.97) press detent and smooth fill transition to Botanical Sage (#4A6352).
- SVG Posture Radar polygon vertices interpolate smoothly over 220ms cubic-bezier(0.22, 1, 0.36, 1) as members drag the five alignment sliders.
- Mobile booking & quick-reformer sheets glide upward over a 220ms warm-translucent backdrop scrim with Escape and backdrop dismissal.
- Every transition and slider animation honors @media (prefers-reduced-motion: reduce) by reverting cleanly to instant updates.

## Imagery
Three cohesive sunlit warm-paper architectural studio photographs shot in matching morning daylight (public/images/studio-floor.webp, public/images/tower-alcove.webp, public/images/sanctuary-lounge.webp) with delicate bottom tonal gradients for effortless reading contrast. The interactive 8-reformer floorplan and 5-axis posture radar chart are rendered as crisp, scalable inline React SVG architecture diagrams.

## Tone
Calm, architectural, grounded editorial wellness — warm human guidance with precise movement cues and zero aggressive fitness hype.

---
— Prompt by VibeFather · https://vibefather.ai/t/pilates-reformer-class-booking-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
