---
name: "Private Cinema Lounge Booking Mini-App"
rounded: "full"
colors:
  obsidian_auditorium: "#0B090A"
  smoked_walnut: "#151214"
  velvet_slate: "#1E191C"
  oxblood_velvet: "#6B1D2F"
  warm_brass_amber: "#D9A15B"
  burnished_gold: "#E8B878"
  ivory_silk: "#F5EFE6"
  muted_linen: "#A69B95"
  emerald_ready: "#4F9D76"
  hairline_umber: "#2E262A"
typography:
  display_headings_suite_names_film_titles: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  body_copy_navigation_tabs_interactive_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  time_slots_prices_acoustic_specs_ticket_codes: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed responsive app shell with zero fake phone frames. Mobile (<768px): 16px horizontal gutters, 12px card rhythm, 72px bottom padding to clear the fixed bottom tab bar, minimum 44px touch targets on every button, tab, and slot pill. Tablet & Desktop (>=768px): 240px fixed left navigation rail (80px icon-plus-label rail at 768px–1023px), 24px–32px fluid main workspace gutters, and a 340px sticky right-hand Live Booking & Concessions Summary column at >=1120px."
radius: "16px rounded corners on architectural suite cards, hero frame, and digital pass cards; 12px on slot buttons, film poster frames, and concession cards; 9999px pill radius on filter chips, status badges, and bottom-sheet drag handles."
---

# Private Cinema Lounge Booking Mini-App — Design System

## Overview
A dark luxury, high-conversion boutique private cinema lounge booking and in-room concessions mini-app for [BRAND] in [CITY]. Features a true three-breakpoint responsive shell (mobile bottom tab bar and bottom sheets under 768px; tablet/desktop left navigation rail and persistent booking summary panel at 768px and above), curated themed private screening suites with live relative-day time-slot availability, an attachable fictional independent film catalog, an interactive craft popcorn and zero-proof mocktail ordering cart, and persistent digital QR check-in passes stored in localStorage.

- Audience: Couples planning date nights, film enthusiasts hosting small group screenings, and hospitality founders operating private screening lounges or boutique micro-cinemas.
- Tone: Intimate, tactile, quiet-luxury hospitality — concise cinema concierge copy with crisp acoustic and culinary details, never loud or promotional.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Auditorium** `#0B090A` — Primary full-viewport background and deep shadow anchor
- **Smoked Walnut** `#151214` — Primary card surfaces, left desktop rail, and mobile bottom sheet canvas
- **Velvet Slate** `#1E191C` — Nested control surfaces, inactive slot pills, and concession quantity steppers
- **Oxblood Velvet** `#6B1D2F` — Secondary jewel-tone accent for hero spotlight ribbon, active acoustic tags, and curated cinema badges
- **Warm Brass Amber** `#D9A15B` — Primary conversion CTA, active navigation indicator, selected time-slot border, and pass accents
- **Burnished Gold** `#E8B878` — Hover and active highlight for brass buttons and selected room diagram elements
- **Ivory Silk** `#F5EFE6` — High-contrast primary display titles and body text
- **Muted Linen** `#A69B95` — Secondary labels, runtime specs, room capacity captions, and ticket metadata
- **Emerald Ready** `#4F9D76` — Live open-slot availability indicator and confirmed reservation status pill
- **Hairline Umber** `#2E262A` — Subtle 1px structural dividers, card borders, and perforated ticket lines

