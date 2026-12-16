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

- A large-format landscape shooter: set DEFAULT_STOCK to your sheet film, keep the reciprocity calculator, and tune the exponent for your long night exposures.
- A photography workshop: set BRAND to the course name, use the Sunny-16 presets as teaching scenes, and export the 36-frame roll log as student homework.
- A camera club tool: set DEFAULT_ROLL to the club's outing title and let members log aperture, shutter and ISO for each of the 36 frames.
- A street photographer's pocket meter: set BRAND to your handle, default to a fast black-and-white stock, and rely on the EV needle and dial coupling at night.

## FAQ

### How does the Analog Film Exposure Meter App calculate exposure for a film camera?
The Analog Film Exposure Meter App couples ISO from 25 to 6400, aperture from f/1.4 to f/22 and shutter speed from 1/4000s to 30s around a live analog EV needle. It uses the standard exposure formula EV100 = log2(N^2 / t) - log2(ISO / 100), so when you turn one dial the others shift to hold the same exposure. You set the scene light with one of the ten Sunny-16 presets, from Snow EV16 down to Candlelight EV4, then read the needle.

### Can the Analog Film Exposure Meter App correct long exposures for reciprocity failure?
Yes. The Analog Film Exposure Meter App includes a Schwarzschild reciprocity failure calculator that corrects the metered shutter time with t_corr = t^p, using an exponent between 1.26 and 1.34 depending on the selected film stock. Five generic emulsions are available. Once the corrected time is set, a live long-exposure buzzer timer counts it down, which matters for night and landscape work where metered times run into minutes.

### Does the Analog Film Exposure Meter App keep working without a signal?
The Analog Film Exposure Meter App is built as an offline PWA with no backend and no external APIs, so it runs from the installed app without a connection. The 36-frame film roll log is stored in the browser's localStorage, so your frames survive a reload or a closed tab. You can export the whole roll as a CSV file with one click when you want it in a spreadsheet.

### What should I change first in the Analog Film Exposure Meter App template?
Start with the three content variables: set BRAND to your meter's name, DEFAULT_STOCK to the film you shoot most, and DEFAULT_ROLL to the roll title you want shown on first open. The copy is written for the defaults LuxDial, Panchromatic 400 (B&W) and ROLL #12 · HARBOR FOG, so rewrite every headline and label to match your values before you touch layout, colors or type.

### Can I use the Analog Film Exposure Meter App for a client project or a paid photography tool?
Commercial and client use of the Analog Film Exposure Meter App needs a Pro membership, since the template is Pro and its full prompt plus demo source code come with Pro. Free templates' prompts and every DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. Pro templates like this one show the brief, stack and variables publicly and the full prompt to Pro members.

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
