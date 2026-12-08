---
name: "OKLCH Perceptual Color Ramp Studio"
colors:
  optical_neutral_matte: "#F7F7F8"
  pure_studio_white: "#FFFFFF"
  neutral_graphite_ink: "#141416"
  muted_proofing_border: "#E4E4E7"
  dark_preview_surface: "#111215"
  gamut_warn_indicator: "#D97706"
typography:
  neutral_swiss_headings_labels_live_ui_preview_copy: { family: "Inter", weights: [400, 500, 600, 700] }
  oklch_0_62_0_19_162_0f9d75_wcag_7_4_1_aaa_theme_css: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Crisp 12-column Swiss optical bench showing full 11-step ramp + 2D gamut Canvas + live UI preview cleanly at 1440x900 desktop; clean vertical flow at 390x844 mobile."
radius: "Precision 8px cards and sharp 6px color swatch tiles."
---

# OKLCH Perceptual Color Ramp Studio — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **Optical Neutral Matte** `#F7F7F8` — Zero-cast neutral Swiss proofing canvas
- **Pure Studio White** `#FFFFFF` — Control trays, gamut card, and export panel
- **Neutral Graphite Ink** `#141416` — Crisp typography and 1px optical axes
- **Muted Proofing Border** `#E4E4E7` — Unobtrusive neutral hairlines
- **Dark Preview Surface** `#111215` — Embedded Dark-Mode UI component test card
- **Gamut Warn Indicator** `#D97706` — Subtle badge when an unclamped shade exceeds sRGB into Display-P3

## Typography
- **Neutral Swiss headings, labels & live UI preview copy** — Inter (OFL), weights 400/500/600/700. Self-host the font files.
- **oklch(0.62 0.19 162), #0F9D75, WCAG 7.4:1 AAA, @theme CSS** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Spacing & shape
- Spacing: Crisp 12-column Swiss optical bench showing full 11-step ramp + 2D gamut Canvas + live UI preview cleanly at 1440x900 desktop; clean vertical flow at 390x844 mobile.
- Radius: Precision 8px cards and sharp 6px color swatch tiles.

## Motion
- Instant 60fps HTML5 Canvas sRGB/P3 gamut boundary redraw as Hue (`0°–360°`), Peak Chroma, or Hue Drift sliders glide
- Click any swatch (`50–950`) to copy `oklch(...)` or `#hex` with subtle tactile confirmation badge

## Imagery
Pure mathematical HTML5 Canvas 2D OKLCH gamut plots, 11-step swatch cards, and live Light/Dark UI component previews.

## Tone
Neutral Swiss optical laboratory — pure neutral white/slate proofing frame so the user's color scale commands 100% visual clarity.

---
— Prompt by VibeFather · https://vibefather.ai/t/oklch-perceptual-color-ramp-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
