# Sourdough Hydration & Bulk Ferment Timer <sup>PRO</sup>

> Zero-bezel offline artisan sourdough baker PWA with baker's percentage math, thermal fermentation curve, and Web Audio fold alarms.

<a href="https://vibefather.ai/templates/sourdough-hydration-bulk-ferment-timer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/sourdough-hydration-bulk-ferment-timer/edd28c86-cfff-4982-8ae5-481491d8df9e/webp.cf3576559e.webp" width="100%" alt="Sourdough Hydration &amp; Bulk Ferment Timer — Offline Mobile Sourdough Hydration PWA built by Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/sourdough-hydration-bulk-ferment-timer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A warm, tactile, zero-bezel offline-first artisan sourdough baking & fermentation PWA crafted for flour-dusted hands in the kitchen (100% edge-to-edge responsive shell with ZERO fake phone bezels). Styled in Stone-Milled Flour Cream, Roasted Crust Espresso, Terracotta Oven Amber, and Starter Sage, it unites a live Baker's Percentage & Hydration Calculator (1–6 loaves, flour blend %, hydration 62%–88%, levain %, salt %, exact gram scale checklist), an interactive Kitchen Temperature (18°C–30°C) Bulk Fermentation Curve SVG predicting optimal bulk rise hours and target % volume rise, a live Step-by-Step Autolyse & Stretch-and-Fold Countdown Timer with synthesized Web Audio wooden-bell chime, 5 curated artisan formulas, and 100% localStorage Crumb Journal + JSON backup export.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Personal Site](../../types/personal.md), [Mobile App](../../types/mobile-app.md) |
| Style | [Minimal](../../styles/minimal.md), [Warm](../../styles/warm.md), [Tactile](../../styles/tactile.md) |
| Effects | Tactile Sound, Interactive Diagram, Offline First |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/sourdough-hydration-bulk-ferment-timer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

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

- A micro-bakery selling weekly loaves: set the brand to your bakery name, make your signature loaf the default formula, and change the batch badge to your bake count.
- A sourdough teacher running classes: keep the five formulas as lesson presets, set the default temperature to the classroom, and use the fold timer to pace each stage.
- A pastry enthusiast baking at home: lower the default hydration for a stiffer dough, adjust the flour blend percentages to your flour, and log each bake in the Crumb Journal.
- A bread club sharing formulas: export the Crumb Journal as JSON after each bake and pass the file around so members compare hydration and rise results.

## FAQ

### How does the sourdough hydration calculator handle levain so the hydration number is accurate?
The Baker's Percentage & Hydration Calculator in the Sourdough Hydration & Bulk Ferment Timer splits the levain into its flour and water parts before adding them to the total, so the effective hydration reflects the whole dough rather than just the water you pour in. You set the number of loaves from 1 to 6, flour blend percentages, hydration from 62% to 88%, levain percentage and salt percentage, and the template returns exact gram weights you can read from across the counter.

### How do I use the bulk fermentation curve to know when my dough is ready?
The Kitchen Temperature Bulk Fermentation Curve in the Sourdough Hydration & Bulk Ferment Timer takes the ambient temperature you enter between 18°C and 30°C and plots predicted bulk rise hours against target volume rise. Set the temperature to match your kitchen, read the suggested rise time and percentage, then use the step-by-step autolyse and stretch-and-fold countdown timer to follow the schedule. The curve is a guide, so judge the dough itself as you go.

### Can I keep a record of my bakes and move it to another device?
The Crumb Journal in the Sourdough Hydration & Bulk Ferment Timer stores your bake logs in localStorage on the device you use, with no account or backend. You can export the journal as a JSON backup file and keep it wherever you like. Because the journal lives in the browser, clearing site data removes it, so export a backup before you wipe anything or switch phones.

### What are the five artisan formulas included, and can I change them?
The Sourdough Hydration & Bulk Ferment Timer ships with five curated artisan formulas, and the default active preset is the Country Boule at 75% hydration. The formula name, starting hydration and default kitchen temperature are all editable values in the template, so you can point the default preset at your own house loaf and rewrite the batch badge to match how you label your bakes.

### Does the fold alarm make a sound, and does the timer keep working without internet?
The stretch-and-fold countdown timer in the Sourdough Hydration & Bulk Ferment Timer plays a synthesized wooden-bell chime through Web Audio when each fold is due, so you hear it from another room without a separate alarm app. The site is built as an offline-first PWA with no backend or external APIs, so once it is loaded it runs from the browser without a connection and keeps your journal in localStorage.

### How do I build a sourdough hydration & bulk ferment timer website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add sourdough-hydration-bulk-ferment-timer, replace [BRAND], [DEFAULT_FORMULA], [DEFAULT_TEMP] and [BATCH_TAG] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Sourdough Hydration & Bulk Ferment Timer website template demo?
The LevainClock — Sourdough Hydration & Timer case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added.

### What tech stack and pages does the Sourdough Hydration & Bulk Ferment Timer website template use?
Sourdough Hydration & Bulk Ferment Timer is a single-page website template tailored for productivity and hospitality, built with Tailwind CSS, React and Vite and tactile sound, interactive diagram and offline first. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Sourdough Hydration & Bulk Ferment Timer website template free to use?
Sourdough Hydration & Bulk Ferment Timer is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Sourdough Hydration & Bulk Ferment Timer website template work on mobile?
Yes. Every Sourdough Hydration & Bulk Ferment Timer build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Sourdough Hydration & Bulk Ferment Timer on VibeFather](https://vibefather.ai/templates/sourdough-hydration-bulk-ferment-timer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
