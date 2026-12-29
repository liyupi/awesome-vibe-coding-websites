---
name: "Bowling Alley Lane Booking Mini-App"
rounded: "full"
colors:
  midnight_alley_indigo: "#11131C"
  smoked_velvet_booth: "#1A1E2D"
  warm_pin_ivory: "#FAF4E6"
  chrome_booth_slate: "#9AA3BA"
  maraschino_neon_coral: "#FF4D6D"
  arcade_marquee_amber: "#FFB703"
  electric_pinball_teal: "#2EE6C5"
  lane_wood_charcoal: "#262C40"
typography:
  retro_marquee_wordmark_screen_headings_lane_zone_titles_and_bold_ctas: { family: "Space Grotesk", weights: [500, 600, 700] }
  bowler_profiles_snack_descriptions_split_pay_notes_and_helper_hints: { family: "Inter", weights: [400, 500, 600] }
  10_frame_scoreboard_digits_x_spare_marks_us_shoe_sizes_ball_weights_prices_and_split_shares: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "Crisp 4px playful dark grid inside the 390px mobile viewport: 16px horizontal gutters, 12px card rhythm, 14px card inner padding, subtle 1px `#FAF4E6/10` chrome borders, and >=44px touch targets on every alley bay, shoe-size chip, roll simulator button, snack stepper, and bottom nav item. On desktop (>640px), generous 36px viewport padding centering a 410px synchronized lounge overview rail and a 390px minimalist architectural mobile viewport shell separated by 52px."
radius: "18px on dark velvet lounge cards, alley map frame, and scoreboard shell, 12px on shoe-size chips, pin buttons, and snack cards, 9999px on zone filters, strike/spare pills, and paid status toggles, 22px top radius on bowler edit sheets, and 36px crisp outer corner radius on the desktop architectural mobile shell."
---

# Bowling Alley Lane Booking Mini-App — Design System

## Overview
Build [BRAND], a mobile-first boutique bowling lounge lane booking, bowler shoe-size & ball-weight selector, live 10-frame scoreboard simulator, lane-side snack platter cart, and split-pay checkout mini-app for [LOUNGE_HALL] at [LANE_RATE] hourly lanes, [SHOE_FEE] house shoes, and live [NIGHT_VIBE] lounge ambiance. At viewports <=640px it renders 100% edge-to-edge as a native mobile mini-program with zero outer chrome; on desktop (>640px) it pairs a clean minimalist architectural mobile viewport shell with a synchronized retro lounge overview rail. Selected alley bays, bowler shoe/ball roster, live 10-frame strike/spare scores, snack platter quantities, and per-player split-pay settlements all persist in localStorage with zero backend calls.

- Audience: Groups booking Friday-night bowling lanes and splitting bills, boutique bowling lounges modernizing lane-side ordering and scorekeeping, and lovers of playful retro-dark mobile UI.
- Tone: Playful mid-century retro arcade, warm dark-mode lounge glow, kinetic neon scoreboard charm, social and effortless in dim light.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Midnight Alley Indigo** `#11131C` — Primary rich retro-dark mobile canvas and neon lounge desktop studio backdrop
- **Smoked Velvet Booth** `#1A1E2D` — Elevated dark lane cards, scoreboard frame, snack tiles, and split-pay receipt surfaces
- **Warm Pin Ivory** `#FAF4E6` — High-contrast headings, player names, retro scoreboard digits, and WCAG AAA dark-mode body text
- **Chrome Booth Slate** `#9AA3BA` — Secondary shoe sizes, frame captions, platter ingredients, and inactive bottom tab labels
- **Maraschino Neon Coral** `#FF4D6D` — Playful retro primary CTA accent, strike callouts, VIP Lounge highlights, and live checkout badge
- **Arcade Marquee Amber** `#FFB703` — Selected alley lane glow, strike (X) score symbol, bowler leader crown, and warm maple lane accents
- **Electric Pinball Teal** `#2EE6C5` — Open alley lane indicators, spare (/) score badge, settled split-pay ticks, and active pass confirmation
- **Lane Wood Charcoal** `#262C40` — Subtle elevated borders, unselected shoe-size chips, and crisp 10-frame scoreboard cell dividers

## Typography
- **Retro marquee wordmark, screen headings, lane zone titles, and bold CTAs** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Bowler profiles, snack descriptions, split-pay notes, and helper hints** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **10-frame scoreboard digits, X/spare marks, US shoe sizes, ball weights, prices, and split shares** — JetBrains Mono (OFL), weights 500/600/700. Self-host the font files.

