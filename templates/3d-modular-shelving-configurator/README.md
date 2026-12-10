# 3D Modular Shelving Configurator <sup>PRO</sup>

> Parametric 3D shelving configurator with live dimension sliders, clickable cabinet doors and drawers, PBR finishes and spec export.

<a href="https://vibefather.ai/templates/3d-modular-shelving-configurator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/3d-modular-shelving-configurator/68c819dc-b4dc-481e-988e-f5e95b59d6ee/webp.3ff6d318cd.webp" width="100%" alt="3D Modular Shelving Configurator — Parametric 3D Furniture &amp; Cabinet Customizer built by Claude Fable 5.2"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/3d-modular-shelving-configurator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A warm Nordic architectural Three.js parametric modular shelving and credenza configurator built for DTC furniture brands, interior studios, and custom cabinetry makers. Drag real-time sliders for width (120-360cm), height (90-240cm), depth (30-48cm), column count, and shelf rhythm presets, click any individual shelf bay directly in 3D to toggle between open shelving, sliding cabinet doors, or twin drawers with animated opening preview, swap procedural PBR wood grain and powder-coated finishes, overlay live millimeter engineering dimensions and decor props, inspect structural load and instant itemized pricing, and export crisp 3D PNG snapshots plus a printable 2D millimeter fabrication spec sheet offline.

| | |
|---|---|
| Category | [E-commerce & Product Pages](../../README.md#e-commerce--product-pages) |
| Site type | [E-commerce](../../types/ecommerce.md), [Visual Generator](../../types/visual-asset.md) |
| Style | [Luxury](../../styles/luxury.md), [Minimal](../../styles/minimal.md) |
| Effects | Tactile Sound, 3D / WebGL, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + three + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Fable 5.2](../../models/claude-fable-5-2.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/3d-modular-shelving-configurator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-modular-shelving-configurator?case=68c819dc-b4dc-481e-988e-f5e95b59d6ee&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-modular-shelving-configurator/68c819dc-b4dc-481e-988e-f5e95b59d6ee/shot_desktop.91af8a2571.webp" width="100%" alt="3D Modular Shelving Configurator — Nordframe — System 01 Studio Wall, built by Claude Fable 5.2 in Claude Code"></a><br>
<b>Nordframe — System 01 Studio Wall</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Fable 5.2 in Claude Code · <a href="https://vibefather.ai/templates/3d-modular-shelving-configurator?case=68c819dc-b4dc-481e-988e-f5e95b59d6ee&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Furniture studio brand | Nordframe |
| `[SYSTEM_NAME]` | Modular shelving line name | System 01 Wall |
| `[LEAD_TIME]` | Production lead-time copy | Ships in 12 business days |
| `[CITY]` | Design studio city | Copenhagen |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/3d-modular-shelving-configurator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A custom cabinetry workshop: set [BRAND] to your atelier, [CITY] to your workshop town, and replace the five finishes with your real wood and lacquer samples.
- A DTC furniture brand selling one shelving line: set [SYSTEM_NAME] to your collection, tune the unit-pricing formulas in the content file, and keep [LEAD_TIME] accurate.
- An interior design studio pitching built-ins: set [BRAND] to the studio, use the spec sheet export as a client-ready drawing, and swap decor props for your project styles.
- A vinyl or record shop building a listening-room wall: choose the Vinyl Archive rhythm preset, set column count to your wall width, and label bays for LP storage.

## FAQ

### How do I customize the shelving dimensions in the 3D Modular Shelving Configurator?
The 3D Modular Shelving Configurator exposes live sliders for width (120–360 cm), height (90–240 cm), depth (30–48 cm), column count (3–6), and shelf rhythm presets such as Architectural Grid, Vinyl Archive, Asymmetric Gallery, and Low Credenza. Drag any slider and the Three.js model rebuilds in real time. To change the default ranges, edit the values in the content file the prompt asks you to keep.

### Can I let customers choose between open shelves, cabinet doors, and drawers in the 3D configurator?
Yes. In the 3D Modular Shelving Configurator, click any individual shelf bay in the 3D scene to cycle it between Open Bay, Cabinet Door, and Twin Drawers. An 'Animate Doors/Drawers' toggle plays an opening preview so buyers can see how each bay behaves. The prompt keeps these bay states in the content file, so you can change labels or default states without touching the 3D scene code.

### What finishes and materials can buyers preview in the 3D Modular Shelving Configurator?
The 3D Modular Shelving Configurator includes five procedural PBR finishes: Nordic Birch Plywood with visible ply-edge laminations, Smoked Walnut, Matte Terracotta Clay, Forest Sage Powder-Coat, and Brushed Warm Aluminum. Buyers switch between them in the configurator and the shelving updates immediately. The finish definitions live in the content file, so a furniture brand can rename them or adjust their colors to match a real material palette.

### How does the 3D Modular Shelving Configurator export a spec sheet or PNG snapshot?
The 3D Modular Shelving Configurator offers two offline exports: a high-DPI 3D studio PNG snapshot of the configured shelving, and a printable 2D millimeter fabrication spec sheet rendered with Canvas 2D. Both run in the browser with no backend. The spec sheet includes the studio city credit and the system name, so a cabinetry maker can hand it to a workshop or attach it to a customer quote.

### Can I use the 3D Modular Shelving Configurator for a client's furniture brand?
The 3D Modular Shelving Configurator is a Pro template on VibeFather. Pro templates show the brief, stack, and variables publicly, and the full prompt plus source code of the demos come with Pro membership. Commercial and client use requires Pro. Free templates' prompts and every DESIGN.md are licensed for personal, non-commercial use only. Every site built from the template is in English.

### How do I build a 3D modular shelving configurator website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add 3d-modular-shelving-configurator, replace [BRAND], [SYSTEM_NAME], [LEAD_TIME] and [CITY] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the 3D Modular Shelving Configurator website template demo?
The Nordframe — System 01 Studio Wall case was built by Claude Fable 5.2 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the 3D Modular Shelving Configurator website template use?
3D Modular Shelving Configurator is a single-page website template tailored for lead generation and selling online, built with Three.js, Tailwind CSS and React and tactile sound, 3d / webgl and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the 3D Modular Shelving Configurator website template free to use?
3D Modular Shelving Configurator is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the 3D Modular Shelving Configurator website template work on mobile?
Yes. Every 3D Modular Shelving Configurator build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More E-commerce & Product Pages](../../README.md#e-commerce--product-pages) · [3D Modular Shelving Configurator on VibeFather](https://vibefather.ai/templates/3d-modular-shelving-configurator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
