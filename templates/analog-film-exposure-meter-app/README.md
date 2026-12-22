# Analog Film Exposure Meter App <sup>PRO</sup>

> Zero-bezel mechanical film light meter PWA with coupled ISO, aperture, and shutter dials, reciprocity timer, and 36-frame roll log.

<a href="https://vibefather.ai/templates/analog-film-exposure-meter-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/analog-film-exposure-meter-app/229912f0-0978-4f73-9db3-2414c3678ec7/webp.280b0a9e0f.webp" width="100%" alt="Analog Film Exposure Meter App — Tactile Film Exposure Light Meter PWA built by GPT-6.3 Astra and Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/analog-film-exposure-meter-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A tactile, zero-bezel precision mobile PWA engineered for 35mm and medium-format film photographers. Centered cleanly in an authentic anodized aluminum and engraved brass rangefinder dial interface (zero fake phone bezels or notches!), it couples **ISO (`25–6400`)**, **Aperture (`f/1.4–f/22`)**, and **Shutter Speed (`1/4000s–30s`)** around a live analog EV needle meter with **EV-Lock Reciprocity Shifting** (spin aperture and watch shutter step automatically to hold exact exposure!). Includes **10 Sunny-16 Ambient Light Presets** (`Snow EV16` to `Candlelight EV4`), **ND Filter (`ND2–ND1000`) & Exposure Compensation (`-3` to `+3 EV`)**, a **Schwarzschild Reciprocity Failure Calculator & Live Long-Exposure Buzzer Timer** for 5 generic film emulsions, and an offline `localStorage` **36-Frame Film Roll Log** with one-click CSV export.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Mobile App](../../types/mobile-app.md) |
| Style | [Tactile](../../styles/tactile.md), [Dark](../../styles/dark.md), [Minimal](../../styles/minimal.md) |
| Effects | Interactive Dials, Offline PWA |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex, <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/analog-film-exposure-meter-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/analog-film-exposure-meter-app?case=229912f0-0978-4f73-9db3-2414c3678ec7&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/analog-film-exposure-meter-app/229912f0-0978-4f73-9db3-2414c3678ec7/shot_desktop.fcb2739283.webp" width="100%" alt="Analog Film Exposure Meter App — SilverStop — Rangefinder Light Meter &amp; Roll Log PWA, built by GPT-6.3 Astra in Codex"></a><br>
<b>SilverStop — Rangefinder Light Meter &amp; Roll Log PWA</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/templates/analog-film-exposure-meter-app?case=229912f0-0978-4f73-9db3-2414c3678ec7&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/analog-film-exposure-meter-app?case=52b93376-1c0d-4837-b2c5-dda69d85abbd&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/analog-film-exposure-meter-app/52b93376-1c0d-4837-b2c5-dda69d85abbd/shot_desktop.f4323cafe5.webp" width="100%" alt="Analog Film Exposure Meter App — LuxDial — Mechanical Film Exposure Meter PWA, built by Gemini 4 Neon in Antigravity"></a><br>
<b>LuxDial — Mechanical Film Exposure Meter PWA</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/analog-film-exposure-meter-app?case=52b93376-1c0d-4837-b2c5-dda69d85abbd&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Film light meter app name | LuxDial |
| `[DEFAULT_STOCK]` | Default generic film emulsion | Panchromatic 400 (B&W) |
| `[DEFAULT_ROLL]` | Default active film roll title | ROLL #12 · HARBOR FOG |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/analog-film-exposure-meter-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A camera shop's in-store meter: set BRAND to the shop name, keep the Sunny-16 presets and print the CSV roll log as a free handout for customers.
- A film photography course: set DEFAULT_STOCK to the emulsion students shoot, rename the scene presets to lesson exercises and have students log their first roll.
- A large-format landscape shooter: set DEFAULT_ROLL to the trip, lean on the reciprocity timer and ND filters for long exposures, and export each sheet film frame.
- A medium-format portrait studio: set BRAND to the studio, use exposure compensation for filter factors and keep the 36-frame log as a session record.

## FAQ

### How does the exposure meter calculate EV from ISO, aperture and shutter speed?
The Analog Film Exposure Meter App template computes EV100 with the standard photographic formula: EV equals log2 of aperture squared divided by shutter time, minus log2 of ISO divided by 100. The coupled dials keep ISO from 25 to 6400, aperture from f/1.4 to f/22 and shutter from 1/4000s to 30s in sync, and the analog needle moves as you turn any of them. The math lives in the prompt so the AI agent implements it exactly.

### Can I log my film frames and export them as a spreadsheet?
Yes. The Analog Film Exposure Meter App template includes a 36-frame film roll log stored in the browser with localStorage, so entries survive a reload and work offline. Each frame records the exposure you metered, and one click exports the whole roll as a CSV file you can open in any spreadsheet. Set DEFAULT_ROLL and DEFAULT_STOCK to name your active roll and emulsion.

### What is reciprocity failure and how does the long-exposure timer handle it?
Reciprocity failure means very long exposures need more time than the meter suggests, and the Analog Film Exposure Meter App template corrects for it with a Schwarzschild calculation. It applies a correction exponent between 1.26 and 1.34 per generic film emulsion, then runs a live long-exposure buzzer timer so you know when to close the shutter. Five generic film stocks are included, with no real brand names.

### How do I rebrand the meter for my own film photography app?
Change three variables in the prompt before you run it. BRAND sets the app name shown across the dial interface, DEFAULT_STOCK sets the starting film emulsion, and DEFAULT_ROLL sets the active roll title. The template also keeps all copy in one content file, so after the build you can swap headlines, labels and scene preset names without touching the components.

### Can I use this template for a client's photography app or a commercial product?
Commercial and client use of the Analog Film Exposure Meter App template requires Pro. Pro members see the full prompt and get the source code of the demos, while the brief, stack and variables are public. Free prompts and every DESIGN.md are licensed for personal, non-commercial use only. Check the licensing terms before you ship anything you charge for.

### How do I build an analog film exposure meter app template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add analog-film-exposure-meter-app, replace [BRAND], [DEFAULT_STOCK] and [DEFAULT_ROLL] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Analog Film Exposure Meter App template demo?
The SilverStop — Rangefinder Light Meter & Roll Log PWA case was built by GPT-6.3 Astra in Codex; the LuxDial — Mechanical Film Exposure Meter PWA case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Analog Film Exposure Meter App template use?
Analog Film Exposure Meter App is a single-page website template tailored for utility and photography, built with React, Tailwind CSS and Vite and interactive dials and offline pwa. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Analog Film Exposure Meter App template free to use?
Analog Film Exposure Meter App is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Analog Film Exposure Meter App template work on mobile?
Yes. Every Analog Film Exposure Meter App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Analog Film Exposure Meter App on VibeFather](https://vibefather.ai/templates/analog-film-exposure-meter-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
