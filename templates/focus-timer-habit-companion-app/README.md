# Focus Timer & Habit Companion App

> Serene Pomodoro focus timer PWA with Web Audio ambient mixer, micro-habits, and reflection log.

<a href="https://vibefather.ai/templates/focus-timer-habit-companion-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/focus-timer-habit-companion-app/44cf8afc-1049-4a22-bd4e-8e38452baae1/webp.afe7fb98e3.webp" width="100%" alt="Focus Timer &amp; Habit Companion App — Serene Pomodoro &amp; Habit Companion PWA built by GLM-5.4 and Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/focus-timer-habit-companion-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Focus Timer & Habit Companion App is a calm, warm-stone Pomodoro timer and daily micro-habit tracker PWA built for deep work across phone and laptop. With true three-breakpoint responsiveness and zero fake phone shells, mobile screens under 768px display a fixed bottom four-tab bar (Focus, Habits, Journal, Stats), while desktop viewports expand into a full-height side rail and a balanced dual-panel focus desk with a one-click dark mode toggle. At the center sits an animated SVG circular countdown ring supporting 25m Focus, 5m Short Break, 15m Long Break, and custom minute presets paired with a task label selector. A built-in Web Audio API ambient sound mixer synthesizes Soft Rain, Warm Brown Noise, Gentle Café Hum, and a resonant Completion Bell cleanly in code—requiring zero external audio files. Right beside the timer, users check off daily micro-habits with live streak badges, jot one-line post-session reflections into their Journal, and monitor deep-work momentum on a weekly focus-minutes SVG bar chart and 28-day consistency heatmap, all persisted in localStorage. Grounded in serene warm stone (#F5F3EF) and deep charcoal (#1C1917) accented with terracotta (#D95D39) and calm sage (#4D7C6F), it self-hosts Fraunces, Plus Jakarta Sans, and JetBrains Mono. Customize the app brand, user name, daily focus goal, and default task inside src/content.ts.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Mobile App](../../types/mobile-app.md) |
| Style | [Minimal](../../styles/minimal.md), [Editorial](../../styles/editorial.md) |
| Effects | Micro-interactions, Page Transitions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.4](../../models/glm-5-4.md) in ZCode, <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/focus-timer-habit-companion-app?case=44cf8afc-1049-4a22-bd4e-8e38452baae1&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/focus-timer-habit-companion-app/44cf8afc-1049-4a22-bd4e-8e38452baae1/shot_desktop.326a52450e.webp" width="100%" alt="Focus Timer &amp; Habit Companion App — Writer studio sprint &amp; reading habits, built by GLM-5.4 in ZCode"></a><br>
<b>Writer studio sprint &amp; reading habits</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.4 in ZCode · <a href="https://vibefather.ai/templates/focus-timer-habit-companion-app?case=44cf8afc-1049-4a22-bd4e-8e38452baae1&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/focus-timer-habit-companion-app?case=1f151bac-11c0-473c-9a15-0aee5262c14e&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/focus-timer-habit-companion-app/1f151bac-11c0-473c-9a15-0aee5262c14e/shot_desktop.bfc5c5eaa8.webp" width="100%" alt="Focus Timer &amp; Habit Companion App — Calm Pomodoro &amp; daily micro-habits, built by Gemini 4 Neon in Antigravity"></a><br>
<b>Calm Pomodoro &amp; daily micro-habits</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/focus-timer-habit-companion-app?case=1f151bac-11c0-473c-9a15-0aee5262c14e&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Focus app name | HearthPace |
| `[USER_NAME]` | User display name | Mina Sato |
| `[DAILY_FOCUS_GOAL]` | Daily focus target | 100 min |
| `[DEFAULT_TASK]` | Active sprint label | Deep Architecture Spec |
| `[CALM_MOTTO]` | Subtle studio subtitle | Steady focus, gentle daily rituals. |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add focus-timer-habit-companion-app` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A writing studio: set BRAND to your practice name, DEFAULT_TASK to your current manuscript, and swap the six micro-habits for daily word-count and reading goals.
- A student study planner: set DAILY_FOCUS_GOAL to your exam target, rename the task chips to subjects, and keep the 28-day heatmap for revision consistency.
- A wellness coach's client tool: set BRAND and USER_NAME per client, replace the habits with sleep, hydration, and movement routines, and use the Journal for check-ins.
- A maker's deep-work log: set DEFAULT_TASK to your build sprint, keep the ambient mixer for focus, and use the weekly focus chart to track project momentum.

## FAQ

### Is there a free focus timer and habit tracker app template I can build with AI?
The Focus Timer & Habit Companion App on VibeFather is a free template. Its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. You can generate the full app with an AI coding agent, then customize the brand, user name, daily focus goal, and default task. Commercial or client work requires a VibeFather Pro license.

### How do I add a wine club signup to a winery website built with AI?
The Focus Timer & Habit Companion App template does not include a wine club signup or any winery sections. It is a Pomodoro timer and micro-habit tracker with Focus, Habits, Journal, and Stats views. For a winery site, you would need a different template or to build custom sections, because this template's variables cover brand, user name, motto, default task, and daily focus goal only.

### Can Claude build a 3D product page from this template?
No. The Focus Timer & Habit Companion App template is a single-page PWA for focus timing and habit tracking, not a 3D product page. Its visuals are code-drawn SVG rings, bar charts, and heatmaps, with no 3D elements. Claude Code and other AI coding agents can build the template as described, but a 3D product page would need a different prompt and template.

### How do I customize the Focus Timer & Habit Companion App for my own routine?
Edit the variables in the content file: set BRAND to your app name, USER_NAME to your display name, CALM_MOTTO to your subtitle, DEFAULT_TASK to your usual sprint label, and DAILY_FOCUS_GOAL to your daily target. The Habits tab also lets users add custom habits and check off the six defaults, and the Journal stores one-line reflections in localStorage.

### What should I change first after generating the Focus Timer & Habit Companion App?
Start with the variables in the content file: BRAND, USER_NAME, CALM_MOTTO, DEFAULT_TASK, and DAILY_FOCUS_GOAL. Then review the six default micro-habits and the task label options to match your audience. Check the mobile bottom tab bar and desktop side rail at 390x844 and 1440x900, and confirm the ambient sound mixer and timer ring behave as expected.

### How do I build a focus timer & habit companion app template with AI?
Copy the prompt from this page or run npx vibefather add focus-timer-habit-companion-app, replace [BRAND], [USER_NAME], [DAILY_FOCUS_GOAL] and [DEFAULT_TASK] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Focus Timer & Habit Companion App template demo?
The Writer studio sprint & reading habits case was built by GLM-5.4 in ZCode; the Calm Pomodoro & daily micro-habits case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Focus Timer & Habit Companion App template use?
Focus Timer & Habit Companion App is a single-page website template tailored for fun & play and data & metrics, built with React and Tailwind CSS and micro-interactions and page transitions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Focus Timer & Habit Companion App template for a client or a business?
The Focus Timer & Habit Companion App template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Focus Timer & Habit Companion App template work on mobile?
Yes. Every Focus Timer & Habit Companion App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Focus Timer & Habit Companion App on VibeFather](https://vibefather.ai/templates/focus-timer-habit-companion-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
