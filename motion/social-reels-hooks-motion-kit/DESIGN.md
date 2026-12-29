---
name: "Social Reels Hooks Motion Kit"
rounded: "full"
colors:
  studio_night: "#080B12"
  console_slate: "#121826"
  pure_chalk: "#FFFFFF"
  punch_mint: "#34D399"
  kinetic_yellow: "#FACC15"
  coral_alert: "#FB7185"
typography:
  display: { family: "Space Grotesk", weights: [700] }
  body: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  mono: { family: "JetBrains Mono", weights: [500] }
spacing: "3-pane workstation centered around a crisp 9:16 vertical stage frame."
radius: "28px phone stage bezel, 12px inspector cards."
---

# Social Reels Hooks Motion Kit — Design System

## Overview
Build a punchy **14-Block Vertical 9:16 Short-Form Video Hook & Caption Studio** for '[STUDIO_NAME]' starring '[HOOK_TEXT]' and handle '[CREATOR_HANDLE]'. Center stage showcases a crisp **9:16 Vertical Phone Monitor** (plus optional `16:9` switch and toggleable **Reels/Shorts Safe-Zone Overlay** showing where platform buttons sit so text never gets covered!). Left rail lists **14 deterministic 60fps vertical motion hooks**: (1) **Karaoke Word-Pop Captions** (active word scales + highlights with spring punch); (2) **Split-Screen Before / After Wipe** (animated divider bar comparing Old vs New); (3) **3-Second Attention Hook Stamp** (`[HOOK_TEXT]` high-contrast impact card); (4) **3-Point Rapid Checklist Pop** (staggered checkmark chimes); (5) **Editorial Quote & Waveform Card**; (6) **Stat Shock Counter** (`0 → 10,000+` vertical punch); (7) **Side-by-Side A/B Verdict Card**; (8) **Floating Notification Hook Stack** (3 rapid message alerts); (9) **Countdown Timer Opener (`3 · 2 · 1 · GO`)**; (10) **Myth vs Reality Flip Split**; (11) **Step-by-Step Progress Bar Overlay**; (12) **Highlight Marker Underline Reveal**; (13) **Clean Product Callout Pill**; (14) **Creator Follow & Link End-Card** (`[CREATOR_HANDLE]`). Right inspector supports live Hook/Caption editing, Color Theme presets (`Neon Mint / Kinetic Amber / Editorial Paper / Cyber Cobalt`), optional Web Audio pop SFX, **Export 9:16 60fps WebM**, **Export 2x PNG**, and **HTML+GSAP / Remotion TSX / AI Prompt** code copy.

- Audience: Short-form video creators, indie hackers posting build-in-public clips, and social growth marketers.
- Tone: High-energy kinetic editorial punch: bold high-contrast typography, zero cluttered clutter, safe-zone aware.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Studio Night** `#080B12` — Workstation frame and dark vertical canvas
- **Console Slate** `#121826` — Sidebar and inspector surface
- **Pure Chalk** `#FFFFFF` — Bold hook headlines and captions
- **Punch Mint** `#34D399` — Highlighted karaoke word and checkmark accent
- **Kinetic Yellow** `#FACC15` — Attention stamp and highlighter streak
- **Coral Alert** `#FB7185` — Before/Myth contrast indicator

## Typography
- **Display** — Space Grotesk (OFL), weights 700. Self-host the font files.
- **Body** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Mono** — JetBrains Mono (OFL), weights 500. Self-host the font files.

## Layout
- Spacing system: 3-pane workstation centered around a crisp 9:16 vertical stage frame.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Pure crisp high-DPI Canvas typography, geometric cards, and safe-zone guides; zero external images.

## Shapes
- Border radius: 28px phone stage bezel, 12px inspector cards. (token: `full`)

## Components
- 14-Hook Vertical Preset Rail (260px left sidebar)
- 9:16 Vertical Monitor & Safe-Zone Scrubber (Fluid center stage)
- Copy Editor, WebM Export & Code Panel (300px right inspector)

## Do's and Don'ts
- Don't: Never include external CDN URLs (jsdelivr, unpkg, cdnjs, fonts.googleapis) even inside copyable code strings.
- Don't: Never use real trademarked company/product names or calendar years.
- Don't: Never use unseeded Math.random() inside frame rendering; all motion blocks must be pure deterministic functions of time t.
- Don't: Never place platform trademark logos (TikTok/Instagram/YouTube icons) in the safe-zone guide; use abstract geometric safe-zone outlines.

## Motion
- Snappy overshoot spring pops on karaoke words and checklists driven purely by deterministic time `t`

## Imagery
Pure crisp high-DPI Canvas typography, geometric cards, and safe-zone guides; zero external images.

## Tone
High-energy kinetic editorial punch: bold high-contrast typography, zero cluttered clutter, safe-zone aware.

---
— Prompt by VibeFather · https://vibefather.ai/t/social-reels-hooks-motion-kit · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
