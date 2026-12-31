# 3D Botanical Glass Terrarium Sculptor <sup>PRO</sup>

> Interactive Three.js glass terrarium sculptor with layered soil, live mist optics, Web Audio, and PNG export.

<a href="https://vibefather.ai/templates/3d-botanical-glass-terrarium-sculptor?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/3d-botanical-glass-terrarium-sculptor/79e569d6-4e36-480f-9b3c-bb3323115190/webp.8949a4ef97.webp" width="100%" alt="3D Botanical Glass Terrarium Sculptor — Interactive 3D Glass Terrarium Sculptor built by Claude Opus 5.6 and GPT-6.3 Astra"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/3d-botanical-glass-terrarium-sculptor?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

3D Botanical Glass Terrarium Sculptor is a serene, tactile WebGL studio and closed-ecosystem microclimate simulator built with Three.js, React, and TypeScript. Crafted for interactive designers, botanical enthusiasts, creative developers, and studio showcases, it invites visitors to sculpt and care for a miniature living ecosystem inside architectural soldered-brass and faceted glass vessels resting on a warm-paper studio tabletop. Every visual element is procedurally modeled in code with zero external assets: switchable geodesic brass prism, arched botanical cloche, and beveled apothecary vessels glazed with custom Fresnel and interior condensation-droplet shaders; four clearly visible geological strata of river pebbles, activated charcoal, golden sphagnum moss, and contoured dark loam; and five procedural 3D flora and hardscape families including arching fern fronds, velvet moss mounds, gnarled driftwood branches, chiseled slate stones, and miniature parasol mushroom clusters. Visitors click directly on the soil bed to plant specimens, select and transform scale or rotation, toggle cutaway glass inspection, trigger billowing mist spritz bursts, and sweep sunlight hours from cool dawn mist to golden dusk while observing live humidity, dew point, and ecosystem balance readouts. Pure Web Audio API synthesis renders realistic pressurized glass mist sprays, soft earthen planting thuds, and gentle conservatory ambience without external audio files. An offline keepsake export engine frames the live WebGL view into a crisp 2x PNG botanical specimen print alongside JSON arrangement save and load. All atelier copy, vessel titles, biome presets, and species notes reside in one content file for rapid customization.

| | |
|---|---|
| Category | [Interactive Explainers & Slides](../../categories/explainers-slides.md) |
| Site type | [Visual Generator](../../types/visual-asset.md), [Interactive Explainer](../../types/explainer.md) |
| Style | [Warm Paper](../../styles/warm-paper.md), [Glass](../../styles/glass.md), [Tactile](../../styles/tactile.md) |
| Effects | 3D / WebGL, Tactile Sound, Micro-interactions |
| Stack | Vite 5 + React 18 + TS + Three.js + Tailwind CSS 3.4 + three + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/templates/3d-botanical-glass-terrarium-sculptor?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-botanical-glass-terrarium-sculptor?case=79e569d6-4e36-480f-9b3c-bb3323115190&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-botanical-glass-terrarium-sculptor/79e569d6-4e36-480f-9b3c-bb3323115190/shot_desktop.bf04787729.webp" width="100%" alt="3D Botanical Glass Terrarium Sculptor — Highland Moss &amp; Lichen Cloche, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Highland Moss &amp; Lichen Cloche</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/3d-botanical-glass-terrarium-sculptor?case=79e569d6-4e36-480f-9b3c-bb3323115190&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-botanical-glass-terrarium-sculptor?case=05598b17-1184-4068-b3b9-c3389409758f&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-botanical-glass-terrarium-sculptor/05598b17-1184-4068-b3b9-c3389409758f/shot_desktop.e34cd13143.webp" width="100%" alt="3D Botanical Glass Terrarium Sculptor — Verdant Vessel Fern Geodesic, built by GPT-6.3 Astra in Codex"></a><br>
<b>Verdant Vessel Fern Geodesic</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/templates/3d-botanical-glass-terrarium-sculptor?case=05598b17-1184-4068-b3b9-c3389409758f&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Botanical glasshouse name | Verdant Vessel |
| `[VESSEL_TITLE]` | Terrarium edition title | No. 04 Fern & Slate Geodesic |
| `[STUDIO_PLACE]` | Atelier workshop subtitle | Solstice Conservatory Atelier |
| `[CURATOR]` | Botanical sculptor name | Linnea Lindholm |
| `[BIOME_NOTE]` | Ecosystem microclimate note | Temperate Cloud-Forest Microclimate |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/3d-botanical-glass-terrarium-sculptor?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A botanical design atelier: set BRAND and CURATOR to your studio, swap BIOME_NOTE for your house microclimate, and use the 2x PNG keepsake as a client-facing specimen print.
- A plant shop or terrarium maker: set VESSEL_TITLE to your current kit edition and rewrite the species notes to describe the plants you actually sell.
- An interactive portfolio piece for a creative developer: keep the default vessels, rename STUDIO_PLACE to your practice, and let visitors save JSON arrangements to show the sculpting system.
- A museum or conservatory exhibit: set BRAND to the institution, change the biome presets to match your glasshouse zones, and frame the mist and solar sweep as a walkthrough.

