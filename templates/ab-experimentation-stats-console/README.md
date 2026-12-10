# AB Experimentation Stats Console <sup>PRO</sup>

> Daylight Swiss Bayesian A/B experimentation console with posterior uplift curves, sample-size power calculator, and guardrails.

<a href="https://vibefather.ai/templates/ab-experimentation-stats-console?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/ab-experimentation-stats-console/4991a655-4ff1-4d47-a4bc-85cec4b6423a/webp.b366207cb2.webp" width="100%" alt="AB Experimentation Stats Console — Daylight Bayesian A/B Experimentation Console built by Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/ab-experimentation-stats-console?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A crisp daylight Swiss product experimentation and Bayesian/Frequentist A/B testing analytics console dressed in Alabaster Paper, Pure White Cards, Deep Indigo, Stat-Sig Emerald, Guardrail Crimson, and Caution Amber. Built for growth PMs, data scientists, and SaaS product teams, it lets engineers inspect 8 live and concluded product experiments, visualize real-time SVG Bayesian Uplift Posterior Density Curves comparing Control vs Treatment A vs Treatment B with 95% credible intervals and Probability-to-Beat-Control readouts, run an interactive Sample-Size & Statistical Power Calculator (Baseline Conversion %, Min Detectable Effect %, Daily Traffic -> Days Required), audit a Guardrail Metric Safety Matrix (P95 Latency, Error Rate, Refund Rate), simulate Ship/Rollback rollout decisions, and export offline CSV or JSON experiment reports.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [SaaS](../../types/saas.md), [Dashboard](../../types/dashboard.md), [WebApp](../../types/webapp.md) |
| Style | [Editorial](../../styles/editorial.md), [Minimal](../../styles/minimal.md), [Swiss](../../styles/swiss.md) |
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

- A growth team at a subscription app: set [BRAND] to your platform, [ACTIVE_EXP] to your live test and rewrite the 8 experiments for your own roadmap.
- A data science consultancy: swap the guardrail matrix metrics for your clients' latency, error and churn thresholds, then export CSV reports per engagement.
- An ecommerce experimentation lead: point [WIN_PROB] at your checkout test, replace the default experiments with cart and pricing tests, and keep the Ship/Rollback simulator.
- A developer tools startup: use the console as an internal decision desk, setting [TRAFFIC_PILL] to your real subject count and linking the export to your warehouse workflow.

## FAQ

### What does the AB Experimentation Stats Console template actually include for evaluating an A/B test?
The AB Experimentation Stats Console template is a single-page Bayesian and Frequentist experimentation console. It shows 8 live and concluded experiments, SVG Bayesian uplift posterior density curves comparing Control, Treatment A and Treatment B with 95% credible intervals and Probability-to-Beat-Control readouts, a sample-size and power calculator, a guardrail metric safety matrix covering P95 latency, error rate and refund rate, a Ship/Rollback simulator, and CSV or JSON report export.

### How does the sample-size and statistical power calculator in this console work?
The sample-size and power calculator in the AB Experimentation Stats Console template takes Baseline Conversion %, Min Detectable Effect % and Daily Traffic, then computes the days required to reach statistical power. The math runs client-side in TypeScript using exact two-proportion z-test formulas, so you can model a new test before launch without a backend or external API.

### Can I use the AB Experimentation Stats Console template for client work or inside my company?
The AB Experimentation Stats Console template is a Pro template, so commercial and client use requires Pro membership. Pro gives you the full prompt, the brief, stack and variables, and the source code of the demos. Free prompts and DESIGN.md files on VibeFather are licensed for personal, non-commercial use only.

### How do I rebrand the console for my own product analytics team?
Set [BRAND] and [BRAND_SLUG] in the content file to your console name and export filename prefix, then point [ACTIVE_EXP] at your own experiment slug and update [TRAFFIC_PILL] and [WIN_PROB] to your sample exposure and headline verdict. The prompt asks you to rewrite every headline, label and paragraph for the new values while keeping layout, colors and type unchanged.

### Can the experiment reports be exported and read offline?
The AB Experimentation Stats Console template generates real offline CSV and JSON experiment report downloads in the browser, prefixed by [BRAND_SLUG]. There is no backend, so exported files are produced client-side and can be opened in a spreadsheet or scripted against without connecting to any external service.

### How do I build an AB experimentation stats console website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add ab-experimentation-stats-console, replace [BRAND], [BRAND_SLUG], [ACTIVE_EXP] and [TRAFFIC_PILL] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the AB Experimentation Stats Console website template demo?
The SigLab — Bayesian Experimentation Console case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added.

### What tech stack and pages does the AB Experimentation Stats Console website template use?
AB Experimentation Stats Console is a single-page website template tailored for analytics and developer tools, built with Tailwind CSS, React and Vite and data viz, simulation and interactive table. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the AB Experimentation Stats Console website template free to use?
AB Experimentation Stats Console is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the AB Experimentation Stats Console website template work on mobile?
Yes. Every AB Experimentation Stats Console build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [AB Experimentation Stats Console on VibeFather](https://vibefather.ai/templates/ab-experimentation-stats-console?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
