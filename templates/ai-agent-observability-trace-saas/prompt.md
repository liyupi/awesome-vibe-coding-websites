# AI Agent Observability Trace SaaS

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a high-conversion commercial dark developer SaaS landing page for [BRAND], an AI agent observability, execution trace waterfall, and token-cost optimization platform. The hero centers on a genuinely interactive agent execution waterfall debugger where visitors click spans (Planner -> Tool Call -> Retrieval -> Synthesizer) to inspect prompts, latency bottlenecks, and token-cost deltas, paired with a monthly token-volume pricing slider, copyable SDK integration tabs, an enterprise security topology matrix, and a free-tier workspace signup modal.

- Audience: AI platform engineers, CTOs, LLM infrastructure leads, and founding engineers shipping production multi-step AI agents who need deterministic latency debugging and token cost control.
- Goal: Demonstrate instant trace-level observability value through a live clickable hero debugger, quantify token-cost savings interactively, and convert engineering visitors into free-tier workspace signups.
- Tone: Technical, razor-sharp, metric-backed, and calm: built by systems engineers for systems engineers, avoiding vague AI buzzwords.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so static assets resolve cleanly on relative paths with zero source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) directly inside src/main.tsx.
  - Configure tailwind.config.js fontFamily tokens for display ('Space Grotesk'), sans ('Inter'), and mono ('JetBrains Mono'), alongside custom precision dark obsidian and luminous cyan/emerald palette tokens.
  - Store all copy, synthetic multi-step trace runs, span prompts, SDK code snippets using [BRAND_SLUG], pricing formulas, and enterprise security matrix items in src/content.ts so variable swaps update every view consistently.
  - Ensure strict overflow-x: clip on body, responsive min-w-0 flex/grid children, and scrollable or cleanly wrapped code/waterfall panels so 1440px desktop and 390px mobile render with zero horizontal page overflow.

## Variables
- [BRAND] — Observability SaaS brand name (default: "TraceLoom"). Fictional AI observability platform name displayed in header, debugger chrome, SDK docs, and footer.
- [BRAND_SLUG] — Lowercase CLI and package slug (default: "traceloom"). Used inside SDK install commands, environment variables, and import paths.
- [HERO_HEADLINE] — Hero primary headline (default: "Trace every agent turn. Cut token waste in half."). Concise, engineering-focused headline above the live trace debugger.
- [HQ_CITY] — Company office city (default: "Seattle, WA"). Fictional headquarters location displayed in the footer.
- [PRIMARY_CTA] — Primary signup button label (default: "Start Free Workspace"). Label for buttons that open the free-tier workspace signup modal.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/ai-agent-observability-trace-saas in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/ai-agent-observability-trace-saas?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/ai-agent-observability-trace-saas · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