## FAQ

### What can visitors actually do in the 3D terrarium sculptor?
Visitors click directly on the soil bed to plant specimens, then select them to change scale or rotation. They can switch between the geodesic brass prism, arched botanical cloche and beveled apothecary vessels, toggle a cutaway glass view, trigger mist spritz bursts, and sweep sunlight from cool dawn to golden dusk while watching humidity, dew point and ecosystem balance readouts update.

### Do I need external 3D models or image files to customize the terrarium?
No. The 3D Botanical Glass Terrarium Sculptor models every element procedurally in code, including the glass vessels, the four substrate layers and the fern fronds, moss mounds, driftwood, slate stones and mushroom clusters, with no external assets. All brand copy, vessel titles, biome presets and species notes live in one content file, so you can change wording and defaults without touching the 3D scene.

### How do I brand the terrarium studio for my own glasshouse or design atelier?
Set BRAND to your glasshouse or atelier name, VESSEL_TITLE to the edition title shown in the header and on the keepsake print, STUDIO_PLACE to your workshop line, CURATOR to the sculptor credited on the specimen plate, and BIOME_NOTE to your microclimate description. The template's copy is written for the default values, so rewrite headlines and labels to match your own.

### Can visitors save their arrangement and export a print of the terrarium?
Yes. The 3D Botanical Glass Terrarium Sculptor includes an offline keepsake export that frames the live WebGL view into a 2x PNG botanical specimen print, alongside JSON arrangement save and load so a visitor's planting can be stored and restored. The export runs in the browser with no backend or external service.

### Does the terrarium make sound, and does it respect reduced-motion settings?
The 3D Botanical Glass Terrarium Sculptor synthesizes its audio with the Web Audio API, producing pressurized glass mist sprays, soft earthen planting thuds and gentle conservatory ambience with no audio files. When a visitor prefers reduced motion, ambient frond sway, dust mote drift and camera transitions are dampened, while sculpting, misting, solar lighting and PNG export stay fully interactive.

### How do I build a 3D botanical glass terrarium sculptor website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add 3d-botanical-glass-terrarium-sculptor, replace [BRAND], [VESSEL_TITLE], [STUDIO_PLACE] and [CURATOR] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the 3D Botanical Glass Terrarium Sculptor website template demo?
The Highland Moss & Lichen Cloche case was built by Claude Opus 5.6 in Claude Code; the Verdant Vessel Fern Geodesic case was built by GPT-6.3 Astra in Codex. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the 3D Botanical Glass Terrarium Sculptor website template use?
3D Botanical Glass Terrarium Sculptor is a single-page website template tailored for fun & play and showcasing work, built with React, Tailwind CSS and Three.js and 3d / webgl, tactile sound and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the 3D Botanical Glass Terrarium Sculptor website template free to use?
3D Botanical Glass Terrarium Sculptor is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the 3D Botanical Glass Terrarium Sculptor website template work on mobile?
Yes. Every 3D Botanical Glass Terrarium Sculptor build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More Interactive Explainers & Slides](../../categories/explainers-slides.md) · [3D Botanical Glass Terrarium Sculptor on VibeFather](https://vibefather.ai/templates/3d-botanical-glass-terrarium-sculptor?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
