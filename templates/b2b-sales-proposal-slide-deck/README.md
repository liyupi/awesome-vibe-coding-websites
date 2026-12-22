# B2B Sales Proposal Slide Deck

> A 12-slide interactive B2B sales proposal deck with clickable architecture, live ROI calculator, and PDF print.

<a href="https://vibefather.ai/templates/b2b-sales-proposal-slide-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/b2b-sales-proposal-slide-deck/4ff7af8b-18c8-451d-81f4-d3ae68501133/webp.d3faa72c46.webp" width="100%" alt="B2B Sales Proposal Slide Deck — Interactive 12-Slide B2B Sales Proposal Deck built by GLM-5.4 and Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/b2b-sales-proposal-slide-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

This interactive web presentation template turns an enterprise B2B sales proposal into a live, 12-slide browser deck that prospects can explore on desktop, tablet, or mobile and export cleanly to PDF. Built for workflow automation vendors, enterprise account executives, and solutions engineers pitching mid-market or enterprise buyers, it replaces static pitch files with hands-on decision tools embedded directly inside the slides. The visual direction pairs a crisp ivory stage with deep slate typography, royal cobalt structural accents, and emerald outcome highlights, keeping every slide focused and scannable with strict visual hierarchy. Core slides walk stakeholders from executive account summary and current operational bottlenecks through an interactive SVG solution architecture diagram where clicking any pipeline node inspects latency, security controls, and integration protocols. A live ROI and payback calculator slide lets champions adjust team size and blended hourly rate with tactile sliders to update annual hours saved, net first-year return, and payback months in real time. Subsequent slides cover a 90-day phased implementation timeline, three-tier pricing and SLA comparison with seat-band toggles, anonymized enterprise case metrics, security governance checkpoints, and a clear mutual action plan. Built-in presentation controls include arrow-key, spacebar, swipe, and click navigation, a slide progress bar, a G-key thumbnail overview grid, an N-key presenter notes drawer with a live elapsed timer, F-key fullscreen mode, and a landscape print stylesheet rendering one slide per page. Swap the vendor, prospect, product name, and deal metrics in one central content file to tailor the deck for any enterprise opportunity.

