# Voice AI Contact Center Pitch Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 10-slide 16:9 interactive Series A/B investor presentation for [BRAND], powered by its native speech-to-speech runtime [ENGINE_NAME] delivering '[HERO_METRIC]'. Combines high-contrast sonic dark-studio visual design with three interactive investor modules (Turn-Taking Latency Waterfall Simulator, Clickable Routing & Guardrail Mesh, Live Deflection ROI Model) plus full keyboard/PDF presentation ergonomics.

- Audience: AI infrastructure venture partners, enterprise CX executives, and BPO operations leaders evaluating voice latency, accuracy, and call-deflection unit economics.
- Goal: Prove why sub-350ms native speech-to-speech crosses the human-conversation threshold and lets enterprises model immediate call-center ROI live during the pitch.
- Tone: Sonic precision — authoritative, high-signal, tactile dark audio-engineering aesthetic.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html always emits relative ./assets/... paths
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx
  - Centralize all 10 slides, voice latency pipeline timings, multi-language guardrail layers, deflection ROI model defaults, and speaker notes inside src/content.ts keyed off [BRAND], [BRAND_SLUG], [ENGINE_NAME], [ROUND_LABEL], and [HERO_METRIC]
  - Include a dedicated @media print stylesheet in src/index.css hiding interactive bars/modals/notes and outputting all 10 slides at exact 16:9 landscape page dimensions with break-after: page

## Variables
- [BRAND] — Voice AI company name (default: "VoxPulse AI"). Invented Voice AI brand
- [BRAND_SLUG] — Lowercase domain handle (default: "voxpulse"). Used in contact email and webhook mock
- [ENGINE_NAME] — Proprietary speech runtime (default: "PulseNet-S2S Acoustic Core"). Core voice engine name
- [ROUND_LABEL] — Funding stage eyebrow (default: "Series A · Autonomous Voice Operations"). Confidential deck badge
- [HERO_METRIC] — Lead latency proof claim (default: "310ms Human-Speed Turn Taking"). Anchor metric on cover slide
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/voice-ai-contact-center-pitch-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/voice-ai-contact-center-pitch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/voice-ai-contact-center-pitch-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
