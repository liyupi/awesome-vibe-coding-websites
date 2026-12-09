# 3D Apparel Mockup Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An interactive Three.js 3D apparel and merch mockup studio for [BRAND] presenting [COLLECTION_NAME] ([CITY]) with live customizable chest artwork '[GRAPHIC_HEADLINE]'. Styled in crisp architectural daylight concrete with bold international cobalt and acid chartreuse precision controls, users orbit and inspect four procedural sculpted 3D garments (Heavyweight Hoodie, Boxy Tee, Structured Cap, Canvas Tote) with procedural cotton fleece/jersey bump weaves, live garment colorway swatches, real-time chest/back graphic editor (custom text, font style, built-in vector marks, or local PNG/SVG file upload mapped onto CanvasTexture), print-method selector (Screen Print / Puff Ink / Embroidery sheen), camera angle presets, wholesale unit-price calculator, and true offline high-DPI PNG mockup export (Studio Backdrop or Transparent Alpha).

- Audience: Streetwear founders, DTC apparel brands, indie designers, event organizers, and creative agencies previewing merch drops and generating store photography.
- Goal: Deliver a tactile, commercially practical 3D merch studio that looks like a flagship design tool on frame 1 and produces genuine production-ready mockup PNGs offline.
- Tone: Editorial streetwear studio, crisp Swiss industrial precision, tactile, zero gimmicks.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/syne (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative assets resolve cleanly anywhere.
  - Import @fontsource/syne (600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) directly in src/main.tsx.
  - Configure WebGLRenderer with antialias: true, alpha: true, preserveDrawingBuffer: true, PCFSoftShadowMap, ACESFilmicToneMapping, and a crisp Canvas2D fallback if WebGL fails — zero console errors.
  - Generate procedural fabric weave bump/roughness CanvasTextures (480gsm French Terry Fleece, 260gsm Heavy Jersey, Twill Cap Cotton, Heavy Duck Canvas) and composite live artwork/typography/uploaded logos onto high-resolution garment UV CanvasTextures in real time so exports stay 100% same-origin untainted.
  - Centralize brand variables, garment colorway palettes, built-in vector graphic stamps, print-technique pricing tiers, and lighting presets in src/content.ts.
  - Include a clean @media print production tech-pack stylesheet plus offline 2x PNG mockup download supporting both Studio Cyclorama and Transparent PNG modes.

## Variables
- [BRAND] — Apparel blank studio name (default: "Loomform"). Invented merch blank or studio platform name
- [COLLECTION_NAME] — Active drop or kit title (default: "Heavyweight Drop 01"). Header pill label for the active apparel capsule
- [GRAPHIC_HEADLINE] — Default chest graphic text (default: "STUDIO 04"). Short bold text rendered live on the 3D garment chest
- [CITY] — Atelier city credit (default: "Portland"). City credit on the garment neck label and spec sheet
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-apparel-mockup-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-apparel-mockup-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-apparel-mockup-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
