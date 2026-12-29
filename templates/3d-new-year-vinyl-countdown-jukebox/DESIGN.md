---
name: "3D New Year Vinyl Countdown Jukebox"
rounded: "full"
colors:
  warm_linen_paper: "#F5EFE4"
  toasted_cream_vellum: "#EAE0CF"
  oiled_american_walnut: "#4A2B18"
  espresso_mahogany_ink: "#211510"
  brushed_champagne_brass: "#C89B49"
  luminous_amber_glow: "#E6B85C"
  burgundy_wax_velvet: "#8E2B2A"
  warm_umber_slate: "#625144"
typography:
  warm_mid_century_optical_serif_for_brand_emblem_lp_sleeve_headlines_dedication_titles_and_2x_cover_artwork: { family: "Fraunces", weights: [500, 600, 700] }
  expressive_personal_handwriting_for_sender_signatures_and_heartfelt_lp_sleeve_dedications: { family: "Caveat", weights: [500, 600, 700] }
  crisp_modernist_sans_for_console_buttons_track_switcher_pills_atelier_form_inputs_and_mobile_sheets: { family: "DM Sans", weights: [400, 500, 600, 700] }
  tabular_monospace_for_dynamic_midnight_countdown_numerals_33_rpm_speed_indicator_track_time_and_webm_timer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh sunlit warm-linen 3D turntable & leaning LP sleeve stage with 16px desktop HUD inset (12px on 390px mobile), 52px warm-vellum top bar, centered bottom jukebox dock, 380px collapsible right-side Sleeve Atelier drawer, and >= 44px mobile touch targets."
radius: "14px warm-paper editorial rounding on HUD capsules, dedication card, and atelier drawer; 9999px brushed-brass hairline pills for track selectors and camera presets; 8px crisp corners on sleeve art previews and vinyl pressing swatches."
---

# 3D New Year Vinyl Countdown Jukebox — Design System

