# Minimalist Spatial Smart Home App <sup>PRO</sup>

> Swiss industrial smart-home mobile app with rotatable 3D apartment floorplan, damped rotary thermostat, Kelvin dial & scene presets.

<a href="https://vibefather.ai/templates/minimalist-spatial-smart-home-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/minimalist-spatial-smart-home-app/0e565ae2-787f-4bf3-ab57-b6a23c8f7b9f/webp.3ec008f735.webp" width="100%" alt="Minimalist Spatial Smart Home App — Swiss 3D Spatial Smart Home Mobile App built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/minimalist-spatial-smart-home-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Control an entire architectural residence through a Swiss industrial minimalist mobile app featuring an embedded rotatable Three.js 3D apartment floorplan. Tap rooms directly in 3D to illuminate walls with adjustable circadian Kelvin warmth, toggle Thermal Heatmap mode, spin the precision damped rotary thermostat dial with tactile Web Audio ticks, monitor real-time solar and home energy flow, and trigger one-tap living scenes from Morning Crisp to Warm Cinema.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../categories/saas-ai-apps.md) |
| Site type | [Mobile App](../../types/mobile-app.md), [Dashboard](../../types/dashboard.md) |
| Style | [Minimal](../../styles/minimal.md), [Editorial](../../styles/editorial.md) |
| Effects | 3D / WebGL, Micro-interactions, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + three + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Cursor |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/templates/minimalist-spatial-smart-home-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/minimalist-spatial-smart-home-app?case=0e565ae2-787f-4bf3-ab57-b6a23c8f7b9f&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/minimalist-spatial-smart-home-app/0e565ae2-787f-4bf3-ab57-b6a23c8f7b9f/shot_desktop.f83dbe0c89.webp" width="100%" alt="Minimalist Spatial Smart Home App — Klang Home — Spatial Residence Controller, built by Claude Opus 5.6 in Cursor"></a><br>
<b>Klang Home — Spatial Residence Controller</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Cursor · <a href="https://vibefather.ai/templates/minimalist-spatial-smart-home-app?case=0e565ae2-787f-4bf3-ab57-b6a23c8f7b9f&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[APP_BRAND]` | Smart home app brand | Klang Home |
| `[HOME_NAME]` | Residence title | Zurich Loft 04 |
| `[RESIDENT_NAME]` | Resident greeting name | Lukas |
| `[TARGET_TEMP]` | Initial target temperature | 21.0 |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/minimalist-spatial-smart-home-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- For a smart thermostat hardware startup: set APP_BRAND to your device name and rewrite the Climate tab copy around your own setpoint range and airflow modes.
- For an interior design studio pitching connected homes: set HOME_NAME to the project address and swap the five room names for the rooms in that residence.
- For an IoT founder raising a seed round: keep the Energy tab's solar-to-battery-to-home flow and edit the hourly bars to match your pilot installation's numbers.
- For a product designer building a portfolio piece: set RESIDENT_NAME to yourself and change the safety-orange dial accent to your own brand color.

## FAQ

### How does the 3D apartment floorplan work in the Minimalist Spatial Smart Home App?
The Spaces tab embeds a rotatable Three.js model of a five-room apartment: Living Loft, Work Studio, Bedroom, Kitchen and Terrace. Tapping a room picks it in 3D, toggles its warm point light and brightness slider, and a Thermal View mode recolors each room by temperature. A Canvas2D fallback covers devices without WebGL, so the floorplan still responds to taps.

### What does the rotary thermostat dial and Kelvin wheel actually control?
The Climate tab centers on a damped rotary thermostat dial you spin by dragging the pointer, with a live Celsius readout, humidity and air quality. Beside it, a circadian Kelvin wheel runs from 2200K to 6500K. Both write to the same room state the 3D floorplan reads, so a dial change shows up as warmer or cooler light in the apartment.

### Can I use the Minimalist Spatial Smart Home App template for a client smart-home product?
Commercial and client work needs VibeFather Pro. The Minimalist Spatial Smart Home App is a Pro template: the brief, stack and variables are public, the full prompt is available to Pro members, and demo source code comes with Pro. Free templates' prompts and every DESIGN.md are licensed for personal, non-commercial use only.

### How do I rebrand the smart home app for my own product and residence?
Four variables drive the copy: APP_BRAND sets the app name, HOME_NAME the residence shown in the header, RESIDENT_NAME the greeting, and TARGET_TEMP the starting setpoint on the rotary dial. The prompt asks you to rewrite every headline, label and paragraph for your values and keep all copy in one content file so it can be swapped later.

### What are the scene presets and the Web Audio clicks in this template?
The Scenes tab holds four one-tap whole-home automations: Morning Crisp, Focus Studio, Warm Cinema and Away Eco. Each preset changes the 3D floorplan lights, the temperature setpoint and the Kelvin warmth at once. Web Audio supplies rotary detent ticks as you turn the thermostat dial and mechanical relay clicks when you toggle a room light.

### How do I build a minimalist spatial smart home app template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add minimalist-spatial-smart-home-app, replace [APP_BRAND], [HOME_NAME], [RESIDENT_NAME] and [TARGET_TEMP] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Minimalist Spatial Smart Home App template demo?
The Klang Home — Spatial Residence Controller case was built by Claude Opus 5.6 in Cursor. Each build used the published prompt with nothing added.

### What tech stack and pages does the Minimalist Spatial Smart Home App template use?
Minimalist Spatial Smart Home App is a single-page website template tailored for product launches and productivity, built with React, Three.js and Tailwind CSS and 3d / webgl, micro-interactions and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Minimalist Spatial Smart Home App template free to use?
Minimalist Spatial Smart Home App is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Minimalist Spatial Smart Home App template work on mobile?
Yes. Every Minimalist Spatial Smart Home App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More SaaS, AI & App Sites](../../categories/saas-ai-apps.md) · [Minimalist Spatial Smart Home App on VibeFather](https://vibefather.ai/templates/minimalist-spatial-smart-home-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
