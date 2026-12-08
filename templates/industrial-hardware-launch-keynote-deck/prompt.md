# Industrial Hardware Launch Keynote Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 12-slide 16:9 industrial hardware launch keynote deck for [BRAND] unveiling [PRODUCT_NAME] ([TAGLINE]). Disciplined Dieter Rams / Munich precision aesthetic: matte obsidian (#0B0C0E), anodized graphite (#16181C), bead-blasted silver (#D4D8DF), and crisp signal orange (#FF5500), anchored by 4 real photorealistic studio hardware plates downloaded from https://media.vibefather.ai/assets/e815be2f-acba-4781-a5f6-2c193b5a05cd/. All 12 focused 16:9 slides maintain clean presentation whitespace (never walls of text): (01) Full-Bleed Hero Reveal using hw-hero-anodized-device.webp (device on right basalt edge, monumental [BRAND] + [PRODUCT_NAME] display typography on calm left obsidian canvas + 'Press -> or Space' cue); (02) Design Thesis & Three Physical Principles; (03) Unibody Craftsmanship Split featuring hw-machined-chassis-macro.webp + 0.02mm CNC chamfer callouts; (04) Internal Architecture & Exploded BoM featuring hw-exploded-components-flatlay.webp with clickable component callout chips; (05) Interactive Acoustic & Battery Telemetry Simulator (GENUINELY INTERACTIVE: live sliders for Output Gain dB, Sample Rate 48/96kHz, and Spatial DSP mode dynamically redrawing an SVG frequency response curve and updating Battery Runtime hours, Thermal Headroom, and THD+N specs in real time); (06) Tactile Interface Anatomy (knurled rotary encoder, haptic micro-switches, acoustic port array); (07) Industrial Design Studio Process featuring hw-design-studio-desk.webp + material swatch specs; (08) Competitive Benchmark Table (weight, chassis, runtime, latency vs generic market categories); (09) Manufacturing & Yield Readiness (3-stage PVT->MP line milestones without calendar years); (10) Unit Economics & Hardware Margin Stack (BoM, CNC, Assembly, Gross Margin SVG waterfall); (11) Edition Lineup & Pricing (Standard Obsidian / Founders Titanium / Studio Kit); (12) Closing Pre-Order & Press Contact ([CONTACT_EMAIL]). Full presentation controls: keyboard (Left/Right/Space/Home/End), touch swipe, click arrows, subtle bottom progress bar + slide counter, G thumbnail overview grid, N presenter notes + live countdown/elapsed timer, F fullscreen toggle, and strict @media print CSS rendering 1 crisp 16:9 slide per landscape page with UI chrome hidden.

- Audience: Hardware founders, industrial design studios, consumer electronics teams, and Kickstarter/pre-order product leaders presenting new physical devices.
- Goal: Deliver a museum-grade, interactive 16:9 hardware launch keynote that feels like an iconic industrial design press briefing and exports cleanly to PDF.
- Tone: Precise, engineering-honest, tactile, understated luxury — machined metal and disciplined Swiss proportion.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Download all 4 studio photographs from https://media.vibefather.ai/assets/e815be2f-acba-4781-a5f6-2c193b5a05cd/ into public/images/ and reference via ./images/*.webp — never hotlink.
  - Author @media print rules in src/index.css with @page { size: 16in 9in; margin: 0; } so every slide prints cleanly one-per-page with navigation chrome hidden.
  - Centralize all 12 slides, speaker notes, telemetry physics parameters, and BoM specs in src/content.ts.

## Variables
- [BRAND] — Hardware studio name (default: "Klangwerk"). Fictional industrial audio/hardware company name
- [PRODUCT_NAME] — Flagship device model (default: "Field-01 Pocket Synth"). Fictional flagship hardware model name
- [TAGLINE] — Keynote subtitle (default: "Machined aluminum acoustics for anywhere."). Concise 5-7 word hardware positioning line
- [CONTACT_EMAIL] — Press and investor contact (default: "press@klangwerk.example"). Fictional hardware studio email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/industrial-hardware-launch-keynote-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/industrial-hardware-launch-keynote-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/industrial-hardware-launch-keynote-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
