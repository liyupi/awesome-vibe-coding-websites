# 3D Photo Gallery

> An endless 3D corridor of framed photographs you walk through, with rooms, a lightbox and full credits.

<a href="https://vibefather.ai/templates/3d-photo-gallery?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/3d-photo-gallery/dc09a434-d7f5-413a-b789-1f40dd8a8342/webp.0d8448df86.webp" width="100%" alt="3D Photo Gallery — Infinite 3D Photo Gallery with Lightbox built by Gemini 4 Carbon, Claude Opus 5.5 and Claude Sonnet 5.5"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/3d-photo-gallery?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Endless Hall is a one-page online exhibition built with three.js. Twenty-four framed photographs hang along a dark corridor that wraps around itself, so visitors can scroll, drag or swipe in either direction and never reach a wall. The works are split into four named rooms, each introduced by a large italic title floating in the fog, and a slim heads-up frame keeps track of the current room, the work number and progress through the loop. Clicking a photograph flies the camera up to it and opens a letterboxed detail view with the full title, maker, date, process, collection and license, plus a link to the source record. A separate lightbox shows the image at full size with click-to-zoom and keyboard paging, and an Index panel jumps straight to any work. The default case is a small archive of nineteenth-century photography, and every image is a real CC0 photograph from a museum open-access collection, downloaded into the project and credited in ASSETS.md. It suits photographers with a finished series, small museums and archives, print shops, and anyone who wants a collection to feel like a place rather than a grid. Design details: near-black fog, warm off-white type, Cormorant Garamond italics for titles, IBM Plex Mono for labels, film grain, a vignette, drifting dust, planes that bend slightly with speed, and a custom ring cursor. Motion calms down fully under reduced-motion settings, and browsers without WebGL get a clean catalogue page instead. To adapt it, change the name, exhibition title, room names and visiting line, then replace the 24 photographs and their captions in one content file; the corridor, rooms and detail view rebuild from that data.

