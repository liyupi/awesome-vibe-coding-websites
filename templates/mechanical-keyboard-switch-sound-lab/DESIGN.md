---
name: "Mechanical Keyboard Switch Sound Lab"
colors:
  desk_mat_slate: "#E7E4DC"
  cnc_case_charcoal: "#1C1F26"
  pbt_cream_alpha: "#F6F3EC"
  botanical_sage_mod: "#2F5241"
  signal_terracotta: "#D95D39"
  acoustic_cyan: "#0EA5E9"
  graphite_legend: "#1E232B"
typography:
  studio_title_module_labels: { family: "Space Grotesk", weights: [500, 600, 700] }
  switch_descriptions_ui_pills: { family: "Inter", weights: [400, 500, 600] }
  keycap_legends_live_typing_text_wpm_force_telemetry: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Centered studio desk layout (max-w-[1220px]) with Top Control Bar + Compact Typing Sprint & Force-Curve Telemetry Row + Hero Full-Width Sculpted 65% Keyboard Chassis cleanly visible above the fold on 1440x900 desktop; clean compact switch audition pad & scrollable/responsive board on 390x844 mobile."
radius: "Machined 18px CNC outer aluminum case, 7px sculpted concave keycaps with 3D bottom lip border (`border-b-4`), and tactile pill toggles."
---

# Mechanical Keyboard Switch Sound Lab — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **Desk Mat Slate** `#E7E4DC` — Warm studio desk surface framing the machined CNC keyboard
- **CNC Case Charcoal** `#1C1F26` — Beveled anodized aluminum 65% keyboard enclosure
- **PBT Cream Alpha** `#F6F3EC` — Default alpha keycap sculpted top surface
- **Botanical Sage Mod** `#2F5241` — Default modifier keycaps (Tab, Shift, Enter, Backspace)
- **Signal Terracotta** `#D95D39` — Default Esc & Enter accent keycaps and active WPM telemetry accent
- **Acoustic Cyan** `#0EA5E9` — SVG switch force-travel curve actuation point marker
- **Graphite Legend** `#1E232B` — Crisp high-contrast sub-legends and faceplate typography

## Typography
- **Studio title & module labels** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Switch descriptions & UI pills** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Keycap legends, live typing text, WPM & force telemetry** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Spacing & shape
- Spacing: Centered studio desk layout (max-w-[1220px]) with Top Control Bar + Compact Typing Sprint & Force-Curve Telemetry Row + Hero Full-Width Sculpted 65% Keyboard Chassis cleanly visible above the fold on 1440x900 desktop; clean compact switch audition pad & scrollable/responsive board on 390x844 mobile.
- Radius: Machined 18px CNC outer aluminum case, 7px sculpted concave keycaps with 3D bottom lip border (`border-b-4`), and tactile pill toggles.

## Motion
- Instant 40ms physical keycap depression (`translateY(3px)` + compressed bottom skirt + subtle glow) synced to both physical `keydown`/`keyup` and mouse/touch press
- Smooth animated vertical dot marker along the SVG Switch Force-Travel Curve reacting whenever any key is pressed (instant under prefers-reduced-motion)

## Imagery
Sculptural CSS/SVG 65% mechanical keyboard hardware render (with recessed case bevel, top-right machined rotary volume/mute knob visual, concave keycaps, RGB/white underglow toggle) plus live SVG Switch Actuation Force-Travel Curve.

## Tone
Desk-setup craft perfection — matte anodized metal, rich sculpted keycap geometry, crisp engineering telemetry.

---
— Prompt by VibeFather · https://vibefather.ai/t/mechanical-keyboard-switch-sound-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
