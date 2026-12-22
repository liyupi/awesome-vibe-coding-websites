# AI Meal Calorie Scanner App

> Mobile-first AI meal scanner & macro tracking PWA with animated ingredient callouts, macro rings, water counter and 7-day trends.

<a href="https://vibefather.ai/templates/ai-meal-calorie-scanner-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/ai-meal-calorie-scanner-app/24770fce-4407-4688-9f91-437f8b3d7705/webp.741a9558fc.webp" width="100%" alt="AI Meal Calorie Scanner App — Mobile-First AI Meal &amp; Calorie PWA App built by GPT-6.2 Sol and Kimi K3.1 Pro"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/ai-meal-calorie-scanner-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

AI Meal Calorie Scanner App is a crisp, daylight-toned mobile-first wellness and nutrition logging Progressive Web App built for health startups, consumer AI makers and product teams. Designed in fresh leaf-tinted white, deep forest ink, avocado green and citrus orange, it scales natively full-bleed across every device without fake phone framing: mobile users navigate via a sleek 4-tab bottom bar (Today, Scan, Diary, Trends), while desktop users see a clean split wellness dashboard. Six cohesive overhead healthy dish photographs anchor both the daily Meal Diary and an interactive simulated 'Scan a Meal' studio—where users choose any sample dish (or type a custom meal) to watch an animated scan sweep reveal SVG ingredient callout pins, instant calorie/protein/carbs/fat telemetry and a live Portion Multiplier slider (0.5× to 2.0×) that logs straight into Today's Diary. Animated daily Calorie and Macro SVG progress rings, a tactile +250ml Water Intake tracker, saved Favorite Meals and a 7-day SVG intake trend chart all persist seamlessly in localStorage (clearly marked as an illustrative wellness tracker with zero medical claims).

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Mobile App](../../types/mobile-app.md), [Dashboard](../../types/dashboard.md) |
| Style | [Minimal](../../styles/minimal.md), [Clean](../../styles/clean.md) |
| Effects | Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.2 Sol](../../models/gpt-6-2-sol.md) in Codex, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/kimi.svg"><img src="https://vibefather.ai/icons/tools/kimi.svg" width="13" height="13" alt=""></picture> [Kimi K3.1 Pro](../../models/kimi-k3-1-pro.md) in Kimi Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/ai-meal-calorie-scanner-app?case=24770fce-4407-4688-9f91-437f8b3d7705&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/ai-meal-calorie-scanner-app/24770fce-4407-4688-9f91-437f8b3d7705/shot_desktop.8272ea0213.webp" width="100%" alt="AI Meal Calorie Scanner App — Plant-forward nutrition log PWA, built by GPT-6.2 Sol in Codex"></a><br>
<b>Plant-forward nutrition log PWA</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.2 Sol in Codex · <a href="https://vibefather.ai/templates/ai-meal-calorie-scanner-app?case=24770fce-4407-4688-9f91-437f8b3d7705&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/ai-meal-calorie-scanner-app?case=397f528b-e46f-4937-bdb1-55a168afc384&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/ai-meal-calorie-scanner-app/397f528b-e46f-4937-bdb1-55a168afc384/shot_desktop.7cb9403ffc.webp" width="100%" alt="AI Meal Calorie Scanner App — AI photo meal &amp; macro tracker, built by Kimi K3.1 Pro in Kimi Code"></a><br>
<b>AI photo meal &amp; macro tracker</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/kimi.svg"><img src="https://vibefather.ai/icons/tools/kimi.svg" width="12" height="12" alt=""></picture>&nbsp;Kimi K3.1 Pro in Kimi Code · <a href="https://vibefather.ai/templates/ai-meal-calorie-scanner-app?case=397f528b-e46f-4937-bdb1-55a168afc384&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Wellness app name | NutriLens |
| `[USER_NAME]` | Member first name | Maya Lin |
| `[DAILY_GOAL_KCAL]` | Daily calorie target | 2,100 kcal |
| `[FEATURED_SCAN]` | Default active scanned meal | Seared Salmon & Avocado Grain Bowl |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add ai-meal-calorie-scanner-app` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A plant-based meal planner: set BRAND to your service, replace the six sample dishes with your recipes and point the calorie goal at a plant-forward daily target.
- A personal trainer's client app: set USER_NAME per client, rename the water tracker to a habit counter and swap the sample meals for your own meal plans.
- A wellness startup MVP: keep the Today rings and Scan Studio, rewrite the copy for your brand and use the diary and trends views to show investors the logging flow.
- A dietitian's resource page: relabel the tracker as an educational demo, replace the sample dishes with your example plates and link the favorites to your own handouts.

## FAQ

### What does the AI Meal Calorie Scanner App template actually do?
The AI Meal Calorie Scanner App template is a mobile-first nutrition logging PWA. It opens on a Today view with animated calorie and macro rings, a water counter and logged meals, and includes a Scan Studio where you pick one of six sample dishes or type a custom meal, watch a scan sweep reveal ingredient callouts, adjust a portion slider and log the result to your diary. A Diary view, saved favorites and a 7-day trend chart round it out.

### Is the meal scanning in this template real AI, or simulated?
The scanning in the AI Meal Calorie Scanner App template is simulated. It ships with six sample dishes, each with its own overhead photo, ingredient callout positions and calorie and macro breakdowns, plus a field for typing a custom meal description. Nothing calls an external API or analyzes a photo. The site is labeled as an illustrative wellness tracker and makes no medical claims.

### How do I change the calorie goal, brand name and featured meal?
Set BRAND to your app name, USER_NAME to the member shown in the rail, DAILY_GOAL_KCAL to the daily target and FEATURED_SCAN to the dish that appears in the Scan Studio on first load. The template keeps all copy, image paths and links in one content file, so you rewrite the headlines and labels for your values without touching layout, colors or motion.

### Do logged meals, favorites and water intake survive a page refresh?
Yes. The AI Meal Calorie Scanner App template persists logged meals, portion adjustments, saved favorites and water taps in localStorage, so the calorie and macro rings, the diary and the 7-day trend chart reflect what a visitor entered after a refresh. There is no backend and no account system, so data stays in that browser only.

### Can I add a real photo upload and nutrition API to this meal scanner?
The AI Meal Calorie Scanner App template has no backend and no external APIs, so adding real scanning means connecting your own image upload and a nutrition data source, then replacing the sample dish data with the returned results. The existing scan sweep, ingredient callout pins, portion multiplier and log-to-diary flow give you the interface to feed those results into.

### How do I build an AI meal calorie scanner app template with AI?
Copy the prompt from this page or run npx vibefather add ai-meal-calorie-scanner-app, replace [BRAND], [USER_NAME], [DAILY_GOAL_KCAL] and [FEATURED_SCAN] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the AI Meal Calorie Scanner App template demo?
The Plant-forward nutrition log PWA case was built by GPT-6.2 Sol in Codex; the AI photo meal & macro tracker case was built by Kimi K3.1 Pro in Kimi Code. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the AI Meal Calorie Scanner App template use?
AI Meal Calorie Scanner App is a single-page website template tailored for productivity and data & metrics, built with React and Tailwind CSS and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the AI Meal Calorie Scanner App template for a client or a business?
The AI Meal Calorie Scanner App template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the AI Meal Calorie Scanner App template work on mobile?
Yes. Every AI Meal Calorie Scanner App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [AI Meal Calorie Scanner App on VibeFather](https://vibefather.ai/templates/ai-meal-calorie-scanner-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