## Layout
- Spacing system: Crisp 4px playful dark grid inside the 390px mobile viewport: 16px horizontal gutters, 12px card rhythm, 14px card inner padding, subtle 1px `#FAF4E6/10` chrome borders, and >=44px touch targets on every alley bay, shoe-size chip, roll simulator button, snack stepper, and bottom nav item. On desktop (>640px), generous 36px viewport padding centering a 410px synchronized lounge overview rail and a 390px minimalist architectural mobile viewport shell separated by 52px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% custom code-drawn retro vector SVG graphics and Lucide icons with zero external image fetches. Includes a vintage bowling-pin & chevron neon crest for [BRAND], an interactive 8-lane top-down SVG bowling alley map with maple chevron arrows and Regular/Bumper/VIP zones, an interactive animated 10-pin triangle deck SVG on the scoreboard, playful colorful bowler avatar badges, retro vector diner snack icons, and a deterministic high-contrast SVG lane check-in QR pass.

## Shapes
- Border radius: 18px on dark velvet lounge cards, alley map frame, and scoreboard shell, 12px on shoe-size chips, pin buttons, and snack cards, 9999px on zone filters, strike/spare pills, and paid status toggles, 22px top radius on bowler edit sheets, and 36px crisp outer corner radius on the desktop architectural mobile shell. (token: `full`)

## Components
- Responsive Mobile Shell & Desktop Architectural Showcase (Mobile <=640px: full-viewport flex column with 58px sticky dark top bar, independently scrollable view area, and 68px fixed dark bottom tab bar. Desktop >640px: centered max-w-[980px] min-h-screen flex items-center justify-center gap-12 px-8 py-6 fitting cleanly inside 1440x900.)
- Sticky Retro Lounge Top Bar & Active Lane Pill (58px sticky dark header (bg-[#11131C]/92 backdrop-blur-md border-b border-[#FAF4E6]/10) with zero text wrap at 390px.)
- Visual Alley Lane Map, Slot Picker & Shoe Selector (#/lanes) (Zone filter pills, 205px clickable SVG alley floorplan with legend, horizontal relative slot pills, and compact expandable bowler shoe/ball roster cards.)
- Live 10-Frame Scoreboard Simulator & SVG Pin Deck (#/score) (Turn header + 96px SVG 10-pin deck card, scrollable-free or compact 2-row 5+5 retro 10-frame grid (zero horizontal overflow at 390px!), bowler leaderboard pills, and >=48px roll control keypad.)
- Lane-Side Retro Diner Snack Platter Cart (#/snacks) (Category filter pills, 12px-spaced dark velvet snack cards (rounded-[18px], p-3.5) with crisp SVG food icons, and floating bottom cart summary dock.)
- Split-Pay Group Checkout & Retro Lane Check-In Pass (#/checkout) (Itemized dark receipt card, split-mode segmented switcher, per-bowler settlement checklist with progress bar, confirm CTA, and crisp SVG QR lane pass card.)

## Do's and Don'ts
- Don't: Do NOT use any real bowling alley chains, bowling ball manufacturers, commercial soda or beer brands, or arcade trademarks; keep every lounge, lane, bowler, and platter 100% fictional.
- Don't: Do NOT make any external network requests, CDN font links, external image fetches, or backend API calls; bundle everything locally and persist state in localStorage.
- Don't: Do NOT draw a fake commercial smartphone bezel, notch, Dynamic Island, side buttons, or hardware brand logo on the desktop showcase shell; use a clean minimalist architectural viewport container on desktop and render 100% edge-to-edge with zero outer chrome at <=640px.
- Don't: Do NOT display any calendar years, calendar dates, or copyright years anywhere in the UI (use only relative time labels like 'Now +15m', 'Tonight 19:00', 'Tomorrow 14:00').
- Don't: Do NOT emit source maps in dist/ or cause any horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT mention VibeFather anywhere inside the app content other than the optional [CREDIT] attribution.

## Motion
- Selecting an alley bay on the top-down SVG bowling map ignites an Arcade Marquee Amber lane rail glow over 200ms cubic-bezier(0.22, 1, 0.36, 1) and pulses the pin deck.
- Rolling a Strike (X) or Spare (/) on the live scoreboard drops the knocked pins on the SVG 10-pin triangle in 220ms and pops a playful Marquee Amber or Pinball Teal celebration badge.
- Adding lane-side snack platters pops the tabular cart counter and updates the live per-bowler split share cleanly over 180ms.
- Toggling a bowler's Paid/Pending chip on #/checkout fills the Electric Pinball Teal settlement bar over 220ms.
- All neon pulses, pin drops, and view transitions honor prefers-reduced-motion: reduce.

## Imagery
100% custom code-drawn retro vector SVG graphics and Lucide icons with zero external image fetches. Includes a vintage bowling-pin & chevron neon crest for [BRAND], an interactive 8-lane top-down SVG bowling alley map with maple chevron arrows and Regular/Bumper/VIP zones, an interactive animated 10-pin triangle deck SVG on the scoreboard, playful colorful bowler avatar badges, retro vector diner snack icons, and a deterministic high-contrast SVG lane check-in QR pass.

## Tone
Playful mid-century retro arcade, warm dark-mode lounge glow, kinetic neon scoreboard charm, social and effortless in dim light.

---
— Prompt by VibeFather · https://vibefather.ai/t/bowling-alley-lane-booking-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
