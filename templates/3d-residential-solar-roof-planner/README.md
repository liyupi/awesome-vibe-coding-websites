# 3D Residential Solar Roof Planner <sup>PRO</sup>

> Three.js 3D roof solar array and home battery planner with click-to-pack panels, 12-month live sun-path shadows, kWh yield and 25-year ROI.

<a href="https://vibefather.ai/templates/3d-residential-solar-roof-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/3d-residential-solar-roof-planner/f5257ac3-37f3-4b28-8ed6-9619fafa623d/webp.0e6a264a8d.webp" width="100%" alt="3D Residential Solar Roof Planner — 3D Solar Array, Sun-Path &amp; 25Y ROI Planner built by GPT-6.3 Astra"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/3d-residential-solar-roof-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A clean-tech 3D residential solar array and home energy storage planner pairing a sunlit Three.js architectural roof model with real solar-angle physics and 25-year homeowner financial modeling. Preloaded with four architectural roof geometries, designers tune roof pitch, compass orientation, skylights, and nearby shade trees, auto-pack or click-toggle individual 440W monocrystalline roof panels, scrub time of day and month of year to visualize live tree and chimney shadows along a 3D celestial sun arc, size home battery storage for self-consumption and backup hours, inspect live monthly kWh generation and 25-year cumulative payback curves, and export 2x aerial renders and printable homeowner proposals offline.

| | |
|---|---|
| Category | [Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) |
| Site type | [Dashboard](../../types/dashboard.md), [Interactive Explainer](../../types/explainer.md) |
| Style | [Editorial](../../styles/editorial.md), [Swiss](../../styles/swiss.md), [Minimal](../../styles/minimal.md) |
| Effects | 3D / WebGL, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + three + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/3d-residential-solar-roof-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-residential-solar-roof-planner?case=f5257ac3-37f3-4b28-8ed6-9619fafa623d&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-residential-solar-roof-planner/f5257ac3-37f3-4b28-8ed6-9619fafa623d/shot_desktop.f23bd87e51.webp" width="100%" alt="3D Residential Solar Roof Planner — SolGrid Home — 12.3 kW Courtyard + 27 kWh, built by GPT-6.3 Astra in Codex"></a><br>
<b>SolGrid Home — 12.3 kW Courtyard + 27 kWh</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/templates/3d-residential-solar-roof-planner?case=f5257ac3-37f3-4b28-8ed6-9619fafa623d&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Solar platform name | HelioRoof |
| `[SITE_LABEL]` | Default residence title | Hillcrest Modern Gable |
| `[LATITUDE_ZONE]` | Solar climate latitude badge | 37.8° N · Temperate Sun |
| `[CURRENCY]` | ROI currency code | USD |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/3d-residential-solar-roof-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A residential solar installer: set BRAND to your company name, CURRENCY to your market and LATITUDE_ZONE to your service area, then hand the exported proposal PDF to homeowners.
- A clean-tech startup founder: rename SITE_LABEL to your flagship demo home, adjust the battery sizes and tariff defaults, and use the planner as a lead-capture landing page.
- A home-energy architect or developer: load your own roof geometry presets, tune roof pitch and azimuth, and export the 2D roof array SVG for installation planning.
- An eco-consultancy or real estate agent: set BRAND and CURRENCY for your region, keep the 25-year savings chart, and attach the aerial PNG render to client proposals.

## FAQ

### Can I use the 3D Residential Solar Roof Planner for client proposals and commercial solar sales?
Commercial and client use of the 3D Residential Solar Roof Planner requires Pro. The template's brief, stack and variables are public, while the full prompt and the source code of the demo come with Pro membership. Free templates on VibeFather are licensed CC BY-NC 4.0 for personal, non-commercial use, and every DESIGN.md is free.

### How does the solar planner calculate kWh yield and 25-year payback?
The 3D Residential Solar Roof Planner runs a solar model that combines your latitude zone, roof pitch, compass azimuth and panel count into monthly kWh generation, then applies a finance engine using your monthly utility bill, electricity tariff, utility inflation and battery size. It shows system size, annual generation, energy offset, payback year and 25-year net savings, including panel degradation over time.

### What do the BRAND, SITE_LABEL, LATITUDE_ZONE and CURRENCY variables change in this template?
BRAND sets the solar platform name shown throughout the planner, SITE_LABEL names the default residence loaded on screen, LATITUDE_ZONE sets the climate latitude badge that drives the sun-path physics, and CURRENCY sets the currency code for the 25-year financial model. Changing LATITUDE_ZONE also shifts the sun angle used for shadows and yield estimates.

### Can I export a solar proposal as a PNG, SVG or printable PDF from the planner?
The 3D Residential Solar Roof Planner exports a 2x aerial annotated proposal PNG with a title and savings footer, a 2D roof array layout as SVG, a JSON project file you can save and reload, and a printable homeowner proposal using print styles. All exports run offline in the browser with no backend or external APIs.

### How do the click-to-pack panels, auto-pack and irradiance heatmap work in the 3D roof model?
You click any roof slot on the 3D model to add or remove individual 440W monocrystalline panels, or use Auto-Pack Max Array and Optimize Unshaded Only to fill the roof automatically. The irradiance heatmap tints roof planes and panels by sun angle and tree shade, and you can scrub solar hour and season to watch shadows move across the array.

### How do I build a 3D residential solar roof planner website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add 3d-residential-solar-roof-planner, replace [BRAND], [SITE_LABEL], [LATITUDE_ZONE] and [CURRENCY] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the 3D Residential Solar Roof Planner website template demo?
The SolGrid Home — 12.3 kW Courtyard + 27 kWh case was built by GPT-6.3 Astra in Codex. Each build used the published prompt with nothing added.

### What tech stack and pages does the 3D Residential Solar Roof Planner website template use?
3D Residential Solar Roof Planner is a single-page website template tailored for lead generation and selling online, built with React, Tailwind CSS and Three.js and 3d / webgl and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the 3D Residential Solar Roof Planner website template free to use?
3D Residential Solar Roof Planner is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the 3D Residential Solar Roof Planner website template work on mobile?
Yes. Every 3D Residential Solar Roof Planner build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) · [3D Residential Solar Roof Planner on VibeFather](https://vibefather.ai/templates/3d-residential-solar-roof-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
