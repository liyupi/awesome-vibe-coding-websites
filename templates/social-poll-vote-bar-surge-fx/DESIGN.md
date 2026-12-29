---
name: "Social Poll Vote Bar Surge FX"
rounded: "full"
colors:
  frosted_daylight_sky: "#EEF2FF"
  frosted_glass_panel: "#FFFFFF"
  electric_iris_violet: "#5B4CFF"
  coral_punch_spark: "#FF5C77"
  mint_winner_seal: "#10B981"
  deep_midnight_ink: "#111322"
  periwinkle_pill_track: "#DCE4F9"
  muted_slate_caption: "#5B6478"
typography:
  poll_question_option_labels: { family: "Plus Jakarta Sans", weights: [600, 700, 800] }
  studio_controls_drawer_interface: { family: "Inter", weights: [400, 500, 600] }
  rolling_percentages_vote_count_timecode_mono: { family: "JetBrains Mono", weights: [600, 700] }
spacing: "Full-viewport 100vw x 100dvh locked zero-scroll studio canvas. The frosted poll stage occupies 85%+ of the viewport cleanly across 16:9 (default), 9:16 vertical short-form, and 1:1 square ratios with >= 20px desktop safe margin and >= 12px mobile safe margin so the frosted card, shadow halo, and burst sparks never clip on 1440x900 or 390x844."
radius: "28px translucent frosted poll card; 16px tactile vote option bars; 9999px live status pill, winner checkmark badge, and bottom-right floating control pill; 14px collapsible Studio drawer; 8px inputs and swatches."
---

# Social Poll Vote Bar Surge FX — Design System

## Overview
A pure studio-stage 60fps frosted-daylight & tonal-expressive short-form video poll overlay motion studio occupying 85%+ of the viewport, featuring a translucent frosted-glass poll card with specular rim lighting, bold question prompt, three rounded tactile option bars, a choreographed tap ripple selection, surging elastic percentage bar fills, rolling tabular vote counter, celebratory winner checkmark particle burst, synthesized Web Audio pop and surge chimes, Transparent/Solid backdrop presets, watermark-free 60fps WebM and 2x PNG local export, and live Web / HyperFrames / Remotion code snippets.

- Audience: Short-form video editors, content creators, podcast producers, product marketers, and course educators adding crisp transparent poll overlays to videos.
- Tone: Airy sunlit frosted glass meets playful tonal-expressive energy: luminous translucent layers, crisp electric iris and coral accents, bouncy spring timing, and effortless legibility.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Frosted Daylight Sky** `#EEF2FF` — Default sunlit pastel studio backdrop layered with soft translucent iris and aqua caustic light orbs
- **Frosted Glass Panel** `#FFFFFF` — Translucent frosted poll card fill (at 82% opacity), glossy top-edge specular rim highlight, and crisp check mark stroke
- **Electric Iris Violet** `#5B4CFF` — Primary winning option surge bar gradient base, tap ripple highlight, and active control scrubber
- **Coral Punch Spark** `#FF5C77` — Live poll pulsing header indicator dot, celebratory micro-confetti accent sparks, and alternate tonal swatch
- **Mint Winner Seal** `#10B981` — Pop-in circular winner checkmark badge and festive sparkle burst on winning bar lock
- **Deep Midnight Ink** `#111322` — High-contrast poll question headline, crisp option titles, tabular percentages, and Aurora Dark backdrop preset
- **Periwinkle Pill Track** `#DCE4F9` — Recessed glass bar tracks and muted runner-up fill tone keeping clear hierarchy against the winning bar
- **Muted Slate Caption** `#5B6478` — Rolling vote tally footer, secondary badge text, and subtle glass edge border tint

## Typography
- **Poll Question & Option Labels** — Plus Jakarta Sans (OFL), weights 600/700/800. Self-host the font files.
- **Studio Controls & Drawer Interface** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Rolling Percentages, Vote Count & Timecode Mono** — JetBrains Mono (OFL), weights 600/700. Self-host the font files.

## Layout
- Spacing system: Full-viewport 100vw x 100dvh locked zero-scroll studio canvas. The frosted poll stage occupies 85%+ of the viewport cleanly across 16:9 (default), 9:16 vertical short-form, and 1:1 square ratios with >= 20px desktop safe margin and >= 12px mobile safe margin so the frosted card, shadow halo, and burst sparks never clip on 1440x900 or 390x844.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% deterministic procedural high-DPI HTML5 Canvas 2D glassmorphic motion art: sunlit pastel caustic mesh orbs, layered frosted-glass card with soft indigo ambient shadow and top specular rim highlight, animated touch ripple rings, multi-stop gradient vote bars with diagonal gloss sweep, pop-in circular checkmark seal, and deterministic geometric burst sparks. Zero external images.

