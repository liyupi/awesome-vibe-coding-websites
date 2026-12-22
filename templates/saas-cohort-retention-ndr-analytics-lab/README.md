# SaaS Cohort Retention NDR Analytics Lab <sup>PRO</sup>

> Daylight Swiss SaaS CFO console with 12-month triangular NDR cohort heatmap, ARR bridge waterfall, and LTV:CAC simulator.

<a href="https://vibefather.ai/templates/saas-cohort-retention-ndr-analytics-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/saas-cohort-retention-ndr-analytics-lab/50300962-8333-4afe-83dc-87f439abc96f/webp.9db6066893.webp" width="100%" alt="SaaS Cohort Retention NDR Analytics Lab — Daylight Swiss SaaS Cohort &amp; NDR Analytics built by Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/saas-cohort-retention-ndr-analytics-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A daylight Swiss executive finance and RevOps analytics console for SaaS founders, CFOs, and growth analysts inspecting subscription cohort health and preparing board packets. Styled on Swiss Alabaster Grid surfaces with Jet Precision Ink, Cobalt Retention Blue, Expansion Emerald, and Churn Crimson, it pairs an interactive 12-Cohort × 12-Month Triangular Retention Heatmap & Decay Curve SVG (toggleable between Net Dollar Retention % and Logo Retention % across Enterprise, Mid-Market, and Self-Serve PLG segments), a Monthly ARR Bridge Waterfall SVG (New, Expansion, Contraction, Churn), a live Retention Sensitivity & LTV:CAC Payback What-If Simulator, and one-click Copy Board Packet Summary (Markdown) + Download Cohort CSV export.

| | |
|---|---|
| Category | [Local Business & Services](../../README.md#local-business--services) |
| Site type | [WebApp](../../types/webapp.md) |
| Style | [Swiss](../../styles/swiss.md), [Minimal](../../styles/minimal.md), [Light](../../styles/light.md) |
| Effects | Data Viz, Interactive Diagram, Live Preview |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/saas-cohort-retention-ndr-analytics-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/saas-cohort-retention-ndr-analytics-lab?case=50300962-8333-4afe-83dc-87f439abc96f&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/saas-cohort-retention-ndr-analytics-lab/50300962-8333-4afe-83dc-87f439abc96f/shot_desktop.2df361c97b.webp" width="100%" alt="SaaS Cohort Retention NDR Analytics Lab — CohortLedger — SaaS NDR &amp; Retention Console, built by Gemini 4 Neon in Antigravity"></a><br>
<b>CohortLedger — SaaS NDR &amp; Retention Console</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/saas-cohort-retention-ndr-analytics-lab?case=50300962-8333-4afe-83dc-87f439abc96f&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | SaaS cohort analytics brand name | CohortLedger |
| `[COMPANY_BADGE]` | Sample workspace ARR summary pill | B2B CLOUD SAAS · $14.2M ARR |
| `[PERIOD_LABEL]` | Cohort window label (no calendar years) | COHORTS C01–C12 · 12-MONTH WINDOW |
| `[DEFAULT_SEGMENT]` | Initial active customer segment | All Segments |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/saas-cohort-retention-ndr-analytics-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A venture fund's portfolio review: set BRAND to your fund, load each portfolio company's cohorts as a segment and use the board packet export for partner meetings.
- A RevOps team's monthly review: set DEFAULT_SEGMENT to Mid-Market, drop in your live cohort rows and use the ARR bridge to explain expansion and churn to sales leadership.
- A PLG startup's investor update: set COMPANY_BADGE to your ARR figure and PERIOD_LABEL to your cohort window, then export the CSV for your data room.
- A finance consultant's client deliverable: set BRAND per client, replace the sample cohorts with theirs and hand over the Markdown board summary as the readout.

## FAQ

### What does the SaaS Cohort Retention NDR Analytics Lab template actually show on screen?
The SaaS Cohort Retention NDR Analytics Lab template is a single-page executive finance console. It shows a 12-cohort by 12-month triangular retention heatmap with a decay curve, toggleable between Net Dollar Retention and Logo Retention across All Segments, Enterprise, Mid-Market and Self-Serve PLG. Below that sit a monthly ARR bridge waterfall for New, Expansion, Contraction and Churn, a live retention sensitivity and LTV:CAC payback what-if simulator, and export buttons for a Markdown board packet and cohort CSV.

### How do I put my own company numbers into the retention heatmap and ARR waterfall?
The SaaS Cohort Retention NDR Analytics Lab template ships with four deterministic segment cohort datasets written in TypeScript. Replace those arrays with your own monthly cohort rows for All Segments, Enterprise, Mid-Market and Self-Serve PLG, and the heatmap, decay curve, ARR bridge and LTV:CAC simulator recalculate from them. Set BRAND, COMPANY_BADGE and PERIOD_LABEL in the content file to match your workspace before you share the page.

### Can I use the LTV:CAC simulator to test retention assumptions before a board meeting?
Yes. The Retention Sensitivity and LTV:CAC Payback What-If Simulator in the SaaS Cohort Retention NDR Analytics Lab template lets you adjust retention and payback inputs and watch the calculated outputs update live in the browser. You can then use Copy Board Packet Summary to produce a Markdown write-up of the current view and Download Cohort CSV to take the underlying table into your own spreadsheet or deck.

### Who is this SaaS finance console template meant for?
The SaaS Cohort Retention NDR Analytics Lab template is built for SaaS CEOs, VPs of Finance and CFOs, RevOps directors and venture investors who need to inspect subscription durability. It suits anyone preparing a board packet around net dollar retention, expansion, contraction and churn, or benchmarking B2B cohort health across enterprise, mid-market and self-serve segments. It is a Pro template, so client and commercial use is covered.

### Do I need a backend or database to run the cohort analytics template?
No. The SaaS Cohort Retention NDR Analytics Lab template builds to static files with Vite, and all cohort data, ARR waterfall math, LTV:CAC sensitivity calculations and the CSV and Markdown generators run client-side in TypeScript. There is no server code and no external API, so you can host the built output on any static host and load your own cohort numbers directly in the content and data files.

### How do I build a SaaS cohort retention NDR analytics lab website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add saas-cohort-retention-ndr-analytics-lab, replace [BRAND], [COMPANY_BADGE], [PERIOD_LABEL] and [DEFAULT_SEGMENT] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the SaaS Cohort Retention NDR Analytics Lab website template demo?
The CohortLedger — SaaS NDR & Retention Console case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added.

### What tech stack and pages does the SaaS Cohort Retention NDR Analytics Lab website template use?
SaaS Cohort Retention NDR Analytics Lab is a single-page website template tailored for analytics and investor, built with React, Tailwind CSS and Vite and data viz, interactive diagram and live preview. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the SaaS Cohort Retention NDR Analytics Lab website template free to use?
SaaS Cohort Retention NDR Analytics Lab is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the SaaS Cohort Retention NDR Analytics Lab website template work on mobile?
Yes. Every SaaS Cohort Retention NDR Analytics Lab build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Local Business & Services](../../README.md#local-business--services) · [SaaS Cohort Retention NDR Analytics Lab on VibeFather](https://vibefather.ai/templates/saas-cohort-retention-ndr-analytics-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
