# AB Experimentation Stats Console <sup>PRO</sup>

> Daylight Swiss Bayesian A/B experimentation console with posterior uplift curves, sample-size power calculator, and guardrails.

<a href="https://vibefather.ai/templates/ab-experimentation-stats-console?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/ab-experimentation-stats-console/4991a655-4ff1-4d47-a4bc-85cec4b6423a/webp.b366207cb2.webp" width="100%" alt="AB Experimentation Stats Console — Daylight Bayesian A/B Experimentation Console built by Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/ab-experimentation-stats-console?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A crisp daylight Swiss product experimentation and Bayesian/Frequentist A/B testing analytics console dressed in Alabaster Paper, Pure White Cards, Deep Indigo, Stat-Sig Emerald, Guardrail Crimson, and Caution Amber. Built for growth PMs, data scientists, and SaaS product teams, it lets engineers inspect 8 live and concluded product experiments, visualize real-time SVG Bayesian Uplift Posterior Density Curves comparing Control vs Treatment A vs Treatment B with 95% credible intervals and Probability-to-Beat-Control readouts, run an interactive Sample-Size & Statistical Power Calculator (Baseline Conversion %, Min Detectable Effect %, Daily Traffic -> Days Required), audit a Guardrail Metric Safety Matrix (P95 Latency, Error Rate, Refund Rate), simulate Ship/Rollback rollout decisions, and export offline CSV or JSON experiment reports.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Dashboard](../../types/dashboard.md), [WebApp](../../types/webapp.md), [SaaS](../../types/saas.md) |
| Style | [Minimal](../../styles/minimal.md), [Swiss](../../styles/swiss.md), [Editorial](../../styles/editorial.md) |
| Effects | Data Viz, Simulation, Interactive Table |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/ab-experimentation-stats-console?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/ab-experimentation-stats-console?case=4991a655-4ff1-4d47-a4bc-85cec4b6423a&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/ab-experimentation-stats-console/4991a655-4ff1-4d47-a4bc-85cec4b6423a/shot_desktop.fdc3537b3c.webp" width="100%" alt="AB Experimentation Stats Console — SigLab — Bayesian Experimentation Console, built by Gemini 4 Neon in Antigravity"></a><br>
<b>SigLab — Bayesian Experimentation Console</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/ab-experimentation-stats-console?case=4991a655-4ff1-4d47-a4bc-85cec4b6423a&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Experimentation console name | SigLab |
| `[BRAND_SLUG]` | Export filename prefix | siglab |
| `[ACTIVE_EXP]` | Default selected experiment key | exp_oneclick_checkout_v4 |
| `[TRAFFIC_PILL]` | Sample exposure summary badge | 184,600 Subjects · SRM Check Pass |
| `[WIN_PROB]` | Primary verdict badge | 99.1% P(Beat Control) · +5.4% Lift |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/ab-experimentation-stats-console?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A growth team at a subscription SaaS: set BRAND to your product, ACTIVE_EXP to your current checkout or onboarding test, and replace the guardrail metrics with the ones your team watches.
- An in-house experimentation platform: use BRAND_SLUG to match your internal export naming, swap the default experiments for your own slugs, and keep the Ship or Rollback simulator as a decision aid for reviewers.
- A data science consultancy: relabel the posterior curves and power calculator copy for client readouts, and export CSV or JSON reports to attach to experiment review decks.
- A product analytics course or workshop: set BRAND to the course name, use the guardrail matrix as a teaching example, and walk students through the sample-size inputs to show how traffic affects days required.

## FAQ

### What does the AB Experimentation Stats Console template actually include?
The AB Experimentation Stats Console template is a single-page Bayesian and Frequentist A/B testing dashboard. It shows eight live and concluded experiments, SVG uplift posterior density curves comparing Control, Treatment A and Treatment B with 95% credible intervals, a sample-size and statistical power calculator, a guardrail metric safety matrix for P95 latency, error rate and refund rate, a Ship or Rollback simulator, and CSV or JSON report export.

### How do I change the brand name, experiment and headline numbers in the console?
The AB Experimentation Stats Console template keeps its copy in one content file. Set BRAND to your platform name, BRAND_SLUG to the prefix for CSV and JSON exports, ACTIVE_EXP to your default experiment slug, TRAFFIC_PILL to your exposure summary and WIN_PROB to your headline verdict. If your values differ from the defaults, rewrite every headline and label to match while keeping the layout.

### Can I use the AB Experimentation Stats Console for client work or a commercial product?
Commercial and client use of the AB Experimentation Stats Console template needs Pro. The template is a Pro template, so its brief, stack and variables are public while the full prompt and the demo source code come with Pro membership. Free templates' prompts and all DESIGN.md files are licensed for personal, non-commercial use only.

### How do the Bayesian uplift curves and sample-size calculator work without a backend?
The AB Experimentation Stats Console template computes everything client-side in TypeScript. It calculates normal-approximation Bayesian and Frequentist uplift curves, 95% credible intervals and probability-to-beat-control readouts in the browser, and it runs the sample-size and power formulas from your baseline conversion, minimum detectable effect and daily traffic. No server, database or external API is involved.

### Which AI coding agents can build the AB Experimentation Stats Console template?
The live SigLab demo of the AB Experimentation Stats Console was built with Gemini 4 Neon in Antigravity. The published prompt is written to work with AI coding agents such as Claude Code, Codex, Cursor, GitHub Copilot, Windsurf and Gemini CLI. VibeFather's model comparison pages show how the same prompts came out across agents.

### How do I build an AB experimentation stats console website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add ab-experimentation-stats-console, replace [BRAND], [BRAND_SLUG], [ACTIVE_EXP] and [TRAFFIC_PILL] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the AB Experimentation Stats Console website template demo?
The SigLab — Bayesian Experimentation Console case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added.

### What tech stack and pages does the AB Experimentation Stats Console website template use?
AB Experimentation Stats Console is a single-page website template tailored for analytics and developer tools, built with React, Tailwind CSS and Vite and data viz, simulation and interactive table. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the AB Experimentation Stats Console website template free to use?
AB Experimentation Stats Console is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the AB Experimentation Stats Console website template work on mobile?
Yes. Every AB Experimentation Stats Console build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [AB Experimentation Stats Console on VibeFather](https://vibefather.ai/templates/ab-experimentation-stats-console?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
