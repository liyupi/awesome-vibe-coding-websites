# Minimalist Spatial Smart Home App <sup>PRO</sup>

> Swiss industrial smart-home mobile app with rotatable 3D apartment floorplan, damped rotary thermostat, Kelvin dial & scene presets.

<a href="https://vibefather.ai/templates/minimalist-spatial-smart-home-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/minimalist-spatial-smart-home-app/0e565ae2-787f-4bf3-ab57-b6a23c8f7b9f/webp.3ec008f735.webp" width="100%" alt="Minimalist Spatial Smart Home App — Swiss 3D Spatial Smart Home Mobile App built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/minimalist-spatial-smart-home-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Control an entire architectural residence through a Swiss industrial minimalist mobile app featuring an embedded rotatable Three.js 3D apartment floorplan. Tap rooms directly in 3D to illuminate walls with adjustable circadian Kelvin warmth, toggle Thermal Heatmap mode, spin the precision damped rotary thermostat dial with tactile Web Audio ticks, monitor real-time solar and home energy flow, and trigger one-tap living scenes from Morning Crisp to Warm Cinema.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Mobile App](../../types/mobile-app.md), [Dashboard](../../types/dashboard.md) |
| Style | [Minimal](../../styles/minimal.md), [Editorial](../../styles/editorial.md) |
| Effects | 3D / WebGL, Micro-interactions, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + three + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Cursor |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/minimalist-spatial-smart-home-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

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

- A smart thermostat startup: set the brand to your product, swap the default residence and temperature for a demo apartment, and link the Energy tab to your hardware story.
- A property developer selling lofts: rename the residence to a real unit, relabel the five rooms to match the floorplan, and use the scene presets as a tour of the home.
- A mobile UI designer's portfolio: keep the Swiss palette, replace the resident name with your own, and add a case study panel beside the phone showcase.
- An IoT founder pitching investors: set the brand and residence, then show the 3D floorplan and solar flow as the live product walkthrough during the demo.

## FAQ

### Can I use the Minimalist Spatial Smart Home App template for a client's smart-home hardware launch?
Yes, but commercial and client work needs Pro. The Minimalist Spatial Smart Home App is a Pro template, so the full prompt and the demo source code come with Pro membership, and you can adapt the app for a client's product launch. Free templates on VibeFather are limited to personal, non-commercial use, and every DESIGN.md is free to read.

### What can I change in the Minimalist Spatial Smart Home App template without touching the layout?
The Minimalist Spatial Smart Home App exposes four variables: the app brand, the residence name, the resident greeting name and the initial target temperature in Celsius. Set them to your company, the apartment you are showcasing and your default setpoint. The prompt asks you to rewrite the headlines and labels to match, keeping the same length and tone.

### How does the rotatable 3D apartment floorplan work in the Minimalist Spatial Smart Home App?
The Spaces tab embeds a rotatable Three.js model of a five-room apartment: Living Loft, Work Studio, Bedroom, Kitchen and Terrace. Tap a room to toggle its warm point light and brightness, or switch on Thermal View to color rooms by temperature. A Canvas2D fallback is included, and the demo was built by Claude Opus 5.6 in Cursor.

### What are the rotary thermostat dial and Kelvin wheel in the Minimalist Spatial Smart Home App?
The Climate tab has a damped rotary thermostat dial you drag with the pointer, showing a live Celsius readout plus humidity and air quality. Next to it, the circadian Kelvin wheel runs from 2200K to 6500K. Web Audio supplies the rotary detent ticks and relay clicks, so the controls feel mechanical rather than flat.

### What do the scene presets change in the Minimalist Spatial Smart Home App?
The Scenes tab has four one-tap automations: Morning Crisp, Focus Studio, Warm Cinema and Away Eco. Each one at once updates the 3D floorplan lights, the target temperature and the Kelvin setting, so you can show a whole residence shifting in a single tap. The Energy tab adds a live solar, battery and home flow schematic with hourly consumption bars.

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

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Minimalist Spatial Smart Home App on VibeFather](https://vibefather.ai/templates/minimalist-spatial-smart-home-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