## Shapes
- Border radius: 28px translucent frosted poll card; 16px tactile vote option bars; 9999px live status pill, winner checkmark badge, and bottom-right floating control pill; 14px collapsible Studio drawer; 8px inputs and swatches. (token: `full`)

## Components
- Full-Viewport Frosted Poll Surge Canvas Stage (Fixed full-viewport centered studio stage (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 sm:p-5`). Canvas adapts cleanly across 16:9 (default), 9:16 vertical short-form, and 1:1 square ratios while filling 85%+ of viewport with zero clipped shadows, sparks, or text on 1440x900 desktop or 390x844 mobile.)
- Corner Floating Control Pill & Collapsible Studio Drawer (Pinned `fixed bottom-4 right-4 z-30` on desktop and `fixed bottom-3 left-3 right-3 sm:left-auto z-30` on 390x844 mobile with clean frosted border, >= 40px touch targets, and zero horizontal overflow.)

## Do's and Don'ts
- Don't: Do not include any backend, external API requests, CDN fonts, CDN scripts, or external image/audio files.
- Don't: Do not mention, imitate, or display any real social media platform names, icons, stickers, or brand logos.
- Don't: Do not display any calendar dates, years, or clock timestamps anywhere on the poll card or studio UI.
- Don't: Do not use non-deterministic Math.random() inside renderAt(t); compute all confetti spark trajectories, bar surge curves, and caustic drift deterministically from t so scrubbing, 2x PNG export, and 60fps WebM recording match frame for frame.
- Don't: Do not surround the studio stage with permanent sidebars, marketing navbars, prose blocks, or page footers.
- Don't: Do not omit the `data-vf-stage-chrome` attribute on the bottom-right floating control pill and drawer wrapper.
- Don't: Do not place the VibeFather credit directly on the open canvas stage; place [CREDIT] only inside the expanded Studio drawer footer.
- Don't: Do not leave the poll card unrevealed or unreadable at t = 0.8s–1.5s; ensure the frosted card, question, option bars, and surge animation are vivid and legible in that window.
- Don't: Do not ship source maps (`build.sourcemap: false`) or break relative paths (`base: './'`).
- Don't: Do not allow horizontal overflow, clipped glass shadows, or unscrollable drawers on 390x844 mobile or 1440x900 desktop.
- Don't: Do not auto-play Web Audio before a user click gesture; keep audio muted by default with an obvious unmute toggle.

## Motion
- Deterministic 60fps renderAt(t) timeline looping cleanly over 6.8 seconds; initial load starts at t = 1.25s advancing live at 60fps so the frosted glass card, tap ripple echo, surging Electric Iris percentage bar (62%), rolling vote tally, and approaching winner checkmark burst (1.35s) are immediately crisp and kinetic across t = 0.8s–1.5s (holds statically at t = 3.00s when prefers-reduced-motion is enabled).
- Card spring pop-in (0.00s to 0.56s): frosted glass card scales up from 0.86 to 1.0 with buoyant spring settle, subtle glass specular glare sweeps across the card header, and the three rounded option pills stagger in with 70ms cadence.
- Animated tap & ripple selection (0.56s to 0.96s): a clean translucent touch-ring cursor glides onto the winning bar, applies a tactile 0.975 press detent, and radiates a crisp concentric frosted ripple outward across the pill.
- Vote bar surge & winner checkmark burst (0.78s to 1.78s): all three tonal progress fills surge left-to-right with elastic overshoot (62% / 24% / 14%), tabular percentages and footer vote count roll smoothly up to 12,840 votes, and at t = 1.35s a crisp Mint Winner Seal checkmark badge pops onto the winning bar flanked by 14 deterministic geometric confetti sparks.
- Luminous glass hold & seamless reset (1.78s to 6.80s): from 1.78s–5.75s a silky diagonal sheen glides once across the winning gradient bar while soft daylight caustic orbs drift slowly behind the card; from 5.75s–6.80s the card gently tucks out with crisp fade-scale back to 0.00s.

## Imagery
100% deterministic procedural high-DPI HTML5 Canvas 2D glassmorphic motion art: sunlit pastel caustic mesh orbs, layered frosted-glass card with soft indigo ambient shadow and top specular rim highlight, animated touch ripple rings, multi-stop gradient vote bars with diagonal gloss sweep, pop-in circular checkmark seal, and deterministic geometric burst sparks. Zero external images.

## Tone
Airy sunlit frosted glass meets playful tonal-expressive energy: luminous translucent layers, crisp electric iris and coral accents, bouncy spring timing, and effortless legibility.

---
— Prompt by VibeFather · https://vibefather.ai/t/social-poll-vote-bar-surge-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
