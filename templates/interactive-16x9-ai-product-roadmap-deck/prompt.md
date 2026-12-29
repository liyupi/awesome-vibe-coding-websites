# Interactive 16x9 AI Product Roadmap Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 12-slide 16:9 interactive AI product strategy and multi-quarter roadmap presentation deck for [BRAND], presenting [DECK_TITLE] across [HORIZON_SPAN]. Features full keynote controls (keyboard arrows, Space, Home, End, touch swipe, G thumbnail grid, N speaker notes with live timer, F fullscreen, and clean 1-slide-per-page @media print PDF export), plus interactive milestone dependency filtering, a live resource allocation vs impact simulator, a clickable architecture stack, and a segment-switchable customer adoption funnel.

- Audience: Board members, executive leadership teams, enterprise design-partner customers, and product engineering stakeholders reviewing multi-quarter AI strategy.
- Goal: Present a clear, authoritative 12-slide narrative with restrained Swiss density while letting presenters interactively explore dependencies, trade-off scenarios, and cohort conversion right inside the live deck.
- Tone: Disciplined, architectural, executive, and evidence-led — International Swiss precision without bloated paragraphs or generic startup buzzwords.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so all bundled assets load via relative paths with zero source maps.
  - Import self-hosted weights from @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Configure tailwind.config.js fontFamily tokens: display ('Space Grotesk', system-ui, sans-serif), sans ('Inter', system-ui, sans-serif), and mono ('JetBrains Mono', monospace).
  - Centralize all 12 slides' structured content, roadmap milestones and dependency edges, simulator formulas, adoption funnel cohorts, architecture layer specs, risk entries, and speaker notes scripts in src/content.ts.
  - Include a dedicated @media print stylesheet in src/index.css that hides interactive deck chrome/drawers and prints all 12 slides as crisp 16:9 landscape pages (one slide per page, break-after: page) so browser Print -> Save as PDF works cleanly.

## Variables
- [BRAND] — Company name (default: "Auralyn Systems"). Fictional AI platform or enterprise systems company name
- [DECK_TITLE] — Keynote deck title (default: "Autonomous Enterprise AI Product Strategy"). Primary cover headline and top bar title
- [PRESENTER] — Presenter name and title (default: "Elena Rostova, VP of Product"). Fictional executive presenter attribution
- [HORIZON_SPAN] — Planning horizon label (default: "Quarter 1 – Quarter 4 · Horizon 1–3"). Relative quarter and horizon range with zero calendar years
- [NORTH_STAR_METRIC] — North-star outcome metric (default: "$42M Target Net New ARR"). Primary headline strategic target highlighted in the deck
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/interactive-16x9-ai-product-roadmap-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/interactive-16x9-ai-product-roadmap-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/interactive-16x9-ai-product-roadmap-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
