# Circadian Fasting Window Tracker <sup>PRO</sup>

> Zero-bezel warm limestone mobile PWA guiding 16:8, 18:6, and 13h circadian fasting windows with metabolic phase ring and electrolyte log.

<a href="https://vibefather.ai/templates/circadian-fasting-window-tracker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/circadian-fasting-window-tracker/09388a26-b55a-4c40-b3b4-476f2ee4bb6b/webp.f22ed37e4d.webp" width="100%" alt="Circadian Fasting Window Tracker — Circadian Fasting &amp; Metabolic Timer PWA built by Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/circadian-fasting-window-tracker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A serene, zero-bezel warm limestone-and-sage mobile PWA designed for calm intermittent fasting and circadian rhythm alignment. Styled in Warm Limestone Paper, Deep Olive Ink, Sage Fast Ring, Amber Eating Window, and Hydrate Slate (strictly edge-to-edge on mobile with zero fake iPhone bezel, expanding cleanly to a tranquil 2-column centered layout on desktop), it includes a live **Circadian Metabolic Progress Ring** displaying elapsed hours/minutes, remaining window countdown, Start/End Fast 1-tap controls, editable start time, and live metabolic milestones (`0–4h Digestive Rest`, `4–12h Glycogen Draw`, `12–16h Fat Oxidation`, `16h+ Cellular Renewal`), 4 preset protocols (`13h Circadian`, `16:8 Lean`, `18:6 Deep`, `20:4 Extended`), a 1-tap **Electrolyte & Water Glass Tracker**, and a 14-day fasting duration bar chart persisted cleanly in `localStorage`.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../categories/saas-ai-apps.md) |
| Site type | [Mobile App](../../types/mobile-app.md) |
| Style | [Warm](../../styles/warm.md), [Minimal](../../styles/minimal.md), [Light](../../styles/light.md) |
| Effects | Interactive Chart, Local Storage, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/templates/circadian-fasting-window-tracker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/circadian-fasting-window-tracker?case=09388a26-b55a-4c40-b3b4-476f2ee4bb6b&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/circadian-fasting-window-tracker/09388a26-b55a-4c40-b3b4-476f2ee4bb6b/shot_desktop.85c7c46067.webp" width="100%" alt="Circadian Fasting Window Tracker — SolFast — Circadian Fasting &amp; Hydration PWA, built by Gemini 4 Neon in Antigravity"></a><br>
<b>SolFast — Circadian Fasting &amp; Hydration PWA</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/circadian-fasting-window-tracker?case=09388a26-b55a-4c40-b3b4-476f2ee4bb6b&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Circadian fasting PWA name | SolFast |
| `[BRAND_SLUG]` | Lowercase domain handle | solfast |
| `[DEFAULT_PROTOCOL]` | Default fasting ratio label | 16:8 Circadian · 20:00 → 12:00 |
| `[HYDRATION_GOAL]` | Daily hydration & minerals target | 8 Glasses · Zero-Calorie Electrolytes |
| `[STREAK_BADGE]` | Current habit streak pill | 9-Day Circadian Streak |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/circadian-fasting-window-tracker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A circadian health coach: set BRAND to your practice name, make 13h Circadian the DEFAULT_PROTOCOL, and rewrite the Stages tab copy around daylight alignment for clients.
- A wellness startup founder: set BRAND and BRAND_SLUG to your app, set HYDRATION_GOAL to your electrolyte target, and keep the 14-day bar chart as the History tab.
- A personal trainer adding a fasting companion: set DEFAULT_PROTOCOL to 16:8 Lean, tune STREAK_BADGE to your challenge name, and point the water tracker at your group goal.
- A clinical nutrition educator: set BRAND to your program, use 18:6 Deep as the default window, and rewrite the metabolic milestone labels in plain teaching language.

## FAQ

### How does the Circadian Metabolic Progress Ring work in the Circadian Fasting Window Tracker?
The Circadian Fasting Window Tracker shows a live ring that counts elapsed fasting hours and minutes against your active window, with the remaining countdown beside it. As time passes, the ring moves through four metabolic milestones: 0–4h Digestive Rest, 4–12h Glycogen Draw, 12–16h Fat Oxidation and 16h+ Cellular Renewal. You start or end a fast with one tap, and the ring updates every second from real timestamp differences.

### Can I change the fasting protocol from 16:8 to 18:6 or 20:4?
Yes. The Circadian Fasting Window Tracker includes four preset protocols: 13h Circadian, 16:8 Lean, 18:6 Deep and 20:4 Extended. Pick a preset and the metabolic ring, remaining countdown and milestone labels adjust to that window length. The default protocol comes from the DEFAULT_PROTOCOL variable, which you set to your own ratio and start-to-end times when you build the template.

### How do I track water and electrolytes in this fasting app template?
The Circadian Fasting Window Tracker has a one-tap Electrolyte and Water Glass Tracker. Each tap logs a glass, and the widget subtitle comes from the HYDRATION_GOAL variable, set by default to 8 Glasses · Zero-Calorie Electrolytes. Change that variable to your own daily target and wording. Logged glasses and fast history are saved in the browser with localStorage, so the app keeps state between visits without a backend.

### Can I use the Circadian Fasting Window Tracker template for a client's wellness app?
Commercial and client use of the Circadian Fasting Window Tracker requires Pro. Pro templates show the brief, stack and variables publicly and the full prompt to Pro members, and Pro includes the source code of the demos. Free prompts and DESIGN.md files are licensed for personal, non-commercial use only. With Pro, set the BRAND, BRAND_SLUG, DEFAULT_PROTOCOL, HYDRATION_GOAL and STREAK_BADGE variables to your client's app.

### What should I change first when adapting the Circadian Fasting Window Tracker?
Start with the BRAND and BRAND_SLUG variables so the app name and localStorage key prefix match your product, then set DEFAULT_PROTOCOL to the fasting ratio and start-to-end times you want active on first load. Update HYDRATION_GOAL and STREAK_BADGE to your own hydration target and streak wording, and rewrite the Timer, Stages and History tab copy to match. Keep the layout, colors and motion as described.

### How do I build a circadian fasting window tracker website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add circadian-fasting-window-tracker, replace [BRAND], [BRAND_SLUG], [DEFAULT_PROTOCOL] and [HYDRATION_GOAL] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Circadian Fasting Window Tracker website template demo?
The SolFast — Circadian Fasting & Hydration PWA case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added.

### What tech stack and pages does the Circadian Fasting Window Tracker website template use?
Circadian Fasting Window Tracker is a single-page website template tailored for habit tracker and health, built with React, Tailwind CSS and Vite and interactive chart, local storage and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Circadian Fasting Window Tracker website template free to use?
Circadian Fasting Window Tracker is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Circadian Fasting Window Tracker website template work on mobile?
Yes. Every Circadian Fasting Window Tracker build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More SaaS, AI & App Sites](../../categories/saas-ai-apps.md) · [Circadian Fasting Window Tracker on VibeFather](https://vibefather.ai/templates/circadian-fasting-window-tracker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
