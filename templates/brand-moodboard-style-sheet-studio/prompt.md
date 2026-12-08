# Brand Moodboard Style Sheet Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Rapid brand-direction moodboard and visual style-sheet one-sheet studio for [BRAND], a fictional brand designer workstation. Opens immediately above the fold at 1440x900 into a tactile two-pane creative studio: (1) Sticky 56px Top Bar featuring geometric swatch emblem + [BRAND] wordmark, 3 one-click Starter Direction Preset pills ('Direction 01 · Editorial Luxury' / 'Direction 02 · Swiss Industrial' / 'Direction 03 · Botanical Craft'), 'Export 2x PNG' button (genuinely renders the live 16:9 style-sheet board at 2560x1440 via pure offscreen HTML5 Canvas 2D with zero taint), 'Print / Save PDF' button (landscape single-page @media print CSS), and 'Saved Directions (N)' drawer trigger persisted in localStorage; (2) Left Live Direction Editor Rail (400px desktop, Edit/Board tab switch on 390px mobile) with tabs for Identity (Client Brand Name [CLIENT_BRAND], Positioning Tagline [CLIENT_TAGLINE], Direction Title), Color System (5 editable hex color pickers with automatic WCAG AA/AAA contrast badges and proportional ratio sliders), Typography & Textures (switch 3 bundled font pairings — Editorial Serif + Sans / Swiss Grotesque + Mono / Display + Humanist — and pick 3 tactile procedural texture chips: Paper Grain, Brushed Brass, Ribbed Glass, Raw Linen, Honed Stone, Matte Obsidian), Brand Voice & Mood (4 interactive spectrum sliders: Restraint↔Expressive, Heritage↔Avant-Garde, Warm↔Clinical, Editorial↔Playful + optional local FileReader image mood-tile uploader); (3) Right 16:9 Live Presentation Style-Sheet Board updating live on every tweak, framed like an agency client deck plate displaying Brand Lockup & Positioning, 5-Swatch Proportional Color Strip with Hex/RGB/WCAG codes, Live Typographic Specimen (H1/H2/Body/Mono), 3 Tactile Material/Mood Tiles, Mini UI Component Preview (Primary Button + Badge + Card in the live palette), and Brand Voice Spectrum Bars; (4) Slide-Over Saved Directions Drawer pre-seeded with 3 client directions in localStorage plus compact desk footer ([STUDIO_EMAIL], zero dates/years).

- Audience: Brand designers, freelance art directors, creative agencies, and founders aligning on visual brand direction before building full design systems.
- Goal: Replace slow slide-tool assembly with a dedicated, tactile style-sheet generator that produces client-ready 16:9 moodboards and exports crisp 2x PNG and landscape PDF completely offline.
- Tone: Tactile, art-directed, luminous, effortless — boutique design studio craft desk.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/space-grotesk (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/cormorant-garamond (400, 500, 600), @fontsource/space-grotesk (500, 600, 700), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Build src/lib/exportStyleSheetPng.ts rendering the exact live 16:9 moodboard style sheet onto a 2560x1440 offscreen HTML5 Canvas 2D (including color bars, WCAG labels, typography specimen, procedural texture patterns, optional uploaded local images, and voice sliders) so Export 2x PNG works reliably offline.
  - Include a landscape @media print stylesheet (@page { size: 16in 9in landscape; margin: 0; }) printing the single 16:9 board cleanly; persist saved directions in localStorage.

## Variables
- [BRAND] — Moodboard studio app name (default: "TactileBoard"). Fictional brand moodboard & style-sheet studio name
- [CLIENT_BRAND] — Default client brand on board (default: "SABLE BOTANICALS"). Fictional client brand featured on starter style sheet
- [CLIENT_TAGLINE] — Default client tagline (default: "Architectural formulations distilled from cold-pressed coastal botanicals."). Concise brand positioning line
- [DIRECTION_LABEL] — Starter direction name (default: "Direction 01 · Quiet Editorial Luxury"). Default pitch direction title
- [STUDIO_EMAIL] — Studio desk email (default: "art@tactileboard.example"). Fictional studio email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/brand-moodboard-style-sheet-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/brand-moodboard-style-sheet-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/brand-moodboard-style-sheet-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
