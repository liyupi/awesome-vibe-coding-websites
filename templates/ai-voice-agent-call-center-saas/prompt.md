# AI Voice Agent Call Center SaaS

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A high-conversion precision-dark developer and enterprise AI voice-agent platform SaaS flagship website for [BRAND] (`[BRAND_SLUG]`), headquartered in [CITY]. Features an interactive Web Audio synthesized voice-cadence & barge-in live call demo in the hero, an interactive SVG live call-flow node simulator with animated packet routing and JSON inspection, a sub-300ms latency waveform benchmark widget across global edge regions, a tabbed developer SDK quickstart, an interactive per-minute and peak-concurrency pricing calculator slider, an enterprise architecture & compliance section, and a static sandbox request modal.

- Audience: CTOs, voice engineering leads, contact-center operations directors, and SaaS founders deploying sub-300ms autonomous phone agents at enterprise scale.
- Goal: Prove ultra-low conversational latency, natural barge-in responsiveness, inspectable call-flow orchestration, and predictable per-minute unit economics within one cohesive interactive visit so technical buyers click [PRIMARY_CTA].
- Tone: Precision dark SaaS engineering authority: obsidian optical glass, crisp telemetry monospace metrics, razor-sharp acoustic visualizations, calm enterprise confidence with zero buzzword fluff.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource-variable/space-grotesk (OFL-1.1), @fontsource-variable/inter (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' }.
  - Import @fontsource-variable/space-grotesk, @fontsource-variable/inter, and @fontsource-variable/jetbrains-mono directly in src/main.tsx.
  - Centralize all default variables ([BRAND], [BRAND_SLUG], [LATENCY_METRIC], [PRIMARY_CTA], [CITY]), the 3 interactive voice call scenarios & transcripts, 3 voice persona cadence profiles, call-flow graph nodes/edges/JSON payloads, edge-region latency benchmark tables, SDK code snippets (constructed dynamically from [BRAND_SLUG]), pricing slider volume tiers, enterprise security cards, fictional customer badges, and FAQ answers inside src/content.ts.
  - Build a zero-asset procedural Web Audio API voice-cadence synthesizer in src/lib/voiceSynth.ts that plays distinct rhythmic harmonic prosody cadences per voice persona (Warm Concierge, Crisp Support, Calm Dispatch) plus crisp barge-in interrupt tones, strictly initialized on explicit user click and cleanly stoppable/mutable.
  - Organize modular interactive widgets cleanly: src/components/HeroVoiceConsole.tsx (Canvas 2D real-time acoustic waveform + live turn transcript + voice persona switcher + Barge-In trigger), src/components/CallFlowSimulator.tsx (interactive animated SVG node graph + live JSON payload inspector), src/components/LatencyBenchmark.tsx (Canvas/SVG turn-gap waveform comparison + stacked latency breakdown), src/components/PricingCalculator.tsx (per-minute + concurrency sliders + 3 plan cards), and src/components/SandboxModal.tsx (static interactive voice sandbox & API token generator modal).

## Variables
- [BRAND] — Voice AI platform name (default: "VoxRelay AI"). Fictional developer & enterprise AI voice-agent platform brand name.
- [BRAND_SLUG] — CLI & package identifier slug (default: "voxrelay"). Lowercase package, CLI, and webhook domain handle used in SDK code samples (e.g., @voxrelay/voice-sdk).
- [LATENCY_METRIC] — Hero median turn latency (default: "248ms"). Sub-300ms median voice-to-voice turnaround metric featured in hero telemetry and benchmarks.
- [PRIMARY_CTA] — Primary conversion CTA label (default: "Launch Voice Sandbox"). Main conversion CTA button text in the header, hero, and pricing sections.
- [CITY] — Headquarters city (default: "Seattle, WA"). Fictional company headquarters displayed in the enterprise footer.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/ai-voice-agent-call-center-saas in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/ai-voice-agent-call-center-saas?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/ai-voice-agent-call-center-saas · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
