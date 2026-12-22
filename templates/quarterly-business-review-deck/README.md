# Quarterly Business Review Deck

> A 12-slide executive SaaS QBR presentation deck with SVG revenue waterfall, filterable OKRs, and print CSS.

<a href="https://vibefather.ai/templates/quarterly-business-review-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/quarterly-business-review-deck/c4518157-0ebc-4d91-8092-4850c4cc7640/webp.9833bfa4a3.webp" width="100%" alt="Quarterly Business Review Deck — Executive 12-Slide SaaS QBR Presentation Deck built by GLM-5.4 and Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/quarterly-business-review-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Designed for SaaS operations leaders, chief operating officers, and revenue teams running quarterly board or leadership meetings, this 12-slide browser presentation turns complex operating metrics into a crisp, interactive executive review. Rather than exporting static slide images that lose context during live Q&A, the deck keeps key charts and department views interactive right inside the presentation canvas while preserving a clean one-slide-per-page landscape print layout for PDF distribution. The visual language pairs a clean studio-white background with deep graphite typography, crisp indigo data anchors, and warm amber attention flags so leadership can spot both momentum and risk in seconds. Opening slides present the quarter badge, executive narrative headline, and a high-contrast KPI scoreboard tracking ARR, Net Revenue Retention, Gross Logo Churn, and CAC Payback with animated counter polish and period-over-period deltas. Mid-deck slides feature a code-drawn SVG revenue waterfall chart breaking down beginning ARR through new business, expansion, contraction, and churn, alongside an interactive OKR progress board filterable across Product, Sales, Marketing, and Customer Success with traffic-light status badges. Additional slides cover key shipped wins, a structured risk and mitigation matrix, headcount and burn runway tracking, regional pipeline mix, and a next-quarter strategic priorities roadmap. Full presentation ergonomics come built in: arrow-key, spacebar, and swipe navigation, bottom slide progress bar, G-key thumbnail grid overview, N-key speaker notes drawer with a live elapsed timer, and F-key fullscreen mode. Edit the company name, quarter label, and financial baseline in one structured data module to prepare your next executive review.

| | |
|---|---|
| Category | [Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) |
| Site type | [Slide Deck](../../types/slides.md), [Dashboard](../../types/dashboard.md) |
| Style | [Minimal](../../styles/minimal.md), [Swiss](../../styles/swiss.md) |
| Effects | Page Transitions, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.4](../../models/glm-5-4.md) in ZCode, <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/quarterly-business-review-deck?case=c4518157-0ebc-4d91-8092-4850c4cc7640&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/quarterly-business-review-deck/c4518157-0ebc-4d91-8092-4850c4cc7640/shot_desktop.bcc242f23b.webp" width="100%" alt="Quarterly Business Review Deck — Fintech payments executive QBR, built by GLM-5.4 in ZCode"></a><br>
<b>Fintech payments executive QBR</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.4 in ZCode · <a href="https://vibefather.ai/templates/quarterly-business-review-deck?case=c4518157-0ebc-4d91-8092-4850c4cc7640&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/quarterly-business-review-deck?case=af46324c-b0a2-4bf7-ba79-27031bf09f0e&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/quarterly-business-review-deck/af46324c-b0a2-4bf7-ba79-27031bf09f0e/shot_desktop.239cbbf4fb.webp" width="100%" alt="Quarterly Business Review Deck — SaaS operations quarterly review, built by Gemini 4 Neon in Antigravity"></a><br>
<b>SaaS operations quarterly review</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/quarterly-business-review-deck?case=af46324c-b0a2-4bf7-ba79-27031bf09f0e&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Company name | StrataPulse |
| `[QUARTER_LABEL]` | Review period badge | Q3 Business Review |
| `[HEADLINE_ARR]` | Ending ARR figure | $24.8M |
| `[TEAM_SCOPE]` | Operating scope | Global SaaS Operations |
| `[LEAD_PRESENTER]` | Presenter name and title | Elena Vance, COO |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add quarterly-business-review-deck` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A fintech payments team: set BRAND and HEADLINE_ARR to your processed volume, then rework the waterfall segments for payment volume, take rate and merchant churn.
- A startup COO running board meetings: keep the KPI scoreboard and risk matrix, swap the OKR filters for your own functions and write speaker notes as talking points.
- A revenue operations lead: replace the segment bookings chart with your pipeline stages and set the funnel KPIs to your coverage ratio, win rate and cycle length.
- A marketing team presenting campaign results: relabel the wins gallery for launches and the priorities slide for next-quarter campaigns, keeping the graphite summary card.

## FAQ

### What does a quarterly business review presentation example like this one include?
The Quarterly Business Review Deck template includes 12 slides: a cover with an executive snapshot, a KPI scoreboard tracking ARR, Net Revenue Retention, Gross Logo Churn and CAC Payback, an SVG revenue waterfall from beginning to ending ARR, department-filterable OKRs, go-to-market pipeline velocity, product delivery and reliability, a key wins gallery, a risk and mitigation matrix, headcount and burn runway, regional pipeline mix, and next-quarter priorities. Each slide carries speaker notes.

### How do I change the company name, quarter and ARR figures in the QBR deck?
Edit the five variables in the structured data module: set BRAND to your company name, QUARTER_LABEL to your review period, HEADLINE_ARR to your ending ARR figure, TEAM_SCOPE to your operating scope, and LEAD_PRESENTER to the person presenting. The waterfall, scoreboard and OKR figures live in the same data file, so updating those values keeps every slide consistent without touching the layout.

### Can the Quarterly Business Review Deck be exported to PDF for the board?
Yes. The Quarterly Business Review Deck template ships with print CSS set to landscape, one slide per page, with the toolbar and navigation chrome hidden. Use the Print PDF button in the header or your browser's print command, then choose Save as PDF. The interactive charts and filters print in their default state, so set any department filter before printing if you want a specific view captured.

### How do I present the slides fullscreen and use speaker notes with a timer?
The Quarterly Business Review Deck template supports F for fullscreen, arrow keys, spacebar and swipe for navigation, G for a thumbnail overview grid, and N for a speaker notes drawer with a start, pause and reset timer. The bottom control bar also has previous and next arrows, a slide counter and a clickable progress bar. Speaker notes are written per slide and can be edited in the same data file as the metrics.

### Is there a free quarterly business review presentation template I can build with AI?
The Quarterly Business Review Deck is a free template on VibeFather. Its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0, and you can add it to a project with npx vibefather add quarterly-business-review-deck. Commercial or client use, including presenting it for a paying company, requires Pro, which also unlocks the full prompt and the demo source code.

### How do I build a quarterly business review deck template with AI?
Copy the prompt from this page or run npx vibefather add quarterly-business-review-deck, replace [BRAND], [QUARTER_LABEL], [HEADLINE_ARR] and [TEAM_SCOPE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Quarterly Business Review Deck template demo?
The Fintech payments executive QBR case was built by GLM-5.4 in ZCode; the SaaS operations quarterly review case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Quarterly Business Review Deck template use?
Quarterly Business Review Deck is a single-page website template tailored for data & metrics and product launches, built with React and Tailwind CSS and page transitions and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Quarterly Business Review Deck template for a client or a business?
The Quarterly Business Review Deck template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Quarterly Business Review Deck template work on mobile?
Yes. Every Quarterly Business Review Deck build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) · [Quarterly Business Review Deck on VibeFather](https://vibefather.ai/templates/quarterly-business-review-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
