# Mobile Draggable Bottom Snap Sheet

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A standalone, zero-chrome Mobile 3-Detent Spring Bottom Sheet UI component (Peek / Half / Full) for [BRAND] spotlighting [SPOT_NAME] ([DISTRICT]) centered inside a crisp frosted mobile viewport card on a clean bright studio canvas (#F5F7FA). Delivers true pointer-capture drag-handle tracking with velocity fling snapping, rubber-band overdrag resistance, continuous dynamic frosted backdrop dim & depth scaling, smooth detent indicator pills & one-tap jump controls, and ONE compact floating Controls & Code pill strictly at fixed bottom-4 right-4 tagged with data-vf-stage-chrome.

- Audience: Mobile interaction designers, frontend engineers, and design-system teams crafting native-caliber gesture-driven frosted glass bottom sheets.
- Goal: Present one singular, museum-grade standalone frosted-daylight 3-detent snap bottom sheet at authentic reusable mobile viewport proportions, opening directly in its balanced Half detent with zero outer page chrome and clean copyable TSX/CSS snippets.
- Tone: Frosted daylight clarity, tactile gesture physics, crisp architectural minimalism, calm cartographic depth, and silky continuous interpolation.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: motion (MIT), lucide-react (ISC), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource-variable/inter (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' }.
  - Import @fontsource-variable/plus-jakarta-sans, @fontsource-variable/inter, and @fontsource-variable/jetbrains-mono directly in src/main.tsx and map them in tailwind.config.ts.
  - Centralize all configurable defaults ([BRAND], [SPOT_NAME], [DISTRICT], [ADDRESS_LINE], [STATUS_NOTE]), the 3 clickable nearby vector map pins (switching active spot seamlessly inside the sheet), detent height ratios (peek: 0.24, half: 0.54, full: 0.88), spring physics presets (Snappy, Silky, Elastic), backdrop dim intensity presets, and clean copyable TSX & CSS snippets inside src/content.ts.
  - Build the custom code-drawn sunlit topographic vector neighborhood map in src/components/VectorNeighborhoodMap.tsx, the true pointer-capture velocity-fling 3-detent spring sheet engine in src/components/SnapBottomSheet.tsx, the unified viewport container card in src/components/BottomSheetStage.tsx, and the floating bottom-right Controls & Code chrome (tagged strictly with data-vf-stage-chrome) in src/components/StageControls.tsx.

## Variables
- [BRAND] — Invented neighborhood map brand (default: "Wayfind Atlas"). Fictional local discovery guide brand displayed subtly on the floating map badge.
- [SPOT_NAME] — Featured neighborhood venue title (default: "Cedar Roastery & Courtyard"). Primary venue headline shown at all three sheet detents.
- [DISTRICT] — District and walking distance (default: "Alder Creek · 420 m away"). Concise fictional neighborhood and proximity readout beneath the title.
- [ADDRESS_LINE] — Invented street address (default: "214 Alder Terrace, Suite B"). Fictional street address revealed in Half/Full detents with one-tap copy confirmation.
- [STATUS_NOTE] — Live venue ambiance summary (default: "Open · Quiet courtyard seating"). Short relative availability note without calendar dates or years.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-draggable-bottom-snap-sheet in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/mobile-draggable-bottom-snap-sheet?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-draggable-bottom-snap-sheet · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
