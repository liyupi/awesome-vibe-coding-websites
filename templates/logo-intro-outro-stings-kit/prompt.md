# Logo Intro & Outro Stings Kit

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an architectural **12-Sting Brand Logo Intro & Outro Motion Studio** personalizing '[BRAND_NAME]', subtitle '[TAGLINE]', and outro URL '[DOMAIN_URL]'. Features an interactive **8-Mark Geometric Emblem Picker** (Prism Diamond, Aperture Iris, Orbital Ring, Swiss Crossgrid, Kinetic Ribbon, Monolith Arch, Twin Chevron, Hex Node — all pure procedural vector paths, zero external logos) combined with **12 deterministic 60fps intro/outro animations**: (1) **Geometric Ribbon Unfold**; (2) **Optical Aperture Iris Open**; (3) **Metallic Sheen Light Sweep**; (4) **Swiss Grid Shutter Split**; (5) **Kinetic Letter Tracking Lockup**; (6) **Minimalist Ink-Drop Reveal**; (7) **Architectural Wireframe-to-Solid Morph**; (8) **Orbital Particle Convergence**; (9) **Monolith Stamp & Hairline Rule**; (10) **Prismatic Chromatic Split Focus**; (11) **Clean Outro CTA & URL Fade** (`[DOMAIN_URL]`); (12) **Editorial Film Leader Countdown Ident**. Synchronized optional Web Audio harmonic sonic sting (synthesized warm marimba/pad/sub-thump), `16:9 / 9:16 / 1:1` aspect switcher, `Obsidian / Porcelain / Transparent Alpha` backdrop switcher, frame scrubber, **Export 60fps WebM & 2x PNG**, and **HTML+GSAP / Remotion TSX / AI Prompt** copy.

- Audience: Brand designers, video creators, SaaS founders, and agency teams producing polished video idents.
- Goal: Create broadcast-ready 3–5 second logo intros and outros with zero external assets and deterministic GSAP/Remotion code.
- Tone: Boutique motion-branding house: crisp geometric proportions, unhurried metallic reveals, refined acoustic polish.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/syne (OFL), @fontsource/inter (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Self-host all @fontsource font packages imported in src/main.tsx; zero external font or CDN requests.
  - Architect 18+ modular files across src/motion/ (emblems.ts 8 geometric procedural vector mark painters, stingRenderers.ts 12 deterministic `renderStingAt(ctx, w, h, t, cfg)` Canvas renderers, codeExport.ts GSAP/Remotion generators), src/audio/ (sonicLogo.ts Web Audio harmonic chimes), src/export/ (exportSting.ts), and src/components/ (StingSidebar.tsx, IdentMonitor.tsx, BrandControls.tsx).
  - Initialize playhead at `t = 0.65` (locked-up emblem + glowing light sheen) so the opening screenshot shows the finished brand ident crisply.
  - In any copyable code snippet (HTML+GSAP / Remotion TSX / CSS), ALWAYS write clean ESM package imports (e.g. `import gsap from 'gsap'` or `import { useCurrentFrame, interpolate } from 'remotion'`) and NEVER write external CDN URLs (no jsdelivr, unpkg, cdnjs, or fonts.googleapis strings anywhere in source).
  - Zero console errors, zero calendar years, zero trademarked brand names, and zero <a href='./'> links. Ensure crisp responsive layout on both 1440x900 desktop and 390x844 mobile viewports.

## Variables
- [BRAND_NAME] — Brand wordmark (default: "Monolith"). Brand name animated in all 12 logo stings
- [TAGLINE] — Brand subtitle (default: "ARCHITECTURAL SOFTWARE"). Short uppercase subtitle
- [DOMAIN_URL] — Outro web address (default: "monolith.design"). Displayed on outro end-cards
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/logo-intro-outro-stings-kit in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/logo-intro-outro-stings-kit?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/logo-intro-outro-stings-kit · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
