# Snow Globe Toy

> Shake a miniature world, watch the snow settle, and leave a message on its brass base.

<a href="https://vibefather.ai/templates/snow-globe-toy?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/snow-globe-toy/ae86ef32-2773-49e0-85c1-d5c1909cf217/webp.417590bd2c.webp" width="100%" alt="Snow Globe Toy — Interactive 3D Snow Globe with Physics built by Gemini 4 Neon, Kimi K3.1 Pro and DeepSeek V4.1 Flash"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/snow-globe-toy?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Snow Globe Toy is a single-page interactive keepsake built around a procedural Three.js miniature. Visitors drag the globe in quick arcs, press a shake button, or explicitly enable phone tilt to stir the snow. Each flake slows, drifts downward, and settles onto the tiny landscape. The scene selector switches among a warm cabin, a rocky lighthouse, and an original city without replacing the globe or reloading the page.

The visual treatment combines a deep spruce room, luminous glass, turned walnut, and a brass message plaque. All three worlds are modeled from simple geometry, with warm windows, textured snow, tiny trees, and carefully scaled details. The interface stays quiet and solid around the object rather than covering it in floating cards. A large central canvas makes the globe the first-screen focus on desktop and mobile.

Personalization is immediate: typing a short message redraws the plaque on the front of the base. Scene names, collection title, headline, brand, audience, and default message are centralized variables, so the same toy can become a fireside winter collection or a storybook snow gift. The alternate case demonstrates that content change without altering the renderer.

This template suits creators, designers, educators, and developers who want a small playful experience rather than a conventional landing page. Pointer, touch, keyboard, and button controls provide alternatives to motion sensors. Sensor permission is never requested automatically, reduced-motion behavior remains functional, and a drawn fallback covers unavailable WebGL. Fonts and icons are bundled locally, there are no external models or images, and the finished site is a static build with no account, backend, analytics, or asset requests to third parties.