| | |
|---|---|
| Category | [Portfolios, Studios & Blogs](../../README.md#portfolios-studios--blogs) |
| Site type | [Portfolio](../../types/portfolio.md) |
| Style | [Dark](../../styles/dark.md), [Editorial](../../styles/editorial.md), [Minimal](../../styles/minimal.md) |
| Effects | 3D / WebGL, Drag & Physics, Cursor Effects |
| Stack | Vite 5 + TypeScript + three.js + Plain CSS, custom properties + three |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Carbon](../../models/gemini-4-carbon.md) in Cursor, <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.5](../../models/claude-opus-5-5.md) in Cursor, <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Sonnet 5.5](../../models/claude-sonnet-5-5.md) in Cursor |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-photo-gallery?case=dc09a434-d7f5-413a-b789-1f40dd8a8342&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-photo-gallery/dc09a434-d7f5-413a-b789-1f40dd8a8342/shot_desktop.7e114b16c7.webp" width="100%" alt="3D Photo Gallery — Photography archive exhibition, built by Gemini 4 Carbon in Cursor"></a><br>
<b>Photography archive exhibition</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Carbon in Cursor · <a href="https://vibefather.ai/templates/3d-photo-gallery?case=dc09a434-d7f5-413a-b789-1f40dd8a8342&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-photo-gallery?case=bb1823f3-6052-4734-9df0-39a226355199&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-photo-gallery/bb1823f3-6052-4734-9df0-39a226355199/shot_desktop.353744dcc5.webp" width="100%" alt="3D Photo Gallery — Photography archive exhibition, built by Claude Opus 5.5 in Cursor"></a><br>
<b>Photography archive exhibition</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.5 in Cursor · <a href="https://vibefather.ai/templates/3d-photo-gallery?case=bb1823f3-6052-4734-9df0-39a226355199&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-photo-gallery?case=3acaa987-5182-4c2f-aa45-ceb89403a5de&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-photo-gallery/3acaa987-5182-4c2f-aa45-ceb89403a5de/shot_desktop.025b5c2cd1.webp" width="100%" alt="3D Photo Gallery — Landscape print shop, built by Claude Sonnet 5.5 in Cursor"></a><br>
<b>Landscape print shop</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Sonnet 5.5 in Cursor · <a href="https://vibefather.ai/templates/3d-photo-gallery?case=3acaa987-5182-4c2f-aa45-ceb89403a5de&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Archive, museum or studio name | Halvard Archive |
| `[EXHIBITION]` | Exhibition or collection title | First Light |
| `[COLLECTION_NOTE]` | One-line description of the collection | Early photographs of water, stone, leaf and sky, 1841–1900 |
| `[ROOMS]` | Four room names, in walking order | Tide, Stone, Leaf, Sky |
| `[VISIT_LINE]` | Practical line: address, hours or price | Reading room: 9 Cinder Wharf, Port Aldery · Thu–Sun 11:00–17:00 · Free entry |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add 3d-photo-gallery` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A small museum archive: set BRAND to the institution, EXHIBITION to the collection title, name the four ROOMS after periods, and fill each caption with maker, date, process and license.
- A photographer with a finished series: replace the 24 works with your own images, use ROOMS as chapters, and put studio address and viewing hours in VISIT_LINE.
- A print shop showing a catalogue: name ROOMS after paper or format ranges, set COLLECTION_NOTE to the print run, and keep the lightbox zoom for close inspection.
- A photo festival or open-call exhibition: set EXHIBITION to the show title, use ROOMS for themes, and put venue and free entry details in VISIT_LINE.

## FAQ

### What does the 3D Photo Gallery template include for each photograph?
Every photograph in the 3D Photo Gallery template carries a full museum-style caption: title, maker, date, process, collection and license, plus a link to the source record. Clicking a work flies the camera up to it and opens a letterboxed detail view with that caption, and a separate lightbox shows the image at full size with click-to-zoom and keyboard paging. An Index panel jumps straight to any work.

### How do I replace the sample photographs with my own series?
The 3D Photo Gallery template keeps all copy, image paths and captions in one content file. Replace the 24 photographs and their caption fields there, and the corridor, the four rooms and the detail view rebuild from that data. Set BRAND, EXHIBITION, ROOMS, VISIT_LINE and COLLECTION_NOTE at the same time so the loader, wordmark, room titles and About panel match your collection.

### Is there a website template with a gallery that visitors can walk through in 3D?
Yes. The 3D Photo Gallery template on VibeFather is a one-page online exhibition built with Three.js, where framed photographs hang along a dark corridor that wraps around itself. Visitors scroll, drag or swipe in either direction and never reach a wall, and the works are split into four named rooms announced by large italic titles floating in fog.

### How does the 3D Photo Gallery behave for visitors who prefer reduced motion or lack WebGL?
The 3D Photo Gallery template calms its motion fully under reduced-motion settings: no inertia, no velocity bend, no field-of-view kick, static grain and dust, and camera jumps replaced by short crossfades. Browsers without WebGL get a clean catalogue page instead of the corridor, so the collection stays readable on older hardware and locked-down browsers.

### Can I run the 3D Photo Gallery as a 3D picture gallery slideshow for a print shop?
The 3D Photo Gallery template suits a print shop that wants a set of images to feel like a place rather than a grid. One of the live demos was built as a landscape print shop. Set BRAND to the shop name, EXHIBITION to the print series, name the four rooms after paper or format ranges, and put opening hours or pickup details in VISIT_LINE.

### How do I build a 3D photo gallery website template with AI?
Copy the prompt from this page or run npx vibefather add 3d-photo-gallery, replace [BRAND], [EXHIBITION], [COLLECTION_NOTE] and [ROOMS] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the 3D Photo Gallery website template demo?
The Photography archive exhibition case was built by Gemini 4 Carbon in Cursor; the Photography archive exhibition case was built by Claude Opus 5.5 in Cursor; the Landscape print shop case was built by Claude Sonnet 5.5 in Cursor. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the 3D Photo Gallery website template use?
3D Photo Gallery is a single-page website template tailored for showcasing work and creative, built with Three.js and Plain HTML and 3d / webgl, drag & physics and cursor effects. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the 3D Photo Gallery website template for a client or a business?
The 3D Photo Gallery website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the 3D Photo Gallery website template work on mobile?
Yes. Every 3D Photo Gallery build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

## Credits

- Inspired by [Nocturne — an endless 3D corridor gallery (Opus 5.5 showcase by @ohmiler)](https://ohmiler.github.io/opus-5.5/infinite-gallery/) by @ohmiler
- Everything in the demos — code, copy and imagery — was generated for VibeFather; nothing was copied from the source of inspiration.

---

[← All templates](../../README.md) · [More Portfolios, Studios & Blogs](../../README.md#portfolios-studios--blogs) · [3D Photo Gallery on VibeFather](https://vibefather.ai/templates/3d-photo-gallery?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
