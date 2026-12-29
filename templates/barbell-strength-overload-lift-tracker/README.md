# Barbell Strength Overload Lift Tracker <sup>PRO</sup>

> Zero-bezel offline gym strength PWA with visual barbell plate loader SVG, 1RM estimator, Web Audio rest timer, and PR log.

<a href="https://vibefather.ai/templates/barbell-strength-overload-lift-tracker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/barbell-strength-overload-lift-tracker/0b7cd332-fdd8-46b9-a810-444792358949/webp.8c1b7d80d4.webp" width="100%" alt="Barbell Strength Overload Lift Tracker — Offline Mobile Strength &amp; Barbell Plate PWA built by Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/barbell-strength-overload-lift-tracker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A zero-bezel, edge-to-edge offline-first gym strength & progressive overload PWA engineered for lightning-fast one-handed logging between heavy barbell sets. Styled in Matte Gym Carbon, Chalk Plate Ivory, Signal Volt Lime, and calibrated competition plate hues (Red 25kg, Blue 20kg, Yellow 15kg, Green 10kg, White 5kg, Black 2.5kg), it unites an Active Session Progressive Overload Logger (showing prior-session ghost targets, one-tap set completion, RPE 6–10 pills, live Epley Estimated 1RM, and session tonnage), an interactive Visual Barbell Plate Loader SVG computing exact per-side plate breakdown in kg or lb, a floating Web Audio Rest Countdown Timer with crisp chime, 4 compound training splits, an SVG 1RM progression trend chart, and 100% localStorage + JSON export persistence — with ZERO fake phone bezels.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../categories/saas-ai-apps.md) |
| Site type | [Mobile App](../../types/mobile-app.md), [Personal Site](../../types/personal.md) |
| Style | [Minimal](../../styles/minimal.md), [Tactile](../../styles/tactile.md), [Dark](../../styles/dark.md) |
| Effects | Tactile Sound, Interactive Diagram, Offline First |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/templates/barbell-strength-overload-lift-tracker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/barbell-strength-overload-lift-tracker?case=0b7cd332-fdd8-46b9-a810-444792358949&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/barbell-strength-overload-lift-tracker/0b7cd332-fdd8-46b9-a810-444792358949/shot_desktop.ff63b246c0.webp" width="100%" alt="Barbell Strength Overload Lift Tracker — IronRack — Progressive Barbell Tracker, built by Gemini 4 Neon in Antigravity"></a><br>
<b>IronRack — Progressive Barbell Tracker</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/barbell-strength-overload-lift-tracker?case=0b7cd332-fdd8-46b9-a810-444792358949&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Strength tracker PWA name | IronRack |
| `[UNIT_DEFAULT]` | Default weight unit (kg or lb) | kg |
| `[SESSION_TAG]` | Current mesocycle training block badge | MESOCYCLE 02 · WEEK 6 |
| `[ATHLETE_SPLIT]` | Default active training split | Lower Power — Back Squat & RDL |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/barbell-strength-overload-lift-tracker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A powerlifting coach: set the brand to your gym name, replace the four compound splits with your lifters' meet prep blocks, and keep the plate loader for competition plates.
- A home gym owner: set the default unit to lb, swap the training splits for dumbbell and rack-based sessions, and use the rest timer between accessory sets.
- A strength athlete logging a mesocycle: change the session tag to your current block and week, then use the RPE pills and 1RM chart to track weekly overload.
- A personal trainer building a client tool: rename the brand for your coaching service, load your own exercise list, and export the JSON log to review client sessions offline.

## FAQ

### How does the visual barbell plate loader work in the Barbell Strength Overload Lift Tracker?
The Barbell Strength Overload Lift Tracker includes an interactive SVG barbell that calculates the exact plate breakdown per side for any weight you enter, in kg or lb. It uses calibrated competition plate colors: Red 25kg, Blue 20kg, Yellow 15kg, Green 10kg, White 5kg and Black 2.5kg. You see which plates go on each collar in about a second, so you can load the bar without mental math between sets.

### Can the Barbell Strength Overload Lift Tracker estimate my one-rep max and track PRs over time?
The Barbell Strength Overload Lift Tracker shows a live Epley estimated 1RM during each session and keeps a personal record log in localStorage. A separate SVG trend chart plots your 1RM progression across sessions. Set completion, RPE 6–10 pills and session tonnage feed the same data, so the estimate updates as you log sets rather than requiring a separate test day.

### How do I add a rest timer with sound to a gym PWA built from this template?
The Barbell Strength Overload Lift Tracker already ships a floating Web Audio rest countdown timer with a crisp chime. It starts when you complete a set and stays visible while you move around the session. If you want a different rest length per exercise, adjust the timer duration in the content file and the session logic, then rebuild. No audio files are needed because the chime is synthesized in the browser.

### Can I use the Barbell Strength Overload Lift Tracker for a personal training business or client app?
Commercial and client use of the Barbell Strength Overload Lift Tracker requires Pro, which also gives you the full prompt and the demo source code. Free templates' prompts and every DESIGN.md are licensed for personal, non-commercial use only. For a coaching business, you would set the brand name, default unit and training split, then rebuild the content file around your own programs before handing it to clients.

### What should I change first in the Barbell Strength Overload Lift Tracker to make it my own gym app?
Start with the brand name, default weight unit and the session tag badge, then set the active training split. The template preloads four compound training splits, so replace them with your own program names and exercises in the content file. After that, review the RPE pill range and the rest timer length to match how you coach, and check the plate loader on a phone before rebuilding.

### How do I build a barbell strength overload lift tracker website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add barbell-strength-overload-lift-tracker, replace [BRAND], [UNIT_DEFAULT], [SESSION_TAG] and [ATHLETE_SPLIT] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Barbell Strength Overload Lift Tracker website template demo?
The IronRack — Progressive Barbell Tracker case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added.

### What tech stack and pages does the Barbell Strength Overload Lift Tracker website template use?
Barbell Strength Overload Lift Tracker is a single-page website template tailored for productivity and fitness, built with React, Tailwind CSS and Vite and tactile sound, interactive diagram and offline first. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Barbell Strength Overload Lift Tracker website template free to use?
Barbell Strength Overload Lift Tracker is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Barbell Strength Overload Lift Tracker website template work on mobile?
Yes. Every Barbell Strength Overload Lift Tracker build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More SaaS, AI & App Sites](../../categories/saas-ai-apps.md) · [Barbell Strength Overload Lift Tracker on VibeFather](https://vibefather.ai/templates/barbell-strength-overload-lift-tracker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