## Overview
Build a warm, tactile mid-century Three.js 3D New Year vinyl party jukebox and bespoke record-sleeve gifting studio ('[BRAND]') styled in Warm Linen Paper, Toasted Cream Vellum, Oiled American Walnut, Brushed Champagne Brass, Luminous Amber Glow, and Burgundy Wax Velvet, crafting an heirloom personalized record ('[SLEEVE_TITLE]') dedicated to '[RECIPIENT_NAME]' from '[SENDER_NAME]' ('[DEDICATION]'). Architect a clean modular TypeScript project with all editable defaults, trackliner notes, vinyl editions, and UI copy centralized in `src/content.ts`: (1) **Warm Mid-Century Walnut & Brushed-Brass 3D Turntable Stage with Leaning LP Sleeve** — set inside a sunlit-to-candlelit warm linen listening room on a softly grained cream-oak credenza, render a sculpted oiled-walnut turntable plinth (procedural Canvas2D walnut wood-grain albedo + bump texture, softly chamfered corners, brass isolation feet, recessed brushed-champagne-brass control deck with glowing amber vacuum-tube light domes, tactile pitch/volume rotary knobs, and softly illuminated analog VU bars), a machined weighted brushed-brass platter with subtle stroboscopic rim dots, a spinning champagne-marbled LP record (procedural marbled swirl + concentric micro-groove anisotropic radial specular shimmer + live Canvas2D center paper label reading `[BRAND]`, `[SLEEVE_TITLE]`, `MIDNIGHT EDITION · FIRST ISSUE`, `33⅓ RPM`, and `FOR [RECIPIENT_NAME]` — zero calendar years or dates), and an articulated brushed-brass S-shaped tonearm with gimbal mount, counterweight, cue lever, and ruby stylus cartridge; immediately beside the turntable on a sculpted walnut easel stands a crisp 3D square **Bespoke LP Record Sleeve** rendered via live high-DPI Canvas2D texture so both the spinning vinyl turntable and the illustrated paper jacket command the hero frame cleanly from frame one; (2) **Interactive Click-to-Drop Brass Tonearm, Groove Cueing & Glowing Reactive Equalizer Rings** — visitors can click directly on the 3D brass tonearm, tap the spinning LP, or click **`Drop Needle`** to smoothly pivot the tonearm from its brass armrest and lower the ruby stylus onto the selected track's groove band (triggering a crisp mechanical latch click, gentle stylus lead-in thump, warm vinyl surface crackle, and starting audio playback); clicking any of the 4 track bands or track selector buttons visibly glides the tonearm inward across the LP radius to that groove; concentric **3D Glowing Reactive Equalizer Rings** (layered warm champagne-gold luminous shader rings hovering around the brass platter rim and casting a warm amber glow onto the walnut deck) dance in real time to Web Audio `AnalyserNode` FFT frequency bands (falling back to a smooth harmonic amber breath when muted or paused so the stage always feels luminous and alive); (3) **Four Original Procedural Web Audio Synthesized Midnight Grooves (Zero External Audio Files)** — engineer a genuine musical polyphonic Web Audio synthesizer (`src/audio/vinylSynth.ts`) producing four distinct, warm, richly arranged midnight tracks entirely in code plus turntable foley (mechanical switch click, stylus drop thump, adjustable warm vinyl crackle/dust texture, and warm midnight chime bell): **`01 · Velvet Jazz`** (92 BPM smoky Rhodes-style FM electric piano maj7/min9 chords, warm plucked upright walking bass, soft brushed snare/ride whisper, lyrical muted brass lead), **`02 · Midnight Synthwave`** (108 BPM shimmering warm analog poly-arpeggios, lush detuned brassy pad chords, pulsing retro bassline, warm gated snare), **`03 · Champagne Lo-Fi`** (82 BPM tape-warm electric keys, gentle swung low-pass kick/rim groove, sparkling celesta/kalimba motifs, cozy vinyl warmth), and **`04 · Candlelight Waltz`** (104 BPM tender 3/4 time acoustic harp arpeggios, glowing music-box bell melody, warm sustained cello bass); audio strictly starts only after a user gesture with an always-visible mute/unmute toggle in the top bar; (4) **Dynamic Evergreen Midnight Countdown & `Midnight Spin` Celebration Choreography** — display a live tabular monospace countdown (`DD : HH : MM : SS`) computed via `new Date()` to the upcoming local midnight New Year without ever displaying a calendar year or specific date; clicking **`Midnight Spin`** triggers a festive 5-second warm bell countdown, swings the brass tonearm onto the LP, amplifies the glowing golden equalizer rings, releases shimmering warm champagne-gold & burgundy paper-foil confetti motes floating above the listening credenza, and glides in the warm-paper **LP Dedication Keepsake Card**; (5) **Collapsible LP Sleeve & Pressing Atelier Drawer, `#gift=` Share Links, 2x Square LP Cover PNG & 60fps WebM Export** — a collapsible right-side warm-paper & brushed-brass drawer (strictly closed on initial load) lets users edit `[SLEEVE_TITLE]`, `[RECIPIENT_NAME]`, `[SENDER_NAME]`, `[DEDICATION]`, switch among 4 live 3D vinyl pressings (`Champagne Marble`, `Burgundy Velvet`, `Amber Tortoise`, `Ivory Cream Pearl`), choose from 4 original procedural mid-century LP cover art styles (`Sunburst Salon`, `Velvet Ribbon`, `Starlight Groove`, `Botanical Foil`), tune vinyl crackle warmth and equalizer halo glow, copy a compact base64url `#gift=` shareable URL (`Copy #gift= Link` + `Preview Gift Unwrap`), export an offline crisp 2x high-DPI (`2048×2048`) square matte cotton-paper LP cover PNG (with subtle ring-wear embossing, gold-foil sleeve title, dedication, tracklist, and 'New Year Press · Midnight Edition · First Issue' colophon — zero calendar years/dates), and record an offline 6-second 60fps spinning-turntable `.webm` video clip via `MediaRecorder`.

