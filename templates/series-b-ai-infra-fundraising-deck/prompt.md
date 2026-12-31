# Series B AI Infra Fundraising Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 12-slide 16:9 institutional Series B fundraising presentation deck for [BRAND], a fictional high-throughput AI inference cloud platform raising [ROUND_TARGET] at [HEADLINE_ARR]. Engineered as a crisp browser-native keynote with full keyboard navigation, thumbnail overview grid, speaker notes with live timer, fullscreen mode, one-slide-per-page print-to-PDF stylesheet, and live interactive financial, topology, benchmark, cohort, and capital-allocation sandboxes.

- Audience: Institutional Series B venture partners, growth-equity investment committees, and technical diligence leads evaluating enterprise AI infrastructure.
- Goal: Deliver an unmistakable, board-ready interactive fundraising narrative where investors can test unit-economics sensitivity, inspect global cluster latency, examine enterprise cohort expansion, and print a clean 12-page PDF takeaway.
- Tone: Institutional, precise, quantitative, restrained, and technically authoritative — zero hype, zero filler, every slide anchored by concrete numbers and interactive proof.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so relative assets work under any subpath with zero source maps
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) directly in src/main.tsx — never reference external font CDNs
  - Configure Tailwind theme fontFamily tokens: display ('Space Grotesk'), sans ('Inter'), mono ('JetBrains Mono') and custom color tokens matching the exact obsidian, cyan, and amber palette
  - Centralize all slide titles, copy, KPIs, benchmark series, cluster telemetry, cohort matrices, leadership profiles, default sandbox parameters, and speaker notes inside one typed src/content.ts module so users can swap brand data in one place
  - Sync active slide state with hash URLs (#/slide/1 through #/slide/12), defaulting to Slide 1 whenever opened with no hash or an out-of-range hash
  - Add a dedicated @media print stylesheet using @page { size: 16in 9in; margin: 0; } that hides all presentation chrome, drawers, and modals, mounts all 12 slides sequentially in full 16:9 print containers with break-after: page, and forces print-color-adjust: exact

## Variables
- [BRAND] — Company name (default: "Helix Compute"). Fictional AI infrastructure company name shown in the deck header, wordmark, charts, and data room card.
- [TAGLINE] — Cover thesis headline (default: "Sub-20ms Deterministic AI Inference at Planetary Scale"). Concise one-line institutional positioning statement featured on Slide 01.
- [ROUND_TARGET] — Fundraising round target (default: "$85M Series B"). Round size and stage displayed on the cover badge and Slide 12 capital allocator.
- [HEADLINE_ARR] — Headline ARR metric (default: "$42.8M Run-Rate ARR"). Lead commercial traction metric shown on Slide 01 and Slide 06.
- [CONTACT_EMAIL] — Investor relations email (default: "ir@helixcompute.example"). Fictional data-room contact address on Slide 12 with copy-to-clipboard confirmation.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/series-b-ai-infra-fundraising-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/series-b-ai-infra-fundraising-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/series-b-ai-infra-fundraising-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