| | |
|---|---|
| Category | [Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) |
| Site type | [Slide Deck](../../types/slides.md), [SaaS](../../types/saas.md) |
| Style | [Editorial](../../styles/editorial.md), [Minimal](../../styles/minimal.md) |
| Effects | Page Transitions, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.4](../../models/glm-5-4.md) in ZCode, <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/b2b-sales-proposal-slide-deck?case=4ff7af8b-18c8-451d-81f4-d3ae68501133&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/b2b-sales-proposal-slide-deck/4ff7af8b-18c8-451d-81f4-d3ae68501133/shot_desktop.11b462dbf0.webp" width="100%" alt="B2B Sales Proposal Slide Deck — Cloud security enterprise proposal, built by GLM-5.4 in ZCode"></a><br>
<b>Cloud security enterprise proposal</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.4 in ZCode · <a href="https://vibefather.ai/templates/b2b-sales-proposal-slide-deck?case=4ff7af8b-18c8-451d-81f4-d3ae68501133&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/b2b-sales-proposal-slide-deck?case=3554da52-820a-42e8-ad8a-3053879515d3&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/b2b-sales-proposal-slide-deck/3554da52-820a-42e8-ad8a-3053879515d3/shot_desktop.7fa76b3b74.webp" width="100%" alt="B2B Sales Proposal Slide Deck — Workflow automation sales pitch, built by Gemini 4 Neon in Antigravity"></a><br>
<b>Workflow automation sales pitch</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/b2b-sales-proposal-slide-deck?case=3554da52-820a-42e8-ad8a-3053879515d3&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Vendor brand name | RelayWorks |
| `[PROSPECT]` | Prospect company name | Meridian Freight |
| `[PRODUCT_CATEGORY]` | Solution category | Enterprise Workflow Automation |
| `[ACV_RANGE]` | Target annual contract value | $84,000 / year |
| `[CONTACT_EMAIL]` | Account executive email | enterprise@relayworks.example |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add b2b-sales-proposal-slide-deck` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A workflow automation vendor: set BRAND and PRODUCT_CATEGORY to your platform, then rewrite the five architecture nodes with your own integration protocols and security controls.
- An enterprise account executive at a cloud security firm: swap the bottleneck cards for your prospect's audit findings and adjust the ROI sliders to their security operations headcount.
- A solutions engineer preparing a champion self-review: replace the case metrics slide with anonymized outcomes from your own deployments and link CONTACT_EMAIL to your calendar.
- A procurement-facing founder: keep the three-tier pricing and SLA comparison, set ACV_RANGE to your deal size, and rewrite the mutual action plan with your signature milestones.

## FAQ

### How do I customize the B2B Sales Proposal Slide Deck for a specific prospect?
Swap five variables in the central deck content: BRAND, PROSPECT, PRODUCT_CATEGORY, ACV_RANGE and CONTACT_EMAIL. The cover headline, executive dossier card, pricing slide and closing contact all pull from those values. Then rewrite the bottleneck cards, architecture nodes, ROI inputs and case metrics to match what you learned in discovery, keeping the same length and tone. All copy lives in one content file, so the whole deck updates without touching layout.

### Is there a free interactive sales proposal template I can build with AI?
Yes. The B2B Sales Proposal Slide Deck is a free template on VibeFather: its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. Commercial or client use needs Pro. You can add it to a project with npx vibefather add b2b-sales-proposal-slide-deck, or paste the published prompt into an AI coding agent and let it build the deck.

### What does the interactive ROI calculator in this proposal deck actually calculate?
The ROI slide gives your champion sliders for team size and blended hourly rate. As they move them, the deck updates annual hours saved, net first-year return and payback months in real time, with smooth number transitions on the readouts. It is a browser-side calculation built into the slide, so no backend or external API is involved. Edit the starting assumptions in the deck content to match your own deal economics.

### Can I present this deck live and print it as a PDF for procurement?
The B2B Sales Proposal Slide Deck includes presenter tooling: arrow keys, spacebar, swipe and click navigation, a slide progress bar, a G-key thumbnail overview grid, an N-key notes drawer with an elapsed timer, and F-key fullscreen. A landscape print stylesheet renders one slide per page, so the Print PDF button in the top bar gives procurement a clean 16:9 handout. Notes and navigation chrome are hidden in print.

### What should I change first in the B2B Sales Proposal Slide Deck before sending it to a buyer?
Start with the five variables, then the executive dossier on slide one: target scope, proposed investment and projected year-one net value set the frame for everything after. Next replace the four bottleneck cards and the cost-breakdown chart with figures from your own scoping, and adjust the ROI slider defaults. Finally, update the 90-day timeline, pricing tiers and mutual action plan so the closing slides match your real commercial terms.

### How do I build a B2B sales proposal slide deck template with AI?
Copy the prompt from this page or run npx vibefather add b2b-sales-proposal-slide-deck, replace [BRAND], [PROSPECT], [PRODUCT_CATEGORY] and [ACV_RANGE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the B2B Sales Proposal Slide Deck template demo?
The Cloud security enterprise proposal case was built by GLM-5.4 in ZCode; the Workflow automation sales pitch case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the B2B Sales Proposal Slide Deck template use?
B2B Sales Proposal Slide Deck is a single-page website template tailored for lead generation and product launches, built with React and Tailwind CSS and page transitions and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the B2B Sales Proposal Slide Deck template for a client or a business?
The B2B Sales Proposal Slide Deck template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the B2B Sales Proposal Slide Deck template work on mobile?
Yes. Every B2B Sales Proposal Slide Deck build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) · [B2B Sales Proposal Slide Deck on VibeFather](https://vibefather.ai/templates/b2b-sales-proposal-slide-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