- Audience: Music lovers, vinyl collectors, New Year party hosts, creative gift givers, and design-minded friends sending an unforgettable bespoke interactive musical keepsake.
- Tone: Warm mid-century analog luxury: sunlit cream cotton paper, oiled walnut craftsmanship, brushed champagne brass, luminous amber tube glow, cozy vinyl crackle, and heartfelt New Year intimacy.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Linen Paper** `#F5EFE4` — Primary sunlit listening-room studio backdrop, cotton LP cover stock, and warm-paper surfaces.
- **Toasted Cream Vellum** `#EAE0CF` — Translucent warm-paper HUD bars, collapsible Sleeve Atelier drawer surface, and tactile console framing.
- **Oiled American Walnut** `#4A2B18` — Sculpted mid-century turntable plinth, leaning LP easel stand, and rich warm wood cabinetry accents.
- **Espresso Mahogany Ink** `#211510` — High-contrast primary serif headlines, countdown numerals, and crisp UI typography (WCAG AAA on Warm Linen Paper).
- **Brushed Champagne Brass** `#C89B49` — Articulated S-curve tonearm, weighted platter rim, machined switches, active borders, and sleeve gold-foil embossing.
- **Luminous Amber Glow** `#E6B85C` — Reactive 3D equalizer halo rings, warm vacuum-tube dome glow, champagne-marbled LP veins, and celebratory foil sparks.
- **Burgundy Wax Velvet** `#8E2B2A` — Center LP paper label seal, ruby stylus highlight, active track pulse, and Midnight Spin primary accent.
- **Warm Umber Slate** `#625144` — Secondary telemetry captions, track tempo notes, and helper copy maintaining >= 5.5:1 WCAG AA legibility on cream paper.

## Typography
- **Warm mid-century optical serif for brand emblem, LP sleeve headlines, dedication titles, and 2x cover artwork** — Fraunces (OFL), weights 500/600/700. Self-host the font files.
- **Expressive personal handwriting for sender signatures and heartfelt LP sleeve dedications** — Caveat (OFL), weights 500/600/700. Self-host the font files.
- **Crisp modernist sans for console buttons, track switcher pills, atelier form inputs, and mobile sheets** — DM Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Tabular monospace for dynamic midnight countdown numerals, 33⅓ RPM speed indicator, track time, and WebM timer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh sunlit warm-linen 3D turntable & leaning LP sleeve stage with 16px desktop HUD inset (12px on 390px mobile), 52px warm-vellum top bar, centered bottom jukebox dock, 380px collapsible right-side Sleeve Atelier drawer, and >= 44px mobile touch targets.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural Three.js oiled-walnut turntable, brushed-brass tonearm, marbled LP vinyl grooves with custom radial specular shader, live Canvas2D center vinyl label and leaning mid-century LP record sleeve art, reactive glowing equalizer rings, and crisp Lucide icons — zero external media URLs.

## Shapes
- Border radius: 14px warm-paper editorial rounding on HUD capsules, dedication card, and atelier drawer; 9999px brushed-brass hairline pills for track selectors and camera presets; 8px crisp corners on sleeve art previews and vinyl pressing swatches. (token: `full`)

## Components
- Warm-Paper Top Bar, Dynamic Midnight Countdown & Camera Presets (Fixed 52px floating warm-vellum translucent bar (`rgba(245, 239, 228, 0.84)` with `backdrop-filter: blur(14px)` and 1px `#C89B49` brushed-brass hairline) inset 12px–16px from viewport edges.)
- Full-Bleed 3D Mid-Century Turntable, Marbled LP & Leaning Sleeve Stage (Edge-to-edge 3D canvas with generous breathing room around both turntable and leaning LP sleeve so nothing collides with the top bar or bottom jukebox dock at 1440×900 or 390×844.)
- Tactile Brass & Warm-Paper Jukebox Control Dock (Centered floating warm-vellum dock with 1px brushed-brass border and subtle paper drop shadow on desktop; collapses on 390px mobile into a clean full-width two-row thumb-friendly dock with >= 44px touch targets and zero horizontal overflow.)
- Bespoke LP Sleeve Dedication Keepsake Card (Refined 356px warm-paper floating card docked on desktop right (`right: 20px; top: 82px`) clear of the central turntable; becomes a clean dismissible bottom card on 390px mobile.)
- Sleeve & Pressing Atelier Drawer (Customize, `#gift=` Share & Exports) (380px floating warm-vellum editorial drawer (`top: 76px; bottom: 86px; right: 16px`) with smooth vertical scroll on desktop; responsive rounded bottom sheet below 768px.)
- Shared `#gift=` Record Arrival Unwrap Ribbon (Compact max-w-md warm-paper keepsake banner framed in `#C89B49` brushed brass floating cleanly above the lower dock without obscuring the turntable or leaning LP sleeve.)

