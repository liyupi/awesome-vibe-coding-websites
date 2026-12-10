# 3D Cathedral Light Tour

> Walk through a procedural Gothic nave and reshape its colored daylight, one architectural stop at a time.

<a href="https://vibefather.ai/templates/3d-cathedral-light-tour?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/3d-cathedral-light-tour/a8823f9c-6399-48c1-89ab-f800529f6b71/webp.1a548464ee.webp" width="100%" alt="3D Cathedral Light Tour — Interactive 3D Gothic Cathedral Light Tour built by Gemini 4 Neon, Kimi K3.1 Pro and DeepSeek V4.1 Flash"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/3d-cathedral-light-tour?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

3D Cathedral Light Tour is an interactive architecture explainer set inside a procedural Three.js interior. The default case follows Alderquay Cathedral, a fictional Gothic building created for the Vault & Light Atlas. It suits architecture educators, students, museum teams, and designers who want to explain how structure and daylight work together without a video, downloaded model, or remote service.

The opening view places visitors at eye level inside a six-bay nave. A deterministic scroll route moves through clustered columns, pointed arches, ribbed vaults, clerestory windows, and the apse while captions explain the purpose of each element. A time-of-day slider changes the sun angle, ambient light, stained-glass glow, and colored projections on the stone floor. Visitors can pause at any stop, look around with constrained first-person controls, or choose a light preset from a diagram.

Below the tour, a code-drawn architectural section connects window height and sun angle to the moving floor projection. Six field-note rows repeat the information in accessible HTML and provide links back to the camera position. Newsreader headings, Inter body copy, warm limestone, deep umber shadows, and restrained jewel tones create a quiet editorial frame rather than a game interface.

Every column, arch, vault rib, glass panel, and light shape is generated in code. There are no photographs, AI-generated images, downloaded models, HDRIs, or texture maps. The template uses Vite, TypeScript, Three.js, and vanilla CSS, with local Fontsource fonts and Lucide interface icons. Five variables control the atlas name, building, architectural style, audience, and primary action; all resolved copy and stop data live in one content file. An alternate Modernist cathedral case demonstrates different geometry and explanations. The static build includes mobile controls, reduced-motion behavior, and an SVG fallback when WebGL is unavailable.

