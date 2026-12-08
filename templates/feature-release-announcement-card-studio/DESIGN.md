---
name: "Feature Release Announcement Card Studio"
colors:
  studio_shell: "#0D0F13"
  panel_surface: "#151821"
  border_subtle: "#262B38"
  text_bright: "#F8FAFC"
  electric_indigo: "#6366F1"
  acid_emerald: "#10B981"
typography:
  card_display_headlines_studio_title: { family: "Space Grotesk", weights: [600, 700] }
  editor_controls_card_feature_bullets: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  version_pills_cli_terminal_mockup_telemetry_numbers: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Zero-bloat full-viewport studio chrome on 1440x900 desktop (380px scrollable editor rail left + generous centered artboard canvas right with subtle dot-grid stage), stacking cleanly artboard-top / controls-below on 390x844 mobile."
radius: "10px on studio cards/buttons, customizable corner framing on the exported announcement graphic."
---

# Feature Release Announcement Card Studio — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **studio-shell** `#0D0F13` — Dark studio workspace frame emphasizing the live card
- **panel-surface** `#151821` — Left editor panel & toolbar background
- **border-subtle** `#262B38` — Hairline studio chrome separators
- **text-bright** `#F8FAFC` — Primary editor typography
- **electric-indigo** `#6366F1` — Primary studio export CTA & default card accent
- **acid-emerald** `#10B981` — Speed delta metrics & terminal success status

## Typography
- **Card display headlines & studio title** — Space Grotesk (OFL), weights 600/700. Self-host the font files.
- **Editor controls & card feature bullets** — Plus Jakarta Sans (OFL), weights 400/500/600. Self-host the font files.
- **Version pills, CLI terminal mockup & telemetry numbers** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Spacing & shape
- Spacing: Zero-bloat full-viewport studio chrome on 1440x900 desktop (380px scrollable editor rail left + generous centered artboard canvas right with subtle dot-grid stage), stacking cleanly artboard-top / controls-below on 390x844 mobile.
- Radius: 10px on studio cards/buttons, customizable corner framing on the exported announcement graphic.

## Motion
- Instant smooth transitions when switching aspect ratio (16:9 <-> 4:5), backdrop theme, or mockup frame
- Subtle tactile confirmation state when copying card config or triggering 2x PNG download

## Imagery
100% vector & HTML5 Canvas 2D artboard rendering (crisp procedural mesh gradients, blueprint grid lines, code-drawn Browser UI window, Terminal CLI deploy output, and Speed Benchmark comparison bars). Zero external bitmaps so canvas.toDataURL('image/png') never taints.

## Tone
Crisp, maker-focused, energetic, and ultra-functional—every control directly changes the artboard with immediate visual clarity.

---
— Prompt by VibeFather · https://vibefather.ai/t/feature-release-announcement-card-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