## Do's and Don'ts
- Don't: NEVER display any four-digit calendar year or specific calendar month/day date stamp anywhere in the UI, LP sleeve art, center vinyl label, dedication card, gift ribbon, or exported PNG/WebM files; use evergreen labels like 'Midnight Edition', 'New Year Press', and 'First Issue', and compute the live countdown dynamically via new Date() to the upcoming local midnight New Year.
- Don't: Never reference real commercial turntable manufacturers, real record labels, recognizable commercial hardware silhouettes, or copyrighted songs/artists anywhere in code, copy, or visuals.
- Don't: Never load fonts, icons, textures, scripts, or audio files from external CDNs; bundle every font via @fontsource/* and synthesize all 4 midnight music tracks, vinyl crackle, tonearm click, and midnight chimes 100% procedurally via the Web Audio API.
- Don't: Never auto-play Web Audio before the first user gesture; always provide an immediately visible mute/unmute toggle in the top header bar.
- Don't: Never use <a href='./'> or <a href='.'> for the header brand mark or reset links; use <button type='button'> or href='#top' so static object-storage hosting never produces bare-directory 404 errors.
- Don't: Never open the Sleeve Atelier Drawer by default on initial page load; ensure both 1440x900 desktop and 390x844 mobile open cleanly on the sunlit warm-linen 3D turntable and leaning LP sleeve stage with zero horizontal overflow.
- Don't: Never let the walnut plinth, brushed brass, or champagne-marbled LP render dark, muddy, or black in headless software WebGL; calibrate bright warm mid-century studio lighting, soft PMREM reflections, and rich wood/paper/brass contrast so the initial frame looks warm, tactile, and luminous.
- Don't: Never set failIfMajorPerformanceCaveat: true on WebGLRenderer, cap pixelRatio to Math.min(window.devicePixelRatio, 1.5), and ensure 2x LP Cover PNG export renders cleanly offline without canvas taint.
- Don't: Never ship source maps, backend APIs, or analytics; never mention VibeFather anywhere in copy or variable defaults except the optional [CREDIT] footer link.

## Motion
- Articulated brass tonearm choreography: smooth 0.85s swing from armrest onto the selected LP groove band with vertical ruby-stylus descent and tactile mechanical click.
- Continuous 33⅓ RPM rotational spin of the champagne-marbled LP with smooth spin-up/coast-down inertia and animated radial specular highlights across micro-grooves.
- Real-time Web Audio FFT reactive 3D glowing equalizer rings hovering around the brass platter, pulsing smoothly in golden amber and expanding cleanly on bass beats (with gentle harmonic breathing when idle or muted).
- Choreographed 5-second Midnight Spin countdown triggering tonearm drop, celebratory golden & burgundy foil confetti drift, glowing ring bloom, and dedication card entrance.
- Damped 1.1s camera glides across Console Hero, Needle & Grooves, Sleeve Close-Up, and Top Spin; respects prefers-reduced-motion by calming confetti drift and transition velocity.

## Imagery
100% procedural Three.js oiled-walnut turntable, brushed-brass tonearm, marbled LP vinyl grooves with custom radial specular shader, live Canvas2D center vinyl label and leaning mid-century LP record sleeve art, reactive glowing equalizer rings, and crisp Lucide icons — zero external media URLs.

## Tone
Warm mid-century analog luxury: sunlit cream cotton paper, oiled walnut craftsmanship, brushed champagne brass, luminous amber tube glow, cozy vinyl crackle, and heartfelt New Year intimacy.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-new-year-vinyl-countdown-jukebox · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
