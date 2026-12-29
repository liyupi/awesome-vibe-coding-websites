# AI Voice Dubbing Cloud SaaS Website

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A flagship warm-humanist SaaS website for [BRAND], an AI multilingual voice dubbing and acoustic studio cloud platform featuring a real Web Audio synthesized voice previewer, an interactive multi-language lip-sync timeline scrubber, developer SDK showcase, and live minute/seat pricing calculator.

- Audience: Media localization teams, documentary filmmakers, creator studios, and product engineers integrating multilingual voice dubbing APIs.
- Goal: Let visitors immediately hear and scrub interactive studio dubbing capabilities on the landing page and estimate monthly localization costs before starting a studio trial.
- Tone: Warm, articulate, tactile, editorial studio craft — confident like an analog mastering console rather than clinical enterprise software.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so dist/ runs cleanly under any static subpath with zero source maps.
  - Import @fontsource/fraunces (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) directly in src/main.tsx.
  - Store all copy, voice personas, dubbing language lanes, pricing tiers, SDK snippets, testimonials, and FAQ items in src/content.ts keyed off [BRAND], [BRAND_SLUG], [HEADLINE], [PRIMARY_CTA], and [CONTACT_EMAIL].
  - Implement pure client-side Web Audio API formant synthesis in src/audio/voiceSynth.ts; never auto-play on mount — create or resume AudioContext only on explicit user click, with clean teardown and mute controls.
  - Add prefers-reduced-motion media query handling across CSS transitions and Canvas requestAnimationFrame loops.

## Variables
- [BRAND] — Platform name (default: "CadenceLoom"). Short invented product name for the voice dubbing SaaS.
- [BRAND_SLUG] — CLI & SDK slug (default: "cadenceloom"). Lowercase identifier used in package names, endpoints, and code snippets.
- [HEADLINE] — Hero headline (default: "Dub every story in thirty languages, with one unmistakable voice."). Editorial serif headline in the hero left column.
- [PRIMARY_CTA] — Primary action button (default: "Open Voice Studio"). Main button label in navigation and hero.
- [CONTACT_EMAIL] — Contact email (default: "studio@cadenceloom.example"). Enterprise contact address in footer and modal.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/ai-voice-dubbing-cloud-saas-website in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/ai-voice-dubbing-cloud-saas-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/ai-voice-dubbing-cloud-saas-website · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