## Typography
- **Display headings, suite names & film titles** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **Body copy, navigation tabs & interactive controls** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Time slots, prices, acoustic specs & ticket codes** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed responsive app shell with zero fake phone frames. Mobile (<768px): 16px horizontal gutters, 12px card rhythm, 72px bottom padding to clear the fixed bottom tab bar, minimum 44px touch targets on every button, tab, and slot pill. Tablet & Desktop (>=768px): 240px fixed left navigation rail (80px icon-plus-label rail at 768px–1023px), 24px–32px fluid main workspace gutters, and a 340px sticky right-hand Live Booking & Concessions Summary column at >=1120px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Three cohesive dark architectural interior photographs shot in a unified warm-2400K-amber-on-obsidian editorial palette (public/images/suite-atelier.webp, public/images/suite-salon.webp, public/images/suite-concessions.webp), paired with subtle bottom gradient scrims (#0B090A at 85% opacity) for crisp ivory typography legibility. Film catalog cards use original code-drawn geometric/cinematic SVG poster art (zero copyrighted film stills), suite details feature crisp vector architectural acoustic floorplans, and check-in tickets render deterministic code-drawn 21x21 SVG QR matrices.

## Shapes
- Border radius: 16px rounded corners on architectural suite cards, hero frame, and digital pass cards; 12px on slot buttons, film poster frames, and concession cards; 9999px pill radius on filter chips, status badges, and bottom-sheet drag handles. (token: `full`)

## Components
- Adaptive App Shell (Mobile Bottom Tabs & Desktop Rail) (Never wrapped in a fake phone bezel or narrow desktop container. Below 768px: sticky 56px top bar (brand crest, city pill, sound toggle, quick cart pill) + fixed bottom tab bar (4 equal columns, 64px height with safe-area bottom inset, frosted #151214/92 backdrop-blur, 1px #2E262A top border, warm brass active icon/label). At 768px–1023px: compact left rail + single-column content + floating booking summary bar. At >=1024px: 240px fixed left navigation rail + fluid center workspace + sticky 340px right-hand Live Booking & Concessions Summary panel.)
- Editorial Screening Spotlight Hero (Full-width rounded-2xl photographic card (min-height 240px mobile, 280px desktop) inside the main workspace with deep obsidian-to-transparent left/bottom scrim, oxblood accent vertical accent hairline, and clean breathing room. No marketing walls of text — the interactive suite selector begins immediately below the fold line.)
- Interactive Suite Filter & Curated Room Grid (Responsive 1-column stack on mobile (<768px) and 2-column architectural card grid on tablet/desktop (>=768px). Clicking any card selects that suite immediately, clamping guest count to its max capacity and updating the live time-slot availability grid below.)
- Live Relative-Day Time-Slot Picker & Session Configurator (Smoked Walnut (#151214) bordered panel with 2-column time-slot grid on mobile and 3-column grid on tablet/desktop, generous 48px+ tap targets, and clean tabular price preview.)
- Live Booking Summary Rail & Mobile Bottom Sheet (Sticky 340px right-hand card on desktop (>=1120px). On mobile & compact tablet (<1120px), docks cleanly above the bottom tab bar as a sleek floating dark brass summary pill showing selected suite, slot, and total price with an 'Review & Book' button that opens the full interactive slide-up bottom sheet.)
- Curated Independent Film Catalog & Mood Filter (Search + horizontal filter bar at top, followed by a 1-column horizontal-poster card stack on mobile and a 2-column or 3-column editorial poster grid on tablet/desktop, alongside the persistent desktop Booking Summary Rail.)

## Do's and Don'ts
- Don't: Never wrap the app in a fake phone bezel, device mockup frame, notch chrome, or artificially narrow fixed-width column on desktop — the viewport itself IS the responsive application.
- Don't: Never hardcode calendar years (such as 2024, 2025, 2026, or 2027) or absolute calendar dates anywhere in the schedule, tickets, film metadata, or footer; use relative labels ('Tonight', 'Tomorrow', 'Fri Eve', 'Sat Eve').
- Don't: Never use real cinema chains, real film studios, real projection hardware trademarks, real streaming brands, copyrighted film titles, or real directors.
- Don't: Never load external CDN scripts, stylesheets, Google Fonts, or hotlinked images; every font and image must be local in the Vite bundle or public/images/.
- Don't: Never add backend code, server API routes, real payment processing, or forms that submit to external endpoints; persist all state purely via browser localStorage.
- Don't: Never leave the initial viewport empty on load; pre-populate suites, films, concessions, and realistic seeded bookings from src/content.ts.
- Don't: Never hide sections with clip-path or opacity: 0 waiting on IntersectionObserver triggers; keep primary content visible immediately on render.
- Don't: Never ship source maps in dist/, never allow horizontal overflow at 390x844 mobile or 1440x900 desktop, and never mention VibeFather inside the app copy except an optional subtle [CREDIT] link.

## Motion
- View transitions between Suites, Films, Lounge Bar, and My Passes use a crisp 180ms opacity + 6px vertical settle transition without hiding content behind scroll observers.
- Tactile press detent (scale 0.98 over 120ms cubic-bezier(0.22, 1, 0.36, 1)) on time-slot pills, suite cards, quantity steppers, and primary brass CTA buttons.
- Mobile booking summary and suite detail drawers slide smoothly from the bottom over a 240ms backdrop blur scrim with Escape key and backdrop click dismissal.
- Warm amber hairline border glow (box-shadow 0 0 0 1px #D9A15B, 0 8px 24px rgba(217,161,91,0.14)) highlights the currently active suite and selected time slot.
- All transitions and subtle pulses respect @media (prefers-reduced-motion: reduce) by collapsing cleanly to instant state updates.

## Imagery
Three cohesive dark architectural interior photographs shot in a unified warm-2400K-amber-on-obsidian editorial palette (public/images/suite-atelier.webp, public/images/suite-salon.webp, public/images/suite-concessions.webp), paired with subtle bottom gradient scrims (#0B090A at 85% opacity) for crisp ivory typography legibility. Film catalog cards use original code-drawn geometric/cinematic SVG poster art (zero copyrighted film stills), suite details feature crisp vector architectural acoustic floorplans, and check-in tickets render deterministic code-drawn 21x21 SVG QR matrices.

## Tone
Intimate, tactile, quiet-luxury hospitality — concise cinema concierge copy with crisp acoustic and culinary details, never loud or promotional.

---
— Prompt by VibeFather · https://vibefather.ai/t/private-cinema-lounge-booking-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
