# Interactive Agency Case Study Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a Pentagram-meets-Linear caliber **10-Slide Interactive Agency Portfolio Case Study Presentation Deck** showcasing '[AGENCY_NAME] × [CLIENT_NAME]' with headline outcome '[IMPACT_METRIC]' and closing contact '[PITCH_CONTACT]'. Defaulting to crisp **Swiss Warm Stone** (`#F5F3EE` archival paper canvas, `#111315` obsidian Swiss ink, `#E54826` Swiss signal vermilion redline & accent, `#1D4ED8` precision blueprint cobalt, `#EAE6DD` grid hairline cards) with instant switching to `Obsidian Studio`, `Klein Blue Grid`, and `Forest Ink`, architect 24+ modular TypeScript files: (1) **10 Hand-Crafted Interactive Slides (Zero Generic Bullet Lists!)** — Slide 01 Monolithic Editorial Cover (`[AGENCY_NAME] × [CLIENT_NAME]`, `[IMPACT_METRIC]` hero pill), Slide 02 Problem Audit & UX Friction Heatmap, Slide 03 **Draggable Before / After UI Redesign Curtain Slider** (comparing legacy cluttered checkout vs sleek redesigned interface live!), Slide 04 Interactive Information Architecture Flow Graph, Slide 05 **Toggleable Figma-Style Spacing & Column Redline Inspector** (click `Show Redlines` to reveal `8px / 16px / 24px` vermilion pixel specs over a live component card!), Slide 06 Live Typography Scale & WCAG Contrast Token Tester, Slide 07 **Live Spring Motion Curve Playground** (adjust stiffness/damping & watch real UI card bounce!), Slide 08 Animated Impact Metrics & Conversion Funnel SVG Delta Chart (`[IMPACT_METRIC]`), Slide 09 4-Phase Sprint Delivery Timeline & Client Quote, Slide 10 Let's Build Together Contact & Scope CTA (`[PITCH_CONTACT]`); (2) **Keynote Studio Header, 10-Slide Filmstrip & Presenter Mode** — keyboard navigation (`←/→/Space`), live **Edit Case Study Drawer**, and **Fullscreen Presenter Mode** featuring a smooth glowing laser-pointer trail & elapsed pitch timer; (3) **Subtle Tactile Click Web Audio**; and (4) **Live `#gift=` Shareable Client Pitch URL, 2x Current Slide PNG & 20s Automated Deck Highlight `.webm` Reel Export**!

- Audience: Design agencies, freelance product designers, creative technologists, and studios pitching enterprise clients.
- Goal: Let agencies send a living, interactive web case study where prospective clients actually drag the Before/After slider, toggle redlines, and test motion curves.
- Tone: Swiss editorial authority: razor-sharp typographic grids, vermilion redline craft, crisp data storytelling, and effortless confidence.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/instrument-serif (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Bundle pure-Latin @fontsource/instrument-serif (400, 400-italic), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 24+ modular TypeScript files across src/deck/ (caseStudyTypes.ts, defaultCaseStudy.ts zero-year rich portfolio data, studioThemes.ts 4 complete editorial palettes, LaserTrailOverlay.tsx smooth pointer laser for Presenter Mode), src/slides/ (Slide01Cover.tsx, Slide02AuditMatrix.tsx, Slide03BeforeAfterSlider.tsx draggable UI curtain!, Slide04FlowArchitecture.tsx, Slide05RedlineInspector.tsx toggleable spacing redlines!, Slide06TypeAndColorLab.tsx, Slide07MotionCurveLab.tsx live spring demo!, Slide08ImpactMetrics.tsx, Slide09DeliveryAndQuote.tsx, Slide10ContactCta.tsx), src/audio/ (deckClickAudio.ts crisp mechanical slide click & toggle tick + MediaStreamDestination), src/store/ (studyStore.ts with #gift= encode/decode), src/exporters/ (exportStudyDeck.ts 2x Canvas-rendered Slide PNG + 20s Deck Highlight WebM), and src/components/ (StudioTopbar.tsx, SlideCanvasStage.tsx, FilmstripBar.tsx, EditStudyDrawer.tsx, ExportModal.tsx).
  - Open immediately on Slide 01 ('[AGENCY_NAME] × [CLIENT_NAME]') in the crisp 'Swiss Warm Stone' theme showing the clean 10-slide thumbnail filmstrip below and prominent `Next Slide →` & `Present Mode` controls.
  - Ensure ZERO calendar years anywhere in any of the 10 slides, crisp 390x844 mobile adaptation, zero console errors, and zero <a href='./'> links.

## Variables
- [AGENCY_NAME] — Design studio name (default: "Kova Studio"). Invented product design & engineering agency
- [CLIENT_NAME] — Featured client name (default: "Meridian Pay"). Client showcased in the portfolio case study
- [IMPACT_METRIC] — Headline outcome stat (default: "+58% Conversion Lift"). Flagship result spotlighted on Slides 1 & 8
- [PITCH_CONTACT] — Agency contact email (default: "studio@kova.example"). Displayed on Slide 10 closing CTA
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/interactive-agency-case-study-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/interactive-agency-case-study-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/interactive-agency-case-study-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
