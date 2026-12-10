# Circadian Fasting Window Tracker <sup>PRO</sup>

> Zero-bezel warm limestone mobile PWA guiding 16:8, 18:6, and 13h circadian fasting windows with metabolic phase ring and electrolyte log.

<a href="https://vibefather.ai/templates/circadian-fasting-window-tracker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/circadian-fasting-window-tracker/09388a26-b55a-4c40-b3b4-476f2ee4bb6b/webp.f22ed37e4d.webp" width="100%" alt="Circadian Fasting Window Tracker — Circadian Fasting &amp; Metabolic Timer PWA built by Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/circadian-fasting-window-tracker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A serene, zero-bezel warm limestone-and-sage mobile PWA designed for calm intermittent fasting and circadian rhythm alignment. Styled in Warm Limestone Paper, Deep Olive Ink, Sage Fast Ring, Amber Eating Window, and Hydrate Slate (strictly edge-to-edge on mobile with zero fake iPhone bezel, expanding cleanly to a tranquil 2-column centered layout on desktop), it includes a live **Circadian Metabolic Progress Ring** displaying elapsed hours/minutes, remaining window countdown, Start/End Fast 1-tap controls, editable start time, and live metabolic milestones (`0–4h Digestive Rest`, `4–12h Glycogen Draw`, `12–16h Fat Oxidation`, `16h+ Cellular Renewal`), 4 preset protocols (`13h Circadian`, `16:8 Lean`, `18:6 Deep`, `20:4 Extended`), a 1-tap **Electrolyte & Water Glass Tracker**, and a 14-day fasting duration bar chart persisted cleanly in `localStorage`.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Mobile App](../../types/mobile-app.md) |
| Style | [Minimal](../../styles/minimal.md), [Warm](../../styles/warm.md), [Light](../../styles/light.md) |
| Effects | Micro-interactions, Local Storage, Interactive Chart |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/circadian-fasting-window-tracker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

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

- A solo fasting coach: set BRAND to your practice name, keep the 16:8 Lean protocol as the default, and rewrite the stage copy to match your own program's language.
- A circadian health newsletter: use the 13h Circadian preset as DEFAULT_PROTOCOL and point the STREAK_BADGE at your community's current challenge.
- A hydration-first wellness app: raise HYDRATION_GOAL to your target, keep the electrolyte glass tracker prominent, and adjust the amber eating window color to your brand.
- A founder-focused focus routine: rename the metabolic stages around daytime mental clarity and set the default window to match a working day's eating schedule.

## FAQ

### How does the fasting window tracker know which metabolic phase I'm in?
The Circadian Fasting Window Tracker compares the live elapsed time of your current fast against four milestones: 0–4h Digestive Rest, 4–12h Glycogen Draw, 12–16h Fat Oxidation, and 16h+ Cellular Renewal. The metabolic progress ring shows elapsed hours and minutes plus the remaining window countdown, and the stage label updates as your fast crosses each threshold, so you always see where you are without doing the math.

### Can I change the fasting protocol or start time after I begin a fast?
Yes. The Circadian Fasting Window Tracker includes four preset protocols — 13h Circadian, 16:8 Lean, 18:6 Deep, and 20:4 Extended — and an editable start time. You can switch the active protocol or adjust when the fast began, and the ring, countdown and metabolic milestones recalculate from the new timestamps. Start Fast and End Fast are single-tap controls, and your state is saved in localStorage so it survives a page reload.

### Does the water and electrolyte tracker count toward my hydration goal?
The electrolyte and water glass tracker logs each glass with one tap and shows your progress against the daily hydration target set in the HYDRATION_GOAL variable, which defaults to 8 Glasses · Zero-Calorie Electrolytes. The tracker is a simple counter rather than a nutrition calculator, so it records how many glasses you have logged today and resets with your day, keeping the app focused on fasting windows and hydration rather than detailed food logging.

### Where is my fasting history stored, and will I lose it if I close the app?
The Circadian Fasting Window Tracker stores your fast state, start time, protocol and the 14-day fasting duration bar chart in your browser's localStorage under a key prefixed with the BRAND_SLUG value. Closing the tab or reloading the page keeps your data on that device and browser. Because there is no backend or account system, history does not sync between devices, and clearing site data in your browser will remove the stored fasts.

### Can I use the Circadian Fasting Window Tracker for a client's wellness brand?
Commercial and client use of the Circadian Fasting Window Tracker requires Pro. The template is a Pro template, so the brief, stack and variables are public while the full prompt and the demo source code come with Pro membership. Free templates' prompts and every DESIGN.md are licensed for personal, non-commercial use only. For a client build, set BRAND and BRAND_SLUG to their name and handle so their localStorage keys and copy are their own.

### How do I build a circadian fasting window tracker website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add circadian-fasting-window-tracker, replace [BRAND], [BRAND_SLUG], [DEFAULT_PROTOCOL] and [HYDRATION_GOAL] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Circadian Fasting Window Tracker website template demo?
The SolFast — Circadian Fasting & Hydration PWA case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added.

### What tech stack and pages does the Circadian Fasting Window Tracker website template use?
Circadian Fasting Window Tracker is a single-page website template tailored for habit tracker and health, built with Tailwind CSS, React and Vite and micro-interactions, local storage and interactive chart. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Circadian Fasting Window Tracker website template free to use?
Circadian Fasting Window Tracker is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Circadian Fasting Window Tracker website template work on mobile?
Yes. Every Circadian Fasting Window Tracker build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Circadian Fasting Window Tracker on VibeFather](https://vibefather.ai/templates/circadian-fasting-window-tracker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
