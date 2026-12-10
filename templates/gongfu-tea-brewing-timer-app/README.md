# Gongfu Tea Brewing Timer App <sup>PRO</sup>

> Zero-bezel ceramic and washi mobile PWA for gongfu tea steeping with leaf-ratio calculator, multi-infusion timer, and bowl chime.

<a href="https://vibefather.ai/templates/gongfu-tea-brewing-timer-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/gongfu-tea-brewing-timer-app/f2e06a19-2d34-490e-97dc-98e1af0825d8/webp.c215af9a6f.webp" width="100%" alt="Gongfu Tea Brewing Timer App — Zero-Bezel Gongfu Tea Steep Timer PWA built by Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/gongfu-tea-brewing-timer-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A serene, ultra-tactile zero-bezel daylight mobile PWA crafted for gongfu and western loose-leaf tea rituals. Centered cleanly at mobile ergonomics (`max-w-[430px]` over quiet warm stone on desktop, native edge-to-edge on `390×844` mobile — zero fake phone bezels or notches!), it pairs a **centered SVG celadon porcelain steep progress ring** with an **8-Cultivar Loose-Leaf Library** (*High-Mountain Oolong*, *Aged Raw Puerh*, *Wuyi Rock Oolong*, *Silver Needle White*, *Dragonwell Green*, *Sun-Moon Black*, *Charcoal Tieguanyin*, *Jasmine Pearl*). Toggle **Gongfu vs Western** brewing, slide your gaiwan or teapot volume (`60 ml–300 ml`) to auto-calculate exact leaf grams and water temperature (`°C / °F`), step progressively through **Rinse + Infusions #1–#10** (auto-incrementing seconds per steep with `±5s` nudge and gentle **Web Audio bronze singing-bowl chime**), and record aroma notes & liquor color swatches in an offline `localStorage` **Tea Tasting Journal**.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Mobile App](../../types/mobile-app.md) |
| Style | [Minimal](../../styles/minimal.md), [Warm](../../styles/warm.md), [Daylight](../../styles/daylight.md) |
| Effects | Tactile Sound, Offline PWA |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/gongfu-tea-brewing-timer-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/gongfu-tea-brewing-timer-app?case=f2e06a19-2d34-490e-97dc-98e1af0825d8&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/gongfu-tea-brewing-timer-app/f2e06a19-2d34-490e-97dc-98e1af0825d8/shot_desktop.a293f1e678.webp" width="100%" alt="Gongfu Tea Brewing Timer App — GaiwanNote — Gongfu Tea Steep Timer PWA, built by Gemini 4 Neon in Antigravity"></a><br>
<b>GaiwanNote — Gongfu Tea Steep Timer PWA</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/gongfu-tea-brewing-timer-app?case=f2e06a19-2d34-490e-97dc-98e1af0825d8&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Tea brewing ritual app name | GaiwanNote |
| `[DEFAULT_TEA]` | Default loaded tea cultivar | Wuyi Rock Oolong |
| `[DEFAULT_VESSEL]` | Default vessel subtitle | 120 ml Clay Gaiwan |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/gongfu-tea-brewing-timer-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A specialty tea shop: set BRAND to your shop name, replace the 8-cultivar library with your shelf list, and set DEFAULT_TEA to your house oolong.
- A tea educator or sommelier: keep the Gongfu mode, rewrite the journal prompts to ask students for aroma and mouthfeel, and use the infusion steps as a lesson outline.
- A ceramics studio selling gaiwans: set DEFAULT_VESSEL to each gaiwan you sell and use the 60 ml to 300 ml volume range to show the right leaf dose for every size.
- A mindful lifestyle creator: set BRAND to your ritual name, keep the daylight washi look, and trim the library to three teas your audience brews at home.

## FAQ

### How does the Gongfu Tea Brewing Timer App calculate how many grams of tea leaves I need?
The Gongfu Tea Brewing Timer App asks for your vessel volume, which slides from 60 ml to 300 ml, and the tea you picked from its 8-cultivar loose-leaf library. From those two inputs it works out the exact leaf grams and the water temperature in °C or °F, so you do not have to look up ratios. Change the vessel size and the numbers update before you start steeping.

### Can the gongfu timer step through multiple infusions with different steep times?
Yes. The Gongfu Tea Brewing Timer App runs a Rinse step and then Infusions #1 through #10, and each infusion gets its own steep time that increases as you go. You can nudge any steep by plus or minus 5 seconds, and the bronze singing-bowl chime, played through Web Audio, tells you when to pour. Switch between Gongfu and Western brewing modes depending on how you are making the tea.

### Does the tea tasting journal work without an internet connection?
The Tea Tasting Journal in the Gongfu Tea Brewing Timer App saves aroma notes and liquor color swatches to your browser's localStorage, so entries stay on the device and are there when you reopen the app offline. The template is built as a mobile PWA with no backend and no external APIs, so nothing is sent to a server. Clearing browser data will remove saved notes.

### Can I change the tea cultivars and default tea in the Gongfu Tea Brewing Timer App?
The Gongfu Tea Brewing Timer App ships with an 8-cultivar loose-leaf library and loads Wuyi Rock Oolong by default. In the prompt, the variables DEFAULT_TEA, DEFAULT_VESSEL and BRAND set the starting cultivar, the vessel subtitle and the app name, and you rewrite the copy in one content file to match. You can extend the library to the teas you actually keep on the shelf.

### Can I use the Gongfu Tea Brewing Timer App for a tea shop or client project?
The Gongfu Tea Brewing Timer App is a Pro template. Pro membership shows the full prompt to members, includes the source code of the demos, and covers commercial and client use. Free prompts and DESIGN.md files are for personal, non-commercial use under CC BY-NC 4.0. A tea shop could rebrand the app, swap in its own cultivars and link the journal to its own tasting program.

### How do I build a gongfu tea brewing timer app template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add gongfu-tea-brewing-timer-app, replace [BRAND], [DEFAULT_TEA] and [DEFAULT_VESSEL] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Gongfu Tea Brewing Timer App template demo?
The GaiwanNote — Gongfu Tea Steep Timer PWA case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added.

### What tech stack and pages does the Gongfu Tea Brewing Timer App template use?
Gongfu Tea Brewing Timer App is a single-page website template tailored for utility and food drink, built with Tailwind CSS, React and Vite and tactile sound and offline pwa. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Gongfu Tea Brewing Timer App template free to use?
Gongfu Tea Brewing Timer App is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Gongfu Tea Brewing Timer App template work on mobile?
Yes. Every Gongfu Tea Brewing Timer App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Gongfu Tea Brewing Timer App on VibeFather](https://vibefather.ai/templates/gongfu-tea-brewing-timer-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