| | |
|---|---|
| Category | [Games, 3D & Interactive Toys](../../README.md#games-3d--interactive-toys) |
| Site type | [Interactive Toy](../../types/toy.md) |
| Style | [Glass](../../styles/glass.md), [Playful](../../styles/playful.md), [Minimal](../../styles/minimal.md) |
| Effects | 3D / WebGL, Drag & Physics, Generative / Canvas |
| Stack | Vite 5 + React 18 + TypeScript + Vanilla CSS + three + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/kimi.svg"><img src="https://vibefather.ai/icons/tools/kimi.svg" width="13" height="13" alt=""></picture> [Kimi K3.1 Pro](../../models/kimi-k3-1-pro.md) in Kimi Code, <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="13" height="13" alt=""> [DeepSeek V4.1 Flash](../../models/deepseek-v4-1-flash.md) in DeepSeek Harness |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/snow-globe-toy?case=ae86ef32-2773-49e0-85c1-d5c1909cf217&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/snow-globe-toy/ae86ef32-2773-49e0-85c1-d5c1909cf217/shot_desktop.3a09775cee.webp" width="100%" alt="Snow Globe Toy — Gemini 4 Neon, built by Gemini 4 Neon in Antigravity"></a><br>
<b>Gemini 4 Neon</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/snow-globe-toy?case=ae86ef32-2773-49e0-85c1-d5c1909cf217&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/snow-globe-toy?case=36e48929-b683-4720-90d8-71800c61ef66&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/snow-globe-toy/36e48929-b683-4720-90d8-71800c61ef66/shot_desktop.75d8e41cd3.webp" width="100%" alt="Snow Globe Toy — Fireside winter keepsake, built by Kimi K3.1 Pro in Kimi Code"></a><br>
<b>Fireside winter keepsake</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/kimi.svg"><img src="https://vibefather.ai/icons/tools/kimi.svg" width="12" height="12" alt=""></picture>&nbsp;Kimi K3.1 Pro in Kimi Code · <a href="https://vibefather.ai/templates/snow-globe-toy?case=36e48929-b683-4720-90d8-71800c61ef66&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/snow-globe-toy?case=b58305b1-56c6-4b8a-af11-ababd3bb2cff&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/snow-globe-toy/b58305b1-56c6-4b8a-af11-ababd3bb2cff/shot_desktop.f87c7ca0e9.webp" width="100%" alt="Snow Globe Toy — Storybook snow wishes, built by DeepSeek V4.1 Flash in DeepSeek Harness"></a><br>
<b>Storybook snow wishes</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="12" height="12" alt="">&nbsp;DeepSeek V4.1 Flash in DeepSeek Harness · <a href="https://vibefather.ai/templates/snow-globe-toy?case=b58305b1-56c6-4b8a-af11-ababd3bb2cff&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Keepsake brand | Flurryfield |
| `[COLLECTION_NAME]` | Collection name | The Pocket Winter Collection |
| `[HEADLINE]` | Welcome headline | Shake up a little wonder. |
| `[BASE_MESSAGE]` | Default base message | For your quiet moments |
| `[SCENE_SET]` | Three scene names | Ember Cabin, Beacon Point, Lantern City |
| `[AUDIENCE]` | Audience | daydreamers and creative gift-givers |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add snow-globe-toy` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A winter gift shop: set BRAND and COLLECTION_NAME to your store, name the three scenes after your gift sets, and let shoppers type a recipient's name on the brass plaque.
- A storybook publisher: pitch AUDIENCE at young readers, rename SCENE_SET after chapters, and use BASE_MESSAGE for the book's dedication line.
- A design studio holiday card: set HEADLINE to your greeting, keep the cabin scene as the default, and share the static build as a link instead of a printed card.
- A classroom demo for teachers: lower the tone to plain help text for AUDIENCE, keep the Shake globe button prominent, and let students compare the three scenes side by side.

## FAQ

### How do I change the message on the brass plaque of the Snow Globe Toy?
Visitors type into the short text field and the plaque on the front of the base redraws as they type, up to 28 characters. To set what people see first, change BASE_MESSAGE in the centralized variables; the alternate demo swaps this text and the scene names without touching the renderer. The plaque uses a brushed brass look with dark walnut lettering drawn in Fraunces.

### Can I swap the three miniature scenes inside the snow globe for my own?
The Snow Globe Toy template maps three names from SCENE_SET, split on commas, to a cabin, a rocky lighthouse and an original city, in that order. Renaming them changes only the labels; replacing the models themselves means editing the procedural geometry, since all three worlds are built from simple shapes with snow-capped roofs, warm windows and small trees rather than downloaded files.

### Does the snow globe need a phone's motion sensor to work?
No. The Snow Globe Toy template shakes by dragging the globe in quick arcs, by pressing Shake globe, or by keyboard (S to shake, R to settle) when the canvas has focus. Enable tilt appears only on touch devices where motion sensors exist, and permission is requested only after a visitor presses that button. If sensors are denied or missing, dragging and the button still work.

### Is the Snow Globe Toy template free to use?
The Snow Globe Toy prompt and its DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. Commercial or client work needs VibeFather Pro, which also unlocks the full prompt for Pro templates and the source code of the demos. The page shows the brief, stack and variables publicly, and you can add the template to a project with npx vibefather add snow-globe-toy.

### What happens on the Snow Globe Toy page if a browser cannot run WebGL or prefers reduced motion?
If WebGL fails to start, the Snow Globe Toy shows an original inline SVG snow globe fallback that keeps scene selection, message editing and a flake burst usable. For visitors who prefer reduced motion, the snow begins settled, idle drift and the lighthouse beam are removed, and the Shake globe button produces one restrained flurry before the flakes rest. Every editing and selection control remains available.

### How do I build a snow globe toy website template with AI?
Copy the prompt from this page or run npx vibefather add snow-globe-toy, replace [BRAND], [COLLECTION_NAME], [HEADLINE] and [BASE_MESSAGE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Snow Globe Toy website template demo?
The Gemini 4 Neon case was built by Gemini 4 Neon in Antigravity; the Fireside winter keepsake case was built by Kimi K3.1 Pro in Kimi Code; the Storybook snow wishes case was built by DeepSeek V4.1 Flash in DeepSeek Harness. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Snow Globe Toy website template use?
Snow Globe Toy is a single-page website template tailored for fun & play and holidays & gifts, built with React and Three.js and 3d / webgl, drag & physics and generative / canvas. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Snow Globe Toy website template for a client or a business?
The Snow Globe Toy website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Snow Globe Toy website template work on mobile?
Yes. Every Snow Globe Toy build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Games, 3D & Interactive Toys](../../README.md#games-3d--interactive-toys) · [Snow Globe Toy on VibeFather](https://vibefather.ai/templates/snow-globe-toy?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
