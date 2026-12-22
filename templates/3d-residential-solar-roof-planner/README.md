# 3D Residential Solar Roof Planner <sup>PRO</sup>

> Three.js 3D roof solar array and home battery planner with click-to-pack panels, 12-month live sun-path shadows, kWh yield and 25-year ROI.

<a href="https://vibefather.ai/templates/3d-residential-solar-roof-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/3d-residential-solar-roof-planner/f5257ac3-37f3-4b28-8ed6-9619fafa623d/webp.1a53494f86.webp" width="100%" alt="3D Residential Solar Roof Planner — 3D Solar Array, Sun-Path &amp; 25Y ROI Planner built by GPT-6.3 Astra"></a>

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

- A regional solar installer: set BRAND and CURRENCY to your market, load your own SITE_LABEL address, and use the aerial proposal PNG as the quote attachment.
- A home battery reseller: keep the roof array fixed and push the 13.5, 27 and 40.5 kWh battery options, with backup hours and self-consumption as the lead message.
- A clean-tech startup founder: set LATITUDE_ZONE to your first target climate and swap the four roof topologies for the housing styles your customers actually own.
- A real estate developer: preset the Twin-Wing Courtyard House, show the 25-year cashflow curve, and print the proposal PDF for buyer meetings.

## FAQ

### How do I change the roof pitch, orientation and shade trees on the solar roof planner?
The 3D Residential Solar Roof Planner template exposes roof pitch from 15° to 45°, a compass azimuth from 0° to 360° that rotates the house against a North/East/South/West ring, and obstruction toggles for a chimney, skylights and a shade oak tree. Adjust these in the roof control rail and the sun-path shadows, irradiance heatmap and kWh yield recalculate live, so you can show a homeowner how a different roof angle or a trimmed tree changes output.

### Can I click individual solar panels on and off, or pack the whole roof automatically?
Yes. The 3D Residential Solar Roof Planner template lets you click any roof slot to add or remove a single 440W all-black monocrystalline panel, or use Auto-Pack Max Array and Optimize Unshaded Only to fill the roof in one action. A solar irradiance heatmap overlay tints roof planes and panels by cosine incidence and tree shade factor, so customers see which slots are worth keeping before you lock the array.

### How does the 25-year ROI and payback calculation work in this solar template?
The 3D Residential Solar Roof Planner template drives a finance engine from the household monthly utility bill, electricity tariff, utility inflation and battery bank size. It outputs system size in kW, annual generation in kWh, energy offset percent, estimated payback year and 25-year net savings, with 0.5 percent per year panel degradation and a cash versus solar loan toggle. Two SVG charts plot monthly solar yield against household load and the 25-year cumulative cashflow and break-even curve.

### What do the 12-month sun-path and season controls actually show?
The 3D Residential Solar Roof Planner template scrubs solar hour from 06:00 to 19:30 and season from Winter Solstice through Equinox to Summer Solstice, or any month from 1 to 12. A glowing 3D sun orb travels a translucent sky-dome arc while real directional shadows from the chimney and shade tree sweep across the array. This lets a homeowner see winter shading losses and summer peaks on the same roof without leaving the page.

### Can I export a solar proposal and share the project with a client?
The 3D Residential Solar Roof Planner template exports offline, with no server involved. You get a 2x aerial annotated proposal PNG with kW, payback and 25-year savings in the footer, a 2D roof layout SVG, a JSON project save and load file, and a printable homeowner solar and battery proposal through the browser print styles. That covers a sales visit, a follow-up email and an internal handover from one project file.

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
