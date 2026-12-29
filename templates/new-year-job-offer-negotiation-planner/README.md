# New Year Job Offer Negotiation Planner

> Swiss job offer total-comp comparator with 0.7x-1.5x equity toggle, commute-adjusted hourly rate, SVG chart, and CSV export.

<a href="https://vibefather.ai/templates/new-year-job-offer-negotiation-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/new-year-job-offer-negotiation-planner/cfb300f3-deda-484b-a41a-cdd9c1239eeb/webp.b17c79630f.webp" width="100%" alt="New Year Job Offer Negotiation Planner — Swiss Job Offer Total-Comp Calculator built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/new-year-job-offer-negotiation-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

New Year Job Offer Negotiation Planner is a precision total-compensation comparator and career-jump calculator built for engineers, designers, and product leaders weighing competing offers during peak recruiting season. Designed in a calm Swiss frosted-daylight workspace with crisp tabular typography, the application opens pre-populated with three realistic fictional job offers so visitors immediately see how headline numbers diverge from real financial value. Users can customize up to three offers side by side across Base Salary, Target Bonus percentage, Annual Equity Grant with selectable vesting curves and a global Conservative 0.7x, Base 1.0x, and Upside 1.5x valuation toggle, Year 1 Sign-On Bonus, Effective Tax Rate, Weekly Commute Hours, and Annual Remote or Health Stipends. Every change instantaneously recalculates Year 1 through Year 4 total compensation, after-tax net take-home pay, commute-adjusted effective hourly rate, and net dollar delta against the chosen baseline offer. An interactive multi-layer SVG stacked bar chart breaks down cash, bonus, valuation-adjusted equity, and stipends alongside a Year 1-4 vesting ledger and commute-time impact comparison. Below the analytics deck, an interactive negotiation leverage checklist and live counter-offer script builder help candidates turn competing offer deltas into clear, respectful negotiation asks, while built-in CSV export and a clean print stylesheet produce offline spreadsheets and executive decision memos. All defaults, checklist items, and script templates reside in one single src/content.ts file with full localStorage persistence and zero hardcoded calendar years.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../categories/saas-ai-apps.md) |
| Site type | [Web App](../../types/web-app.md) |
| Style | [Swiss](../../styles/swiss.md), [Calm Modular Workspace](../../styles/calm-workspace.md), [Frosted Daylight Product](../../styles/frosted-daylight.md) |
| Effects | Calculator, Micro-interactions, Generative / Canvas |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS v4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/new-year-job-offer-negotiation-planner?case=cfb300f3-deda-484b-a41a-cdd9c1239eeb&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/new-year-job-offer-negotiation-planner/cfb300f3-deda-484b-a41a-cdd9c1239eeb/shot_desktop.5d2ab18700.webp" width="100%" alt="New Year Job Offer Negotiation Planner — Staff tech offers, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Staff tech offers</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/new-year-job-offer-negotiation-planner?case=cfb300f3-deda-484b-a41a-cdd9c1239eeb&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Calculator Product Name | CompLens |
| `[TAGLINE_SUB]` | Hero Workspace Subtitle | New Year Total-Comp & Offer Negotiation Workbench |
| `[CANDIDATE_TRACK]` | Default Role Level Context | Senior & Staff Product / Engineering Offers |
| `[DEFAULT_CURRENCY]` | Currency Display Symbol | $ |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add new-year-job-offer-negotiation-planner` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- For a recruiting agency: set the brand and currency, replace the three offers with sample client packages, and rewrite the counter-offer script templates as candidate coaching prompts.
- For a compensation consultant: keep the equity toggle and vesting ledger, swap the fictional offers for anonymized benchmark roles, and print the memo as a client-ready comparison.
- For an engineering manager hiring: reframe the planner around internal offer bands, relabel the commute inputs as relocation costs, and adjust the checklist to hiring-team review steps.
- For a career coach running workshops: set the role context chip to your cohort, keep the fictional offers as teaching examples, and use the CSV export for group exercises.

## FAQ

### Is the New Year Job Offer Negotiation Planner free to use?
The New Year Job Offer Negotiation Planner is a free template on VibeFather. Its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0, so you can build it for your own job search. Commercial or client work requires Pro, and the source code of the live demo comes with Pro as well.

### How does the equity valuation toggle change which job offer looks best?
The New Year Job Offer Negotiation Planner applies a global multiplier to every offer's annual equity grant: Conservative 0.7x, Base 1.0x, or Upside 1.5x. Switching it recalculates Year 1 through Year 4 total compensation, after-tax take-home pay, commute-adjusted hourly rate, and the net dollar delta against your chosen baseline, so you can see how much of an offer's lead depends on equity assumptions.

### Can I export my offer comparison to a spreadsheet or print it as a memo?
Yes. The New Year Job Offer Negotiation Planner has an Export CSV button that downloads a formatted UTF-8 spreadsheet of your offers and computed figures, plus a Print Memo button that uses a print stylesheet to produce a clean comparison memo with the summary table, Year 1 to 4 vesting schedule, and negotiation checklist while hiding the input controls.

### What should I change first to make the planner my own?
Start with the brand name, subtitle, role context chip, and currency symbol. Then replace the three pre-loaded fictional offers with your real ones, adjust the workweek hours assumption, and rewrite the negotiation checklist items and counter-offer script templates to match your situation. All of that copy lives in one content file, and your edits persist in the browser.

### Does the planner save my offer figures if I close the browser?
The New Year Job Offer Negotiation Planner stores your edited offer figures, active equity scenario, baseline offer, workweek hours, checked negotiation items, and counter-offer ask values in browser localStorage, so they are still there when you return. A Reset Demo button restores the three fictional offers at any point.

### How do I build a new year job offer negotiation planner website template with AI?
Copy the prompt from this page or run npx vibefather add new-year-job-offer-negotiation-planner, replace [BRAND], [TAGLINE_SUB], [CANDIDATE_TRACK] and [DEFAULT_CURRENCY] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the New Year Job Offer Negotiation Planner website template demo?
The Staff tech offers case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the New Year Job Offer Negotiation Planner website template use?
New Year Job Offer Negotiation Planner is a single-page website template tailored for holidays & gifts and data & metrics, built with React and Tailwind CSS and calculator, micro-interactions and generative / canvas. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the New Year Job Offer Negotiation Planner website template for a client or a business?
The New Year Job Offer Negotiation Planner website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the New Year Job Offer Negotiation Planner website template work on mobile?
Yes. Every New Year Job Offer Negotiation Planner build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More SaaS, AI & App Sites](../../categories/saas-ai-apps.md) · [New Year Job Offer Negotiation Planner on VibeFather](https://vibefather.ai/templates/new-year-job-offer-negotiation-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