| | |
|---|---|
| Category | [Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) |
| Site type | [Interactive Explainer](../../types/explainer.md) |
| Style | [Editorial](../../styles/editorial.md), [Dark](../../styles/dark.md) |
| Effects | Scroll Animation, 3D / WebGL, Micro-interactions |
| Stack | Vite 6 + TypeScript + Vanilla CSS + three + lucide |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/kimi.svg"><img src="https://vibefather.ai/icons/tools/kimi.svg" width="13" height="13" alt=""></picture> [Kimi K3.1 Pro](../../models/kimi-k3-1-pro.md) in Kimi Code, <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="13" height="13" alt=""> [DeepSeek V4.1 Flash](../../models/deepseek-v4-1-flash.md) in DeepSeek Harness |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-cathedral-light-tour?case=a8823f9c-6399-48c1-89ab-f800529f6b71&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-cathedral-light-tour/a8823f9c-6399-48c1-89ab-f800529f6b71/shot_desktop.66d386f076.webp" width="100%" alt="3D Cathedral Light Tour — Gemini 4 Neon, built by Gemini 4 Neon in Antigravity"></a><br>
<b>Gemini 4 Neon</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/3d-cathedral-light-tour?case=a8823f9c-6399-48c1-89ab-f800529f6b71&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-cathedral-light-tour?case=d1b59aae-d0ff-48cc-b4d6-e62e57d5e7e5&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-cathedral-light-tour/d1b59aae-d0ff-48cc-b4d6-e62e57d5e7e5/shot_desktop.222ec0b0b4.webp" width="100%" alt="3D Cathedral Light Tour — Gothic cathedral light, built by Kimi K3.1 Pro in Kimi Code"></a><br>
<b>Gothic cathedral light</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/kimi.svg"><img src="https://vibefather.ai/icons/tools/kimi.svg" width="12" height="12" alt=""></picture>&nbsp;Kimi K3.1 Pro in Kimi Code · <a href="https://vibefather.ai/templates/3d-cathedral-light-tour?case=d1b59aae-d0ff-48cc-b4d6-e62e57d5e7e5&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-cathedral-light-tour?case=841731bf-c0a3-4abc-8ff8-c9731a48ffe1&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-cathedral-light-tour/841731bf-c0a3-4abc-8ff8-c9731a48ffe1/shot_desktop.007ede3f1e.webp" width="100%" alt="3D Cathedral Light Tour — Modernist cathedral light, built by DeepSeek V4.1 Flash in DeepSeek Harness"></a><br>
<b>Modernist cathedral light</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="12" height="12" alt="">&nbsp;DeepSeek V4.1 Flash in DeepSeek Harness · <a href="https://vibefather.ai/templates/3d-cathedral-light-tour?case=841731bf-c0a3-4abc-8ff8-c9731a48ffe1&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Atlas or exhibit name | Vault & Light Atlas |
| `[BUILDING_NAME]` | Fictional building | Alderquay Cathedral |
| `[ARCHITECTURE]` | Architectural style | Gothic |
| `[AUDIENCE]` | Audience | architecture students |
| `[PRIMARY_CTA]` | Primary action | Begin the light tour |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add 3d-cathedral-light-tour` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A university architecture course: set BRAND to your department, BUILDING_NAME to a teaching case, and rewrite the six stops as vocabulary lessons for first-year students.
- A museum exhibit page: point AUDIENCE at general visitors, keep the light presets, and link PRIMARY_CTA to your gallery's architecture display.
- A lighting design studio: set ARCHITECTURE to your own reference interior and use the floor-projection diagram to explain how window height shapes daylight.
- A heritage trust or preservation group: use BUILDING_NAME for a study model, keep field notes as glossary entries, and set PRIMARY_CTA to your open-day signup.

## FAQ

### What can visitors actually do inside the 3D Cathedral Light Tour?
Visitors start at a threshold view, then move through six scroll-linked stops inside a procedural Gothic nave: clustered columns, pointed arches, ribbed vaults, clerestory windows and the apse, each with a short caption. A time-of-day slider moves the sun and changes stained-glass glow and colored floor projections. Visitors can pause at any stop, look around with first-person controls, or jump to a stop from the field notes.

### How does the time-of-day slider change the light in the cathedral?
The time-of-day slider runs from early morning to evening in fifteen-minute steps and drives one shared light model. It moves the sun's elevation and azimuth, changes sun and ambient intensity, brightens the stained glass, and lengthens or shortens the colored floor projections, which stretch up to 32 meters when the sun is low. Warm dawn and dusk tones stay in place while noon stays bright rather than blue.

### Is there a free 3D architecture explainer template I can build with AI?
The 3D Cathedral Light Tour is a free template on VibeFather. Its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0, so you can build and study it yourself. Commercial or client work needs Pro, which also unlocks the full prompt and the source code of the demos. The template is a single page built with Vite, TypeScript, Three.js and vanilla CSS.

### Can I change the cathedral to a different building or architectural style?
Yes. Five variables control the result: BRAND, BUILDING_NAME, ARCHITECTURE, AUDIENCE and PRIMARY_CTA. Change ARCHITECTURE and BUILDING_NAME and the AI agent redesigns the procedural geometry, materials, glass patterns, dimensions and all six stop explanations to match. The live demos include a Modernist cathedral case alongside the default Gothic one, so you can see how far the structure shifts. The tour, lighting controls and field notes stay in place.

### What happens if a visitor's browser doesn't support WebGL?
The 3D Cathedral Light Tour ships an inline SVG illustration of the nave as a fallback when WebGL is unavailable. The current stop stays highlighted, and the simplified floor projection still responds to the same time-of-day input. Captions, field notes, light presets and navigation all keep working without the canvas. Visitors never see a blank scene or a browser alert. Reduced-motion preferences and mobile controls are also handled.

### How do I build a 3D cathedral light tour website template with AI?
Copy the prompt from this page or run npx vibefather add 3d-cathedral-light-tour, replace [BRAND], [BUILDING_NAME], [ARCHITECTURE] and [AUDIENCE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the 3D Cathedral Light Tour website template demo?
The Gemini 4 Neon case was built by Gemini 4 Neon in Antigravity; the Gothic cathedral light case was built by Kimi K3.1 Pro in Kimi Code; the Modernist cathedral light case was built by DeepSeek V4.1 Flash in DeepSeek Harness. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the 3D Cathedral Light Tour website template use?
3D Cathedral Light Tour is a single-page website template tailored for teaching & explaining and fun & play, built with Three.js and scroll animation, 3d / webgl and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the 3D Cathedral Light Tour website template for a client or a business?
The 3D Cathedral Light Tour website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the 3D Cathedral Light Tour website template work on mobile?
Yes. Every 3D Cathedral Light Tour build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

## Credits

- Inspired by [3D Cathedral Light Tour](https://www.kimi.com/showcases/3dmake)
- Everything in the demos — code, copy and imagery — was generated for VibeFather; nothing was copied from the source of inspiration.

---

[← All templates](../../README.md) · [More Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) · [3D Cathedral Light Tour on VibeFather](https://vibefather.ai/templates/3d-cathedral-light-tour?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
