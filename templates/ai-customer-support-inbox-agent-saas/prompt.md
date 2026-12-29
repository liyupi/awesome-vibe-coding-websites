# AI Customer Support Inbox Agent SaaS

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A high-conversion warm humanist SaaS landing page for [BRAND], an autonomous customer support inbox and instant knowledge-base resolution agent headquartered in [CITY]. The hero showcases an interactive multi-ticket inbox simulator where visitors click 3 realistic customer issues to observe live order lookups, verified policy citations, empathetic draft generation, and human-in-the-loop escalation, paired with a live monthly support savings calculator and routing guardrail studio.

- Audience: Heads of Customer Experience, support operations managers, and growing e-commerce or SaaS founders seeking fast, empathetic AI ticket resolution without sacrificing brand voice or refund safety.
- Goal: Demonstrate grounded accuracy, warm human tone, and clear financial return within seconds so visitors test live tickets, model their own monthly cost savings, and book a guided sandbox.
- Tone: Warm, articulate, grounded, and reassuring—like a calm editorial workspace built around human empathy and verifiable software precision.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static subpath hosting resolves cleanly with no source maps.
  - Import @fontsource/fraunces (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/ibm-plex-mono (400, 500, 600) in src/main.tsx.
  - Keep all brand strings, simulated customer tickets, tool-lookup payloads, policy clauses, tone variants, routing rules, pricing tiers, testimonials, and FAQ answers in src/content.ts for single-file customization.
  - Render the live ticket step trace, ROI comparison bars, and interactive routing triage diagram purely in React and inline SVG with zero external APIs or images.

## Variables
- [BRAND] — Support AI product name (default: "RelayDesk AI"). Fictional autonomous customer support inbox and resolution agent brand.
- [HERO_HEADLINE] — Hero editorial headline (default: "Support that resolves in seconds and still sounds human"). Warm humanist display headline displayed above or beside the live inbox simulator.
- [CITY] — Company HQ city (default: "Portland, OR"). Location shown in the warm editorial footer.
- [PRIMARY_CTA] — Primary CTA button text (default: "Start Free Inbox Trial"). Main conversion button in the top navigation bar, hero, and pricing cards.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/ai-customer-support-inbox-agent-saas in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/ai-customer-support-inbox-agent-saas?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/ai-customer-support-inbox-agent-saas · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
