# AI Short Clip Repurposing SaaS Landing

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a high-conversion precision-dark SaaS commercial landing page for [BRAND], an AI long-form video-to-short-clip and dynamic auto-captioning studio tailored for [PRODUCT_FOCUS]. The hero centers on a fully interactive browser clipping workbench where visitors pick from 3 sample episodes (or simulate dropping a local recording), watch AI highlight peaks light up an HTML5 Canvas waveform, switch between 3 generated short clips with live animated word-pop captions and active-speaker reframing, toggle aspect ratios (9:16, 1:1, 16:9) and caption styles, and inspect a 4-dimension virality score breakdown. Follow with a 4-card interactive feature bento, a live time-saved & cost-reduction ROI calculator, a 6-card creator production testimonial wall, a 3-tier Monthly/Annual pricing table ([PRO_PRICE_MONTHLY]/mo monthly vs [PRO_PRICE_ANNUAL]/mo annual for Creator Pro), technical FAQs, and an interactive trial workspace setup modal.

- Audience: Podcast producers, independent video educators, media agencies, B2B content teams, and SaaS founders evaluating an automated short-form clipping and captioning pipeline.
- Goal: Prove product speed and caption craft inside the first viewport via a hands-on clipping simulator, quantify weekly hours and budget saved in the ROI calculator, and drive high-intent signups into the Creator Pro or Studio Team trial modal.
- Tone: Razor-sharp, technical, high-velocity, and credible — like a precision developer and video-engineering tool built for daily production teams, never bloated marketing fluff.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so static assets resolve reliably from any nested path with zero source maps.
  - Import self-hosted Fontsource faces in src/main.tsx: @fontsource/space-grotesk/500.css, 600.css, 700.css, @fontsource/inter/400.css, 500.css, 600.css, 700.css, and @fontsource/jetbrains-mono/400.css, 500.css, 600.css.
  - Configure tailwind.config.js custom tokens for display ('Space Grotesk'), sans ('Inter'), mono ('JetBrains Mono'), obsidian canvas (#07080C), precision slate (#0E1118), hairline border (#242B3D), electric violet (#7C5CFF), luminous cyan (#22D3EE), virality mint (#34D399), and signal amber (#F59E0B).
  - Centralize all brand variables, 3 sample episodes (with 3 clips each, timed word arrays, virality sub-scores, and waveform envelopes), workflow features, testimonials, pricing plans, and FAQs inside src/content.ts.
  - Implement a lightweight src/lib/sound.ts Web Audio synthesizer for soft UI ticks, AI scan pulse sweeps, clip-switch detents, and workspace launch chimes. Audio initializes strictly after a user click and obeys the header SFX toggle.
  - Verify zero horizontal overflow across 1440x900 desktop and 390x844 mobile viewports using overflow-x-clip on root wrappers and responsive Canvas sizing with ResizeObserver.

## Variables
- [BRAND] — SaaS product name (default: "CutPulse Studio"). Fictional AI video clipping and auto-caption SaaS brand name.
- [PRODUCT_FOCUS] — Primary source content type (default: "Podcasts, Interviews & Long-Form Video"). Type of long-form recordings the product turns into short clips.
- [PRO_PRICE_MONTHLY] — Creator Pro monthly price (default: "$29"). Monthly subscription rate for the featured Pro plan.
- [PRO_PRICE_ANNUAL] — Creator Pro annual rate (per month) (default: "$19"). Discounted monthly equivalent when billed annually.
- [PRIMARY_CTA] — Primary conversion button text (default: "Start Free Trial"). Short high-conviction CTA shown in header, hero, and closing banner.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/ai-short-clip-repurposing-saas-landing in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/ai-short-clip-repurposing-saas-landing?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/ai-short-clip-repurposing-saas-landing · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
