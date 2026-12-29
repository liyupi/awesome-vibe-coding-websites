# New Year 90-Day Fitness Body Planner <sup>PRO</sup>

> 90-day fitness planner with Mifflin-St Jeor macro calculator, 12-week workout logger, and print sheet.

<a href="https://vibefather.ai/templates/new-year-90-day-fitness-body-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/new-year-90-day-fitness-body-planner/42c43679-46e9-45cc-ab2e-978a8561ca6c/webp.634d2ae3c7.webp" width="100%" alt="New Year 90-Day Fitness Body Planner — Dark Industrial 90-Day Fitness &amp; Macro App built by GPT-6.3 Astra"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/new-year-90-day-fitness-body-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

New Year 90-Day Fitness Body Planner is a dark industrial athletic web application engineered for lifters, coaches, and solo trainees running a structured 12-week physique and strength transformation block. Dressed in matte gunmetal steel surfaces, sharp technical borders, high-visibility signal-orange highlights, and tactical alloy-teal telemetry rings, it opens straight into a live pre-populated training cockpit instead of marketing copy. At the top, an Athletic Telemetry Command Deck pairs real-time daily calorie and macro targets, active-week training adherence, body-weight and waist deltas, and a 12-week mesocycle readiness instrument with an instant Metric/Imperial (kg/cm vs. lb/in) global switcher. Below it, a genuine real-time Mifflin-St Jeor BMR and TDEE calculator lets users adjust biological sex, age, height, weight, activity multiplier, and protein target—or click Cut, Body Recomp, and Lean Bulk presets—to compute exact protein, carbohydrate, and fat allocations across 3 to 5 meals alongside projected 90-day weight change. An interactive 12-Week Training Split Planner switches seamlessly between 4-Day Upper/Lower and 6-Day Push-Pull-Legs schedules with individual clickable set check-off stamps, editable loads and reps, live session tonnage tracking, and built-in progressive overload and deload week cues. A custom dual-axis SVG trend chart plots body weight and waist measurements across Week 1–12 against the target projection pace, complete with inline check-in logging, localStorage persistence, JSON backup, and a crisp @media print weekly gym sheet. Every default variable, exercise template, and check-in record lives inside a single src/content.ts file.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../categories/saas-ai-apps.md) |
| Site type | [Web App](../../types/web-app.md), [Dashboard](../../types/dashboard.md) |
| Style | [Industrial](../../styles/industrial.md), [Tactical](../../styles/tactical.md), [Dark](../../styles/dark.md) |
| Effects | Micro-interactions, Page Transitions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/templates/new-year-90-day-fitness-body-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/new-year-90-day-fitness-body-planner?case=42c43679-46e9-45cc-ab2e-978a8561ca6c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/new-year-90-day-fitness-body-planner/42c43679-46e9-45cc-ab2e-978a8561ca6c/shot_desktop.421b6d8ec4.webp" width="100%" alt="New Year 90-Day Fitness Body Planner — Kinetic90 — Cut &amp; Strength, built by GPT-6.3 Astra in Codex"></a><br>
<b>Kinetic90 — Cut &amp; Strength</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/templates/new-year-90-day-fitness-body-planner?case=42c43679-46e9-45cc-ab2e-978a8561ca6c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Training system name | Kinetic90 |
| `[ATHLETE_NAME]` | Athlete profile name | Jordan Reyes |
| `[PROGRAM_GOAL]` | 90-day transformation focus | Lean Strength & Recomposition Protocol |
| `[START_WEIGHT_KG]` | Baseline starting weight (kg) | 82.5 |
| `[TARGET_WAIST_CM]` | 90-day target waist (cm) | 79.0 |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/new-year-90-day-fitness-body-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- For a personal training coach: set the brand to your studio, replace the athlete name with each client, and use the printed weekly sheet as a hand-off between sessions.
- For a strength gym: rename the program goal to your 90-day block, swap the exercise libraries for your own movements, and keep the deload cues in the week notes.
- For a fitness creator: set the brand to your channel, use the Lean Bulk or Cut preset as the default, and export a JSON backup to share a starting template with followers.
- For a solo lifter: set your own athlete name, starting weight and target waist, then log check-ins each week so the trend chart tracks your real pace.

## FAQ

### How does the macro calculator in the New Year 90-Day Fitness Body Planner work?
The New Year 90-Day Fitness Body Planner uses the Mifflin-St Jeor formula to calculate BMR and TDEE from biological sex, age, height, weight, activity multiplier and protein target. Each field updates protein, carbohydrate and fat grams in real time, and the Cut, Body Recomp and Lean Bulk presets set the calorie offset for you. Results split across 3 to 5 meals with a projected 90-day weight change.

### Can I track my weight and waist over the 12 weeks inside the planner?
Yes. The New Year 90-Day Fitness Body Planner includes a dual-axis SVG trend chart that plots body weight and waist measurements across Week 1 through Week 12 against a target projection pace. You log check-ins inline, and the chart and the telemetry deck update together. Check-in records persist in the browser through localStorage, so they survive a refresh, and you can export a JSON backup.

### Does the New Year 90-Day Fitness Body Planner switch between kilograms and pounds?
The New Year 90-Day Fitness Body Planner has a global Metric and Imperial switcher in the command bar, covering kg and cm against lb and in. Values are stored internally in kilograms and centimetres and converted for display, so toggling units does not drift your numbers. The same toggle applies to the macro inputs, the check-in chart and the set loads in the training split.

### Can I print a weekly gym sheet from the New Year 90-Day Fitness Body Planner?
The New Year 90-Day Fitness Body Planner has a dedicated print layout: one click prints the active week's daily macro targets alongside write-in grids for sets, loads and reps for every workout day in your selected split. The print stylesheet hides navigation, sliders and buttons and switches to black ink on white paper, so the sheet works as a gym clipboard.

### How do I change the default athlete and brand in the New Year 90-Day Fitness Body Planner?
All default values for the New Year 90-Day Fitness Body Planner live in a single content file, including the brand name, athlete name, program goal, starting weight and target waist. Edit those values and the command deck header, wordmark, document title and printed gym sheet follow. The same file holds the activity multipliers, goal presets, exercise libraries and seed check-ins.

### How do I build a new year 90-Day fitness body planner website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add new-year-90-day-fitness-body-planner, replace [BRAND], [ATHLETE_NAME], [PROGRAM_GOAL] and [START_WEIGHT_KG] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the New Year 90-Day Fitness Body Planner website template demo?
The Kinetic90 — Cut & Strength case was built by GPT-6.3 Astra in Codex. Each build used the published prompt with nothing added.

### What tech stack and pages does the New Year 90-Day Fitness Body Planner website template use?
New Year 90-Day Fitness Body Planner is a single-page website template tailored for holidays & gifts and data & metrics, built with React and Tailwind CSS and micro-interactions and page transitions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the New Year 90-Day Fitness Body Planner website template free to use?
New Year 90-Day Fitness Body Planner is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the New Year 90-Day Fitness Body Planner website template work on mobile?
Yes. Every New Year 90-Day Fitness Body Planner build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More SaaS, AI & App Sites](../../categories/saas-ai-apps.md) · [New Year 90-Day Fitness Body Planner on VibeFather](https://vibefather.ai/templates/new-year-90-day-fitness-body-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
