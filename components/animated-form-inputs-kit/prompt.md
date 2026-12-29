# Animated Form Inputs Kit

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a crisp, immediately playable **12-Primitive Animated Form & Input Component Studio** for '[KIT_NAME]' (pre-populated interactive examples with '[DEMO_EMAIL]' and auto-fill OTP button for '[DEMO_OTP]'). Top studio bar features Light/Dark mode switch, State Simulator (`Default / Valid / Error Shake / Disabled`), Category filter (`All 12 / Auth / Selection / Pickers / Submit`), and subtle mechanical key-click sound toggle. Showcases **12 distinct interactive form cards** in a crisp 3-column gallery: (1) 6-Digit Spring OTP Code Slots (auto-advance, paste support, shake on wrong code, celebratory check on '[DEMO_OTP]'); (2) Password Strength & Entropy Meter (4 animated requirement pills + color bar + reveal toggle); (3) Searchable Multi-Tag Combobox (keyboard arrows, backspace delete, custom tag creation); (4) Live-Flip Payment Card Input (CVV focus flips card smoothly); (5) Floating-Label Morph Input with live email format verification; (6) Dual-Handle Price Range Slider with mini distribution histogram; (7) Animated File Dropzone with mock upload progress & thumbnail preview; (8) Country Dial-Code Phone Field with clean searchable dropdown; (9) Inline Click-to-Edit Document Title with undo/save transitions; (10) Appointment Date & Time Slot Picker; (11) Tactile Segmented Radio & Switch Group; (12) Morphing Submit Button (Idle → Spinner → Spring Checkmark → Reset). Clicking `Inspect & Code` opens a focused playground modal with clean React/Tailwind TSX and AI prompt copy.

- Audience: Full-stack engineers and designers building onboarding, checkout, and dashboard forms.
- Goal: Turn mundane form fields into delightful, accessible micro-interactions users can stress-test and drop straight into React apps.
- Tone: Crafted utility: clean gallery white and deep slate dark mode, crisp focus rings, tactile validation animations.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Self-host all @fontsource font packages imported in src/main.tsx; zero external font or CDN requests.
  - Architect 20+ modular files across src/components/inputs/ (12 fully functional interactive form primitives with real keyboard handling & ARIA attributes), src/audio/ (tactileTicks.ts), src/data/ (inputSnippets.ts TSX & prompt exports), and src/components/ (FormStudioBar.tsx, CodeModal.tsx).
  - Ensure error-state shake animation and valid-state checkmark transitions trigger cleanly from both typing and the global State Simulator.
  - In any copyable code snippet UI, always show clean npm/ESM imports (e.g. `import ... from 'react'`) and NEVER include external CDN URLs (no jsdelivr, unpkg, cdnjs, or fonts.googleapis strings anywhere in source).
  - Zero console errors, zero calendar years, zero trademarked brand names, and zero <a href='./'> links. Ensure clean responsive alignment on both 1440x900 desktop and 390x844 mobile viewports.

## Variables
- [KIT_NAME] — Form library name (default: "FieldCraft"). Invented UI kit name
- [DEMO_EMAIL] — Sample email (default: "alex@studio.design"). Demo email value in validation inputs
- [DEMO_OTP] — Sample 6-digit OTP code (default: "739204"). Valid code for OTP verification demo
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/animated-form-inputs-kit in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/animated-form-inputs-kit?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/animated-form-inputs-kit · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
