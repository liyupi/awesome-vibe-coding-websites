# Climate Grid Battery Storage Pitch Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 10-slide 16:9 industrial Nordic clean-energy & grid-scale battery storage (BESS) investor presentation deck featuring keyboard/touch/grid navigation, collapsible speaker notes, an interactive 24-Hour Solar/Wind Arbitrage & Peak-Shaving SVG Dispatch Simulator slide, an interactive MWh Scale & CapEx/IRR Economics Explorer slide, and landscape PDF Print export.

- Audience: Infrastructure private equity funds, green project-finance banks, regional utility transmission operators, and clean-tech institutional investors.
- Goal: Demonstrate compelling grid-stabilization engineering and durable 15-year contracted + arbitrage infrastructure returns inside a tactile, interactive 16:9 deck.
- Tone: Industrial Nordic precision—calm, bankable, mathematically crisp, and grounded in megawatts, frequency response milliseconds, and contracted cashflows.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist`. No backend, no server code, no external APIs.
- Setup:
  - npm install

## Variables
- [BRAND] — Energy infrastructure company (default: "NordVolt Grid"). Invented grid-scale battery storage developer
- [PROJECT_TITLE] — Flagship storage deployment (default: "Skagerrak 200 MWh Substation Reserve"). Headline BESS project title
- [REGION] — Grid market region (default: "Northern Europe & North Sea Grid"). Target utility transmission territory
- [FOUNDER] — Executive lead (default: "Henrik Solberg, Co-Founder & CEO"). Invented clean-energy executive name and title
- [TARGET_IRR] — Headline equity return (default: "15.8% Levered IRR"). Projected infrastructure project IRR
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/climate-grid-battery-storage-pitch-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/climate-grid-battery-storage-pitch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/climate-grid-battery-storage-pitch-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
