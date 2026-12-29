# Gongfu Tea Brewing Timer App <sup>PRO</sup>

> Zero-bezel ceramic and washi mobile PWA for gongfu tea steeping with leaf-ratio calculator, multi-infusion timer, and bowl chime.

<a href="https://vibefather.ai/templates/gongfu-tea-brewing-timer-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/gongfu-tea-brewing-timer-app/f2e06a19-2d34-490e-97dc-98e1af0825d8/webp.c215af9a6f.webp" width="100%" alt="Gongfu Tea Brewing Timer App — Zero-Bezel Gongfu Tea Steep Timer PWA built by Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/gongfu-tea-brewing-timer-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A serene, ultra-tactile zero-bezel daylight mobile PWA crafted for gongfu and western loose-leaf tea rituals. Centered cleanly at mobile ergonomics (`max-w-[430px]` over quiet warm stone on desktop, native edge-to-edge on `390×844` mobile — zero fake phone bezels or notches!), it pairs a **centered SVG celadon porcelain steep progress ring** with an **8-Cultivar Loose-Leaf Library** (*High-Mountain Oolong*, *Aged Raw Puerh*, *Wuyi Rock Oolong*, *Silver Needle White*, *Dragonwell Green*, *Sun-Moon Black*, *Charcoal Tieguanyin*, *Jasmine Pearl*). Toggle **Gongfu vs Western** brewing, slide your gaiwan or teapot volume (`60 ml–300 ml`) to auto-calculate exact leaf grams and water temperature (`°C / °F`), step progressively through **Rinse + Infusions #1–#10** (auto-incrementing seconds per steep with `±5s` nudge and gentle **Web Audio bronze singing-bowl chime**), and record aroma notes & liquor color swatches in an offline `localStorage` **Tea Tasting Journal**.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../categories/saas-ai-apps.md) |
| Site type | [Mobile App](../../types/mobile-app.md) |
| Style | [Minimal](../../styles/minimal.md), [Warm](../../styles/warm.md), [Daylight](../../styles/daylight.md) |
| Effects | Tactile Sound, Offline PWA |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/templates/gongfu-tea-brewing-timer-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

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

- A specialty tea shop: set [BRAND] to your shop name, load your best-selling oolong as [DEFAULT_TEA], and rewrite the cultivar library with your shelf teas.
- A tea educator or course creator: keep the multi-infusion timer and tasting journal, then rewrite the library notes as lesson prompts for students learning gongfu technique.
- A ceramics studio selling gaiwans: set [DEFAULT_VESSEL] to your 100 ml gaiwan, match the celadon and terracotta palette to your glaze, and link the footer to your shop.
- A mindful lifestyle creator: set [BRAND] to your ritual app name, choose a calming default cultivar, and use the aroma notes journal as a daily tea practice log.

## FAQ

### How does the multi-infusion timer work for gongfu tea steeping?
The Gongfu Tea Brewing Timer App steps through Rinse and Infusions #1–#10, auto-incrementing the seconds for each steep. You can nudge any steep by ±5 seconds, and the timer plays a Web Audio bronze singing-bowl chime when the steep ends. Switch between Gongfu and Western brewing to change the infusion schedule.

### How do I set the leaf-to-water ratio for my gaiwan or teapot?
Slide the vessel volume between 60 ml and 300 ml in the Gongfu Tea Brewing Timer App and it calculates the exact leaf grams and water temperature for the selected tea. You can switch the temperature display between °C and °F. The default vessel is a 120 ml Clay Gaiwan, and the default cultivar is Wuyi Rock Oolong.

### Can I use the tea tasting journal offline?
Yes. The Gongfu Tea Brewing Timer App stores aroma notes and liquor color swatches in an offline localStorage Tea Tasting Journal. Because the journal lives in the browser, it stays with that device and browser unless you export or copy the notes yourself. The app itself is built as a mobile PWA with no backend.

### Which teas are included in the loose-leaf library?
The Gongfu Tea Brewing Timer App includes an 8-Cultivar Loose-Leaf Library: High-Mountain Oolong, Aged Raw Puerh, Wuyi Rock Oolong, Silver Needle White, Dragonwell Green, Sun-Moon Black, Charcoal Tieguanyin and Jasmine Pearl. You set which cultivar loads first with the DEFAULT_TEA variable, and you can rewrite the library copy in the content file.

### What should I change first to make this tea timer my own app?
Start with the BRAND variable to name your tea ritual app, then set DEFAULT_TEA and DEFAULT_VESSEL so the app opens on your house tea and usual gaiwan. Rewrite the cultivar library copy in the content file to match your teas, and adjust the Gongfu and Western infusion schedules if your steeping method differs.

### How do I build a gongfu tea brewing timer app template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add gongfu-tea-brewing-timer-app, replace [BRAND], [DEFAULT_TEA] and [DEFAULT_VESSEL] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Gongfu Tea Brewing Timer App template demo?
The GaiwanNote — Gongfu Tea Steep Timer PWA case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added.

### What tech stack and pages does the Gongfu Tea Brewing Timer App template use?
Gongfu Tea Brewing Timer App is a single-page website template tailored for utility and lifestyle, built with React, Tailwind CSS and Vite and tactile sound and offline pwa. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Gongfu Tea Brewing Timer App template free to use?
Gongfu Tea Brewing Timer App is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Gongfu Tea Brewing Timer App template work on mobile?
Yes. Every Gongfu Tea Brewing Timer App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More SaaS, AI & App Sites](../../categories/saas-ai-apps.md) · [Gongfu Tea Brewing Timer App on VibeFather](https://vibefather.ai/templates/gongfu-tea-brewing-timer-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
