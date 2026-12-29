# Sourdough Hydration & Bulk Ferment Timer <sup>PRO</sup>

> Zero-bezel offline artisan sourdough baker PWA with baker's percentage math, thermal fermentation curve, and Web Audio fold alarms.

<a href="https://vibefather.ai/templates/sourdough-hydration-bulk-ferment-timer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/sourdough-hydration-bulk-ferment-timer/edd28c86-cfff-4982-8ae5-481491d8df9e/webp.cf3576559e.webp" width="100%" alt="Sourdough Hydration &amp; Bulk Ferment Timer — Offline Mobile Sourdough Hydration PWA built by Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/sourdough-hydration-bulk-ferment-timer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A warm, tactile, zero-bezel offline-first artisan sourdough baking & fermentation PWA crafted for flour-dusted hands in the kitchen (100% edge-to-edge responsive shell with ZERO fake phone bezels). Styled in Stone-Milled Flour Cream, Roasted Crust Espresso, Terracotta Oven Amber, and Starter Sage, it unites a live Baker's Percentage & Hydration Calculator (1–6 loaves, flour blend %, hydration 62%–88%, levain %, salt %, exact gram scale checklist), an interactive Kitchen Temperature (18°C–30°C) Bulk Fermentation Curve SVG predicting optimal bulk rise hours and target % volume rise, a live Step-by-Step Autolyse & Stretch-and-Fold Countdown Timer with synthesized Web Audio wooden-bell chime, 5 curated artisan formulas, and 100% localStorage Crumb Journal + JSON backup export.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../categories/saas-ai-apps.md) |
| Site type | [Mobile App](../../types/mobile-app.md), [Personal Site](../../types/personal.md) |
| Style | [Warm](../../styles/warm.md), [Minimal](../../styles/minimal.md), [Tactile](../../styles/tactile.md) |
| Effects | Tactile Sound, Interactive Diagram, Offline First |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/templates/sourdough-hydration-bulk-ferment-timer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/sourdough-hydration-bulk-ferment-timer?case=edd28c86-cfff-4982-8ae5-481491d8df9e&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/sourdough-hydration-bulk-ferment-timer/edd28c86-cfff-4982-8ae5-481491d8df9e/shot_desktop.df9fbf1f45.webp" width="100%" alt="Sourdough Hydration &amp; Bulk Ferment Timer — LevainClock — Sourdough Hydration &amp; Timer, built by Gemini 4 Neon in Antigravity"></a><br>
<b>LevainClock — Sourdough Hydration &amp; Timer</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/sourdough-hydration-bulk-ferment-timer?case=edd28c86-cfff-4982-8ae5-481491d8df9e&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Sourdough baker PWA name | LevainClock |
| `[DEFAULT_FORMULA]` | Starter preloaded bread formula | Country Boule · 75% Hydration |
| `[DEFAULT_TEMP]` | Initial dough/kitchen temperature °C | 23 |
| `[BATCH_TAG]` | Bake batch badge (no calendar years) | BAKE #14 · WEEKEND COUNTRY LOAF |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/sourdough-hydration-bulk-ferment-timer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A micro-bakery owner: set BRAND to your bakery name, DEFAULT_FORMULA to your signature loaf, and BATCH_TAG to your production run label.
- A sourdough teacher: keep the hydration calculator and fermentation curve, and rewrite the Crumb Journal copy to prompt students to log each practice bake.
- A pastry enthusiast: swap DEFAULT_FORMULA for an enriched dough preset and adjust DEFAULT_TEMP to your kitchen's usual overnight temperature.
- A farmhouse bread club: set BATCH_TAG to the week's bake name and use the JSON backup export to share each member's bake log.

## FAQ

### How does the sourdough hydration calculator work out flour and water weights?
The Sourdough Hydration & Bulk Ferment Timer template calculates baker's percentage math for one to six loaves, with a flour blend percentage, hydration from 62% to 88%, levain and salt percentages, and an exact gram-scale checklist. It splits the levain into its own flour and water at 100% hydration, so the effective hydration shown matches what is actually in the dough.

### How do I use the kitchen temperature to predict bulk fermentation time?
The Sourdough Hydration & Bulk Ferment Timer template plots an interactive bulk fermentation curve for kitchen temperatures between 18°C and 30°C. Set the ambient temperature with the DEFAULT_TEMP variable and the curve predicts optimal bulk rise hours and the target percentage volume rise, so you know when to shape rather than guessing from the clock.

### Can the stretch-and-fold timer chime out loud without me looking at the screen?
Yes. The Sourdough Hydration & Bulk Ferment Timer template runs a step-by-step autolyse and stretch-and-fold countdown with a synthesized wooden-bell chime made with Web Audio, so flour-dusted hands can hear each fold from across the counter. The timer rings and ingredient checklist are built to be read at a glance from a distance.

### Where are my bake logs stored, and can I export them?
The Sourdough Hydration & Bulk Ferment Timer template keeps every entry in its Crumb Journal in your browser's localStorage, with no account or backend, and offers a JSON backup export. Because the data lives only on that device and browser, export the JSON before clearing site data or switching phones if you want to keep past bakes.

### Can I change the starter formula, brand name and batch label in this template?
The Sourdough Hydration & Bulk Ferment Timer template exposes BRAND, DEFAULT_FORMULA, DEFAULT_TEMP and BATCH_TAG as prompt variables, with defaults such as LevainClock, Country Boule · 75% Hydration, 23 and a weekend country loaf batch badge. Change them before generating, then rewrite the default copy in the content file so every headline and label matches your bakery.

### How do I build a sourdough hydration & bulk ferment timer website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add sourdough-hydration-bulk-ferment-timer, replace [BRAND], [DEFAULT_FORMULA], [DEFAULT_TEMP] and [BATCH_TAG] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Sourdough Hydration & Bulk Ferment Timer website template demo?
The LevainClock — Sourdough Hydration & Timer case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added.

### What tech stack and pages does the Sourdough Hydration & Bulk Ferment Timer website template use?
Sourdough Hydration & Bulk Ferment Timer is a single-page website template tailored for productivity and lifestyle, built with React, Tailwind CSS and Vite and tactile sound, interactive diagram and offline first. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Sourdough Hydration & Bulk Ferment Timer website template free to use?
Sourdough Hydration & Bulk Ferment Timer is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Sourdough Hydration & Bulk Ferment Timer website template work on mobile?
Yes. Every Sourdough Hydration & Bulk Ferment Timer build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More SaaS, AI & App Sites](../../categories/saas-ai-apps.md) · [Sourdough Hydration & Bulk Ferment Timer on VibeFather](https://vibefather.ai/templates/sourdough-hydration-bulk-ferment-timer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
