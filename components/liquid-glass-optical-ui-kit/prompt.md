# Liquid Glass Optical UI Kit

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a 100% original, deeply interactive **Optical Liquid-Glass Web Component Workbench** for '[KIT_NAME]' titled '[HERO_TITLE]'. Layout features a sleek top studio bar (brand wordmark, backdrop switcher: `Botanical Dawn` warm gradient / `Deep Ocean` cobalt mesh / `Gallery Porcelain` clean light / `Obsidian Grid` dark, global `Glass Blur` + `Refraction IOR` + `Specular Rim` tuning sliders, mute toggle, and category filter `All / Media / Controls / Overlays / Forms`) above an asymmetric bento-proportioned 3-column showcase grid displaying **12 completely practical, original glass web components** ready to play immediately above the fold: (1) **Glass Audio Transport Bar** playing synthesized ambient chords for '[TRACK_TITLE]' with live canvas EQ bars & scrubbable timeline; (2) **Refractive Notification Toast Stack** with add/expand/dismiss spring physics; (3) **Frosted 4-Step Onboarding Stepper** with animated refractive progress fill; (4) **Specular Billing Plan Switcher** (Starter / Studio / Scale toggle with live price counter); (5) **Translucent Workspace Search Modal** (live fuzzy filter across templates, palettes, keyboard shortcuts); (6) **Prismatic File Upload Dropzone** (click or drag-simulate upload with chromatic progress ring); (7) **Kelvin Color-Temperature Lamp Dimmer** for '[ROOM_LABEL]' (2700K warm amber to 6500K crisp daylight vertical glass column changing ambient glow); (8) **Frosted Date Range Picker** (interactive month grid selecting check-in/out span); (9) **Floating Radial 5-Spoke Action Wheel** (press-to-fan circular glass menu); (10) **Layered Glass Presence & Team Card** (live status switcher Available/Focus/Away); (11) **Refractive Accordion FAQ Panel** (smooth spring height disclosure); (12) **4-Band Translucent Audio Equalizer** (draggable Bass/Mid/Presence/Air vertical glass faders wired to Web Audio). Clicking `Inspect & Code` on any tile opens a centered single-component sandbox modal with live JSX/Tailwind source copy and AI build prompt copy.

- Audience: Design engineers, SaaS builders, and UI designers shipping tactile translucent web interfaces.
- Goal: Deliver 12 immediately playable, production-practical optical glass web components with live physics/optics controls and clean copyable React/Tailwind code.
- Tone: Architectural optical instrument: serene glass clarity, tactile spring responsiveness, clean editorial typography, zero clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL), @fontsource/inter (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Self-host all @fontsource font packages imported in src/main.tsx; zero external font or CDN requests.
  - Architect 20+ modular TypeScript files across src/optics/ (OpticalFilters.tsx SVG feDisplacementMap & specular rim utilities, backdrops.ts 4 rich procedural CSS/Canvas backdrops), src/audio/ (glassSynth.ts Web Audio chord player + crystalline click/slider detents), src/components/widgets/ (12 dedicated component files), src/data/ (componentSnippets.ts clean React/Tailwind TSX & prompt strings), and src/components/ (StudioTopBar.tsx, WidgetTile.tsx, SandboxInspectorModal.tsx).
  - Make the first 6 glass widgets crisp and immediately interactive above the 1440x900 desktop fold over the Botanical Dawn / Gallery Porcelain backdrop with high-contrast legibility.
  - In any copyable code snippet UI, always show clean npm/ESM imports (e.g. `import ... from 'react'`) and NEVER include external CDN URLs (no jsdelivr, unpkg, cdnjs, or fonts.googleapis strings anywhere in source).
  - Zero console errors, zero calendar years, zero trademarked brand names, and zero <a href='./'> links. Ensure clean responsive alignment on both 1440x900 desktop and 390x844 mobile viewports.

## Variables
- [KIT_NAME] — UI system brand name (default: "PrismCraft"). Invented component library name
- [HERO_TITLE] — Workbench title (default: "Optical Glass UI Workbench"). Short display headline
- [TRACK_TITLE] — Demo audio track title (default: "Morning Refraction"). Track shown inside the glass audio transport widget
- [ROOM_LABEL] — Smart lamp label (default: "Studio Pendant"). Label inside the Kelvin lamp dimmer widget
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/liquid-glass-optical-ui-kit in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/liquid-glass-optical-ui-kit?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/liquid-glass-optical-ui-kit · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
