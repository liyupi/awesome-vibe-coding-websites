# Liquid Glass Spatial App Showcase

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A breathtaking liquid-glass spatial productivity suite showcase for [BRAND] ([TAGLINE]), rendered over a luminous deep twilight-indigo and aurora-teal atmospheric mesh canvas (pure CSS/SVG — zero stock photos). Every glass panel uses layered backdrop-filter blur, hairline specular inner borders, and cursor-angle radial sheen highlights. Page flow: (1) Floating Glass Pill Navbar with geometric prism mark + [BRAND], jump links (#stage, #playground, #apps, #pricing), Sound On/Off Web Audio toggle (starts muted or activates smoothly on first user gesture, synthesizes soft glass ticks/chimes via Web Audio API with zero external audio files), and 'Join Early Access' CTA; (2) Full-Viewport Hero Spatial Canvas above the fold at 1440x900: crisp headline ([HERO_HEADLINE]), concise subheadline, and an interactive layered Spatial Window Stage where 3 frosted glass windows (Focus Notes, Ambient Audio Mixer, Spatial Calendar) can be clicked to focus, dragged across the glass plane, or switched via a floating bottom Glass Dock with smooth physical spring magnification; (3) Interactive Liquid-Glass Material Lab (#playground): live sliders for Blur Radius (8px-40px), Specular Edge Intensity, Frost Tint (Glacier / Aurora / Rose Quartz / Obsidian Smoke), and Light Elevation Angle that immediately transform a multi-layer glass card stack and output live copyable CSS tokens; (4) Spatial Suite Capabilities Bento Grid (#apps): 4 tactile cards showcasing Adaptive Depth Layers, Gesture Dock, Focus Dimming, and Spatial Shortcuts with interactive hover specular tracking; (5) Transparent Pricing & Early Access Tiers (#pricing): Solo / Studio / Enterprise glass cards with Monthly/Annual billing toggle + interactive Early Access drawer modal; (6) Minimal Glass Footer ([CONTACT_EMAIL], zero calendar years).

- Audience: Design-forward SaaS founders, spatial-UI product teams, creative technologists, and indie software makers showcasing tactile next-gen apps.
- Goal: Deliver an unforgettable, smooth 60fps tactile liquid-glass showcase where visitors immediately play with draggable glass windows, dock magnification, live glass-optics sliders, and subtle Web Audio detents.
- Tone: Luminous, precision-crafted, weightless, optically pure — physical glass optics translated into responsive web craft.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Implement src/lib/sound.ts using native Web Audio API (oscillator + gain envelope) for gentle crystalline clicks, dock ticks, and focus chimes — initialized strictly after user gesture with visible mute/unmute toggle in navbar.
  - Support cursor-tracking CSS custom properties (--mx, --my) for specular rim sheen on glass panels, with clean prefers-reduced-motion static translucent fallbacks.
  - Centralize all copy, spatial window presets, playground tints, and pricing tiers in src/content.ts.

## Variables
- [BRAND] — Spatial suite product name (default: "LumenOS"). Invented spatial productivity software brand name
- [TAGLINE] — Short product tagline (default: "Work in layered light."). 4-6 word crisp spatial software tagline
- [HERO_HEADLINE] — Hero display headline (default: "Spatial windows sculpted from light and depth."). Memorable hero display headline
- [CONTACT_EMAIL] — Early access email (default: "hello@lumenos.example"). Fictional contact address
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/liquid-glass-spatial-app-showcase in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/liquid-glass-spatial-app-showcase?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/liquid-glass-spatial-app-showcase · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
