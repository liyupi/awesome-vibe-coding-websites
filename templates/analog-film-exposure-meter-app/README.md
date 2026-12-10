# Analog Film Exposure Meter App <sup>PRO</sup>

> Zero-bezel mechanical film light meter PWA with coupled ISO, aperture, and shutter dials, reciprocity timer, and 36-frame roll log.

<a href="https://vibefather.ai/templates/analog-film-exposure-meter-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/analog-film-exposure-meter-app/52b93376-1c0d-4837-b2c5-dda69d85abbd/webp.7ee94aa855.webp" width="100%" alt="Analog Film Exposure Meter App — Tactile Film Exposure Light Meter PWA built by Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/analog-film-exposure-meter-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A tactile, zero-bezel precision mobile PWA engineered for 35mm and medium-format film photographers. Centered cleanly in an authentic anodized aluminum and engraved brass rangefinder dial interface (zero fake phone bezels or notches!), it couples **ISO (`25–6400`)**, **Aperture (`f/1.4–f/22`)**, and **Shutter Speed (`1/4000s–30s`)** around a live analog EV needle meter with **EV-Lock Reciprocity Shifting** (spin aperture and watch shutter step automatically to hold exact exposure!). Includes **10 Sunny-16 Ambient Light Presets** (`Snow EV16` to `Candlelight EV4`), **ND Filter (`ND2–ND1000`) & Exposure Compensation (`-3` to `+3 EV`)**, a **Schwarzschild Reciprocity Failure Calculator & Live Long-Exposure Buzzer Timer** for 5 generic film emulsions, and an offline `localStorage` **36-Frame Film Roll Log** with one-click CSV export.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Mobile App](../../types/mobile-app.md) |
| Style | [Minimal](../../styles/minimal.md), [Dark](../../styles/dark.md), [Tactile](../../styles/tactile.md) |
| Effects | Interactive Dials, Offline PWA |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/analog-film-exposure-meter-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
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

- A film photography school: set [BRAND] to the course name, use the Sunny-16 presets as teaching scenes, and name [DEFAULT_ROLL] after the class exercise roll.
- A camera repair shop: rebrand the meter for customers testing vintage meterless bodies, and set [DEFAULT_STOCK] to the film you stock most often.
- A photography YouTuber: set [BRAND] to your channel, use the 36-frame roll log to record shooting challenges, and export the CSV for video notes.
- A film lab or camera club: rename [DEFAULT_ROLL] to the member's roll, keep the reciprocity timer for night shoots, and share the PWA offline at meets.

## FAQ

### Can I use the Analog Film Exposure Meter App template for a client project?
The Analog Film Exposure Meter App is a Pro template, so commercial and client use requires Pro. Pro also gives you the full published prompt and the demo source code, which is what you need to rebrand the meter as a client's own light-meter app. Free templates' prompts and every DESIGN.md are for personal, non-commercial use only.

### How does the exposure meter calculate the right shutter speed for my film?
The Analog Film Exposure Meter App couples ISO from 25 to 6400, aperture from f/1.4 to f/22 and shutter from 1/4000s to 30s around a live analog EV needle. It uses the standard EV100 exposure equation, and EV-Lock keeps exposure fixed while you spin aperture and the shutter steps automatically to match.

### Does the Analog Film Exposure Meter App handle long exposures and reciprocity failure?
Yes. The Analog Film Exposure Meter App includes a Schwarzschild reciprocity failure calculator that corrects long exposures for five generic film emulsions, plus a live long-exposure buzzer timer you can run while the shutter is open. You set the film stock in the app and the corrected time is applied to the reading.

### Can I log the frames I shoot and export them from the app?
The Analog Film Exposure Meter App has a 36-frame film roll log stored offline in localStorage, so entries survive a reload. Each roll has a title such as the default ROLL #12 · HARBOR FOG, and you can export the whole roll to CSV with one click for your own notes or a spreadsheet.

### What do I need to change first to make this light meter app my own?
Change the brand name, the default film stock and the default roll title in the template's content file, then rewrite the headlines and labels to match. The dial ranges, Sunny-16 presets, ND filter and exposure compensation options stay as described, so most of the work is naming and copy.

### How do I build an analog film exposure meter app template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add analog-film-exposure-meter-app, replace [BRAND], [DEFAULT_STOCK] and [DEFAULT_ROLL] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Analog Film Exposure Meter App template demo?
The LuxDial — Mechanical Film Exposure Meter PWA case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added.

### What tech stack and pages does the Analog Film Exposure Meter App template use?
Analog Film Exposure Meter App is a single-page website template tailored for utility and photography, built with Tailwind CSS, React and Vite and interactive dials and offline pwa. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Analog Film Exposure Meter App template free to use?
Analog Film Exposure Meter App is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Analog Film Exposure Meter App template work on mobile?
Yes. Every Analog Film Exposure Meter App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Analog Film Exposure Meter App on VibeFather](https://vibefather.ai/templates/analog-film-exposure-meter-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
