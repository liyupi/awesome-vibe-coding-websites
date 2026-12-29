# Product Design Case Study Keynote Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a 12-slide 16:9 interactive senior product designer portfolio review and UX case study keynote presentation for [BRAND], presented by [DESIGNER_NAME] ([DESIGNER_ROLE]). Featuring museum-grade Swiss editorial precision on stark alabaster and jet black with vivid cobalt accents, the deck includes full keyboard and touch navigation, a slide-overview grid (G), a live presenter notes drawer with talk timer (N), fullscreen toggle (F), print-to-PDF stylesheet, and four interactive critique slides: Before/After redesign toggle, live usability funnel lift chart, design token specimen board, and playable micro-interaction sandbox.

- Audience: Senior, staff, and principal product designers presenting UX case studies during hiring panel reviews, design critiques, and stakeholder executive readouts.
- Goal: Present a rigorous end-to-end product design case study with scannable Swiss visual hierarchy and live interactive prototypes that prove systems thinking without leaving the deck.
- Tone: Editorial, analytical, disciplined, and candid: museum exhibition placard clarity backed by concrete usability metrics and senior product trade-offs.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so static output loads cleanly on relative paths with zero source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) directly inside src/main.tsx.
  - Configure tailwind.config.js fontFamily tokens for display ('Space Grotesk'), sans ('Inter'), and mono ('JetBrains Mono'), plus stark alabaster, jet monolith, and cobalt accent color tokens.
  - Centralize all 12 slides' headlines, metrics, before/after wireframe states, cohort funnel data, design token specs, micro-interaction presets, and presenter notes in src/content.ts.
  - Include a dedicated @media print stylesheet in src/index.css that hides all interactive chrome/drawers and renders all 12 slides cleanly one 16:9 slide per landscape page (@page { size: 16in 9in; margin: 0; }, break-after: page).
  - Maintain crisp 16:9 viewport framing on 1440x900 desktop while gracefully adapting each slide to vertical non-overflowing responsive cards on 390x844 mobile with touch swipe support and zero horizontal overflow.

## Variables
- [BRAND] — Case study product name (default: "Kroma Craft"). Fictional software product featured in the UX redesign case study.
- [DESIGNER_NAME] — Presenter full name (default: "Claire Takahashi"). Fictional senior product designer presenting the portfolio review.
- [DESIGNER_ROLE] — Presenter job title (default: "Staff Product Designer"). Role label shown on the cover plate, top rail, and closing slide.
- [CASE_HEADLINE] — Cover slide case study headline (default: "Re-architecting Print Proofing from 11 Steps to 3"). Action-oriented Swiss headline summarizing the redesign scope.
- [OUTCOME_METRIC] — Signature outcome headline metric (default: "+41% Proof Approval Velocity"). Primary impact number highlighted on Slide 01 and Slide 02.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/product-design-case-study-keynote-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/product-design-case-study-keynote-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/product-design-case-study-keynote-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
