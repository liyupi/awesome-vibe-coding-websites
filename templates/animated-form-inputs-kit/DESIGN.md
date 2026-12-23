---
name: "Animated Form Inputs Kit"
rounded: "lg"
colors:
  alabaster_ground: "#F8F9FB"
  slate_night: "#0B101B"
  carbon_ink: "#111827"
  electric_indigo: "#4F46E5"
  mint_valid: "#10B981"
  coral_alert: "#EF4444"
typography:
  display: { family: "Inter", weights: [600, 700] }
  body: { family: "Inter", weights: [400, 500] }
  mono: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "24px gallery grid spacing, 24px card stage padding, comfortable 44px minimum input tap targets."
radius: "16px stage cards, 10px input fields, 8px OTP digit slots."
---

# Animated Form Inputs Kit — Design System

## Overview
Build a crisp, immediately playable **12-Primitive Animated Form & Input Component Studio** for '[KIT_NAME]' (pre-populated interactive examples with '[DEMO_EMAIL]' and auto-fill OTP button for '[DEMO_OTP]'). Top studio bar features Light/Dark mode switch, State Simulator (`Default / Valid / Error Shake / Disabled`), Category filter (`All 12 / Auth / Selection / Pickers / Submit`), and subtle mechanical key-click sound toggle. Showcases **12 distinct interactive form cards** in a crisp 3-column gallery: (1) 6-Digit Spring OTP Code Slots (auto-advance, paste support, shake on wrong code, celebratory check on '[DEMO_OTP]'); (2) Password Strength & Entropy Meter (4 animated requirement pills + color bar + reveal toggle); (3) Searchable Multi-Tag Combobox (keyboard arrows, backspace delete, custom tag creation); (4) Live-Flip Payment Card Input (CVV focus flips card smoothly); (5) Floating-Label Morph Input with live email format verification; (6) Dual-Handle Price Range Slider with mini distribution histogram; (7) Animated File Dropzone with mock upload progress & thumbnail preview; (8) Country Dial-Code Phone Field with clean searchable dropdown; (9) Inline Click-to-Edit Document Title with undo/save transitions; (10) Appointment Date & Time Slot Picker; (11) Tactile Segmented Radio & Switch Group; (12) Morphing Submit Button (Idle → Spinner → Spring Checkmark → Reset). Clicking `Inspect & Code` opens a focused playground modal with clean React/Tailwind TSX and AI prompt copy.

- Audience: Full-stack engineers and designers building onboarding, checkout, and dashboard forms.
- Tone: Crafted utility: clean gallery white and deep slate dark mode, crisp focus rings, tactile validation animations.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Alabaster Ground** `#F8F9FB` — Clean light gallery surface
- **Slate Night** `#0B101B` — Dark mode studio background
- **Carbon Ink** `#111827` — Primary labels and typed input values
- **Electric Indigo** `#4F46E5` — Active focus rings and selected chips
- **Mint Valid** `#10B981` — Success validation glow and checkmarks
- **Coral Alert** `#EF4444` — Error shake border and validation hints

## Typography
- **Display** — Inter (OFL), weights 600/700. Self-host the font files.
- **Body** — Inter (OFL), weights 400/500. Self-host the font files.
- **Mono** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: 24px gallery grid spacing, 24px card stage padding, comfortable 44px minimum input tap targets.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Pure crisp form geometry, vector icons, and animated state indicators; zero external images.

## Shapes
- Border radius: 16px stage cards, 10px input fields, 8px OTP digit slots. (token: `lg`)

## Components
- Form Studio Control Bar (Sticky studio top bar)
- 12 Interactive Form Primitive Cards (3-column studio grid)
- Component Sandbox & Code Drawer (Centered modal)

## Do's and Don'ts
- Don't: Never include external CDN links (no unpkg, jsdelivr, cdnjs, or Google Fonts URLs) even inside display-only code snippets.
- Don't: Never use real company, OS, or commercial hardware brand names or calendar years.
- Don't: Never emit <a href='./'> or broken relative routes; keep every interactive state self-contained.
- Don't: All inputs must remain genuinely typeable and keyboard-accessible without blocking focus.

## Motion
- Spring scale pop on OTP digit entry and tag chip addition
- Horizontal damped spring shake on invalid form state

## Imagery
Pure crisp form geometry, vector icons, and animated state indicators; zero external images.

## Tone
Crafted utility: clean gallery white and deep slate dark mode, crisp focus rings, tactile validation animations.

---
— Prompt by VibeFather · https://vibefather.ai/t/animated-form-inputs-kit · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
