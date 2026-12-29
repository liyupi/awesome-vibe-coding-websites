---
name: "Karaoke Private Room Book Mini-App"
rounded: "full"
colors:
  midnight_soundstage: "#070810"
  smoked_glass_panel: "#121424"
  acoustic_baffle_slate: "#1C2038"
  luminous_lyric_white: "#F5F7FF"
  studio_mist: "#98A2C4"
  neon_magenta_pulse: "#FF2E97"
  electric_cyan_halo: "#1CE5FF"
  warm_vinyl_amber: "#FFB020"
typography:
  lounge_brand_mark_suite_titles_active_song_headers_and_primary_action_labels: { family: "Space Grotesk", weights: [500, 600, 700] }
  room_descriptions_track_artist_lines_snack_ingredients_and_helper_captions: { family: "Inter", weights: [400, 500, 600] }
  semitone_key_shift_2_st_reverb_timer_countdowns_room_pins_and_split_bill_math: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "Tactile 4px mobile spacing inside the 390px viewport: 16px horizontal screen gutters, 12px vertical glass-card spacing, 14px card internal padding, and >=44px tap targets on every room card, lighting swatch, key/reverb stepper, platter button, and bottom nav tab. On desktop (>640px), generous 40px padding centering a 410px synchronized lounge control rail and a 390px dark glass mobile viewport shell separated by 52px."
radius: "20px on primary smoked-glass room cards and remote console decks, 14px on song queue rows and platter items, 9999px on lighting theme chips, genre pills, and split-bill badges, 24px top radius on add-track sheets, and 36px crisp outer radius on the desktop architectural viewport shell."
---

# Karaoke Private Room Book Mini-App — Design System

## Overview
Build [BRAND], a mobile-first neon-dark glass private karaoke and hi-fi listening lounge booking mini-app located at [DISTRICT], curated by sound host [SOUND_HOST], starting at [BASE_RATE] per suite hour with signature [SIGNATURE_PLATTER] bar service. At viewports <=640px it renders 100% edge-to-edge as a native mobile mini-program with zero outer bezel; on desktop (>640px) it presents a clean minimalist framed interactive mobile showcase beside a synchronized lounge overview rail. Core workflows include a room-capacity and live acoustic lighting theme selector, a phone song-queue controller with Key/Reverb sliders and a gesture-unlocked Web Audio API synth chord preview, a party snack platter cart, and a live group split-bill checkout pass — all persisted to localStorage with zero external network calls.

- Audience: Groups of friends reserving private singing suites, boutique karaoke and listening-bar operators, and hospitality or music-tech mobile UX teams.
- Tone: Sleek neon-dark nightlife hospitality, tactile smoked glass, hi-fi acoustic precision, energetic yet effortlessly legible in dim rooms.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Midnight Soundstage** `#070810` — Primary pitch-dark obsidian stage background for the mobile shell and desktop backdrop
- **Smoked Glass Panel** `#121424` — Translucent frosted dark glass cards, song deck panels, and checkout drawers with 1px inner sheen
- **Acoustic Baffle Slate** `#1C2038` — Recessed slider tracks, song queue items, platter stepper wells, and inactive filter chips
- **Luminous Lyric White** `#F5F7FF` — Primary headings, song titles, split-bill amounts, and high-contrast WCAG AAA dark-mode copy
- **Studio Mist** `#98A2C4` — Secondary durations, capacity descriptions, acoustic specs, and muted bottom tab labels
- **Neon Magenta Pulse** `#FF2E97` — Primary glowing nightlife CTA, default Neon Pulse room lighting theme, and live peak bars
- **Electric Cyan Halo** `#1CE5FF` — Cyber Cyan lighting theme, Web Audio chord visualizer shimmer, and active semitone key badge
- **Warm Vinyl Amber** `#FFB020` — Vinyl Lounge lighting preset, popular platter badge, and warm reverb saturation highlight

## Typography
- **Lounge brand mark, suite titles, active song headers, and primary action labels** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Room descriptions, track artist lines, snack ingredients, and helper captions** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Semitone key shift (+2 st), reverb %, timer countdowns, room PINs, and split-bill math** — JetBrains Mono (OFL), weights 500/600/700. Self-host the font files.

## Layout
- Spacing system: Tactile 4px mobile spacing inside the 390px viewport: 16px horizontal screen gutters, 12px vertical glass-card spacing, 14px card internal padding, and >=44px tap targets on every room card, lighting swatch, key/reverb stepper, platter button, and bottom nav tab. On desktop (>640px), generous 40px padding centering a 410px synchronized lounge control rail and a 390px dark glass mobile viewport shell separated by 52px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% custom code-drawn neon-dark SVG graphics and Lucide icons with zero external images. Features a bespoke geometric acoustic-wave cube emblem for [BRAND], a rich interactive architectural SVG Private Vocal Booth visualizer showing cushioned seating, dual studio mics, sound-diffuser slats, and live color-shifting LED coves, animated SVG equalizer bars on the live song console, 6 stylized neon-glass SVG platter & mocktail icons, and a glowing deterministic SVG suite check-in pass matrix.

