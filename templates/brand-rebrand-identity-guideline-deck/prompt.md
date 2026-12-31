# Brand Rebrand Identity Guideline Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 12-slide 16:9 Swiss-editorial global brand identity and rebrand guideline presentation deck for [BRAND], prepared by [STUDIO_NAME] as [EDITION_TAG]. Combines warm archival paper minimalism and bold vermilion-cobalt typographic discipline with a live global Light/Dark brand polarity switch, full keynote controls (arrows, overview grid, speaker notes + timer, fullscreen, 12-page 16:9 print-to-PDF), and four embedded interactive design-system sandboxes (logo clear-space grid inspector, modular type-scale editor, WCAG contrast tester, and motion easing signature previewer).

- Audience: Executive brand committees, CMOs, creative directors, product design leads, and global marketing teams reviewing and approving a complete corporate identity system.
- Goal: Transform a brand guideline proposal from a static PDF into a tactile, verifiable browser keynote where decision-makers inspect logo geometry, test typography and contrast ratios live, preview motion signatures, toggle Light/Dark polarity across mockups, and export a crisp 12-page PDF manual.
- Tone: Editorial, architectural, authoritative, calm, and meticulously structured — Swiss typographic clarity with concrete design metrics and zero marketing fluff.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so relative assets load cleanly under any subpath with zero source maps
  - Import @fontsource/fraunces (400, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/ibm-plex-mono (400, 500, 600) directly in src/main.tsx — never reference external font CDNs
  - Configure Tailwind theme fontFamily tokens: serif ('Fraunces'), sans ('Plus Jakarta Sans'), mono ('IBM Plex Mono') and CSS custom properties on root/theme container so the global Light (Warm Archival Paper) and Dark (Carbon Foundry) brand polarity toggle transitions cleanly across all 12 slides
  - Centralize all slide headlines, audit metrics, brand principles, logo geometry rules, color swatches, modular scale defaults, motion curves, rollout phases, and speaker notes inside one typed src/content.ts module
  - Sync active slide state with hash URLs (#/slide/1 through #/slide/12), defaulting to Slide 1 when opened with no hash or an out-of-range hash
  - Add a dedicated @media print stylesheet with @page { size: 16in 9in; margin: 0; } that hides all presentation chrome, drawers, modals, and attribution credit, mounts all 12 slides sequentially in full 16:9 print frames with break-after: page, and forces print-color-adjust: exact

## Variables
- [BRAND] — Rebrand client name (default: "Monolith Foundry"). Fictional brand undergoing identity renewal, displayed across logo specimens, mockups, and headers.
- [TAGLINE] — Brand proposal headline (default: "Architectural Clarity for a Modern Global System"). Editorial cover thesis displayed on Slide 01.
- [EDITION_TAG] — Document edition badge (default: "Identity System Proposal · Edition 04"). Document edition label shown in the cover pill and slide micro-header without calendar years.
- [STUDIO_NAME] — Design studio name (default: "Kestrel Design Office"). Fictional identity design studio preparing the brand manual.
- [CONTACT_EMAIL] — Brand desk contact email (default: "brand@monolithfoundry.example"). Fictional brand governance email on Slide 12 with copy-to-clipboard confirmation.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/brand-rebrand-identity-guideline-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/brand-rebrand-identity-guideline-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/brand-rebrand-identity-guideline-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
