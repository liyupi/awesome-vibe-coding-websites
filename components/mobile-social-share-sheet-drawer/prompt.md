# Mobile Social Share Sheet Drawer

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure zero-chrome standalone Mobile Frosted Native Share Sheet Drawer UI component centered cleanly on a bright frosted daylight studio stage (#F5F7FA) for [BRAND] sharing '[ITEM_TITLE]' ('[ITEM_SUBTITLE]', custom link '[SHARE_URL]'). Features a translucent glass preview card with bespoke geometric artwork and copyable link pill, a horizontal quick-contact avatar row with custom illustrated vector portraits and spring check selection, five generic trademark-free channel action tiles (Copy Link, Save Poster with real offline Canvas PNG download, QR Code toggling an inline scannable procedural SVG QR view, Email, and Quick-Send), and a floating '[COPIED_LABEL]' micro-toast — paired with ONE compact floating Controls and Code pill strictly at fixed bottom-4 right-4.

- Audience: Mobile UI engineers, design systems designers, and indie makers building frosted glass share drawers and tactile link-sharing flows in React and TypeScript.
- Goal: Deliver a museum-grade, zero-chrome frosted mobile share sheet component featuring optical glass translucency, spring-animated multi-contact selection, live Copied micro-toast choreography, offline Canvas poster export, deterministic scannable procedural QR code view, and copyable self-contained TSX code.
- Tone: Luminous, frosted optical glass clarity with calm architectural minimalism and crisp tactile micro-feedback.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so static paths resolve cleanly on any subpath with zero source maps.
  - Import @fontsource/plus-jakarta-sans (400, 500, 600, 700) and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx and map them as sans and mono in tailwind.config.ts.
  - Centralize all default variables ([BRAND], [ITEM_TITLE], [ITEM_SUBTITLE], [SHARE_URL], [COPIED_LABEL]), 6 fictional quick-contact profiles (Maya Lin, Owen Hart, Priya Nair, Kenji Sato, Elena Cruz, Samira Cole) with distinct vector avatar palette tokens, and the 5 generic channel definitions (Copy Link, Save Poster, QR Code, Email, Quick-Send) in src/content.ts.
  - Implement a deterministic scannable-style QR code SVG generator in src/lib/qrMatrix.ts (pure TypeScript 25x25 matrix with authentic 7x7 corner finder squares, separators, timing patterns, alignment square, and deterministic bit encoding from the current share URL so editing the URL visibly updates the QR pattern with zero external packages or requests).
  - Implement an offline HTML Canvas share-poster generator in src/lib/posterExport.ts that draws a crisp 1200x630 frosted daylight share poster card using bundled fonts and geometric shapes and downloads a PNG file cleanly with zero tainted-canvas calls.
  - Implement a lightweight Web Audio API sound synthesizer in src/lib/shareAudio.ts that activates lazily after first user gesture, honors a visible mute button, and synthesizes crisp glass pops on contact selection, a bright double-tick on Copy Link, and a gentle chime on Send or Save Poster.
  - Guard all spring badge pops, radar pulses, and toast entrance keyframes cleanly under @media (prefers-reduced-motion: reduce).

## Variables
- [BRAND] — Fictional workspace or publisher name (default: "Solstice Studio"). Short invented creative studio label shown in the share preview badge and exported poster.
- [ITEM_TITLE] — Shared resource card headline (default: "Nordic Acoustic Study"). Title of the shared page, deck, or project displayed inside the top link preview card.
- [ITEM_SUBTITLE] — Shared resource metadata line (default: "Interactive design kit · 14 frames"). Short neutral metadata line with zero calendar dates or years.
- [SHARE_URL] — Custom shareable URL string (default: "solstice.studio/s/nordic-study"). Fictional share link copied on click and encoded into the procedural SVG QR matrix.
- [COPIED_LABEL] — Copy confirmation micro-toast text (default: "Copied!"). Short positive confirmation message displayed in the floating micro-toast.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-social-share-sheet-drawer in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/mobile-social-share-sheet-drawer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-social-share-sheet-drawer · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