## Shapes
- Border radius: 20px on primary smoked-glass room cards and remote console decks, 14px on song queue rows and platter items, 9999px on lighting theme chips, genre pills, and split-bill badges, 24px top radius on add-track sheets, and 36px crisp outer radius on the desktop architectural viewport shell. (token: `full`)

## Components
- Responsive Mobile Shell & Desktop Architectural Showcase (Mobile <=640px: full-viewport flex column with sticky 58px smoked-glass header, independently scrollable screen, and fixed 68px glass bottom tab bar. Desktop >640px: centered max-w-[980px] min-h-screen flex items-center justify-center gap-12 px-8 py-6 cleanly fitting inside 1440x900.)
- Sticky Smoked-Glass Header & Audio Mute Control (58px sticky dark-glass header (bg-[#121424]/88 backdrop-blur-md border-b border-white/10) with crisp zero-wrap controls at 390px.)
- Room Capacity & Live Acoustic Lighting Theme Selector (#/rooms) (Top 172px interactive SVG acoustic booth card with floating lighting-preset bar, stacked smoked-glass capacity cards (rounded-[20px], p-4), compact horizontal slot chips, and bold full-width neon CTA.)
- Live Phone Song-Queue Controller & Web Audio Synth Preview (#/remote) (Elevated smoked-glass Now Playing + Web Audio Synth Preview deck, dual labeled acoustic sliders with JetBrains Mono readouts, stacked queue cards with >=44px icon controls, and slide-up track catalog sheet.)
- Party Snack Platter & Zero-Proof Bar Cart (#/snacks) (Horizontal category pill row, 12px-spaced smoked-glass platter rows with 52px custom vector badges and right-aligned steppers, plus a compact glass subtotal bar.)
- Group Split-Bill Checkout & Digital Suite Pass (#/split) (Itemized smoked-glass ledger card, prominent per-person Split-Bill card with oversized mono readout, confirm CTA, and glowing Suite Access Pass card.)

## Do's and Don'ts
- Don't: Do NOT use any real karaoke chains, streaming services, real song titles, real musicians, or trademarked beverage/hardware names; keep every venue, track, artist, and platter 100% fictional.
- Don't: Do NOT autoplay Web Audio on page load; initialize and resume AudioContext strictly inside explicit user click handlers (Preview Key Chord / Mute toggle) and synthesize everything procedurally with zero external audio files.
- Don't: Do NOT draw a fake commercial smartphone bezel, notch, Dynamic Island, or hardware brand logo on the desktop showcase shell; render a clean minimalist dark-glass architectural viewport on desktop and 100% edge-to-edge native mobile shell at <=640px.
- Don't: Do NOT display any calendar years, full dates, or copyright years anywhere in the UI (use only relative time labels like 'Walk-In +15m', 'Tonight 20:00', 'Late Night 23:00').
- Don't: Do NOT make external network requests, CDN font links, or emit source maps in dist/; ensure zero horizontal overflow at 390x844 mobile and 1440x900 desktop.
- Don't: Do NOT mention VibeFather anywhere inside the app content other than the optional [CREDIT] attribution.

## Motion
- Selecting an acoustic lighting theme smoothly cross-fades the SVG booth LED strip glow, ambient glass backdrop bloom, and active rim highlight over 280ms ease-out.
- Triggering Web Audio synth chord preview animates a 12-bar frequency equalizer ribbon across the console deck synced to the active key shift and reverb decay.
- Bumping a song to Up Next or toggling platter quantities triggers a crisp 160ms glow pulse and tabular total transition.
- Bottom tab indicator glides smoothly in 220ms cubic-bezier(0.22, 1, 0.36, 1) with subtle neon halo feedback.
- All ambient blooms, equalizer animations, and glow pulses strictly respect prefers-reduced-motion: reduce.

## Imagery
100% custom code-drawn neon-dark SVG graphics and Lucide icons with zero external images. Features a bespoke geometric acoustic-wave cube emblem for [BRAND], a rich interactive architectural SVG Private Vocal Booth visualizer showing cushioned seating, dual studio mics, sound-diffuser slats, and live color-shifting LED coves, animated SVG equalizer bars on the live song console, 6 stylized neon-glass SVG platter & mocktail icons, and a glowing deterministic SVG suite check-in pass matrix.

## Tone
Sleek neon-dark nightlife hospitality, tactile smoked glass, hi-fi acoustic precision, energetic yet effortlessly legible in dim rooms.

---
— Prompt by VibeFather · https://vibefather.ai/t/karaoke-private-room-book-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
