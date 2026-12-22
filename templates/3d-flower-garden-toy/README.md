# 3D Flower Garden Toy

> Plant a living 3D meadow, tune the wind, and save your garden as a snapshot.

<a href="https://vibefather.ai/templates/3d-flower-garden-toy?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/3d-flower-garden-toy/d0526e1a-69f1-4981-b059-1708f3d15e54/webp.e37d3d932d.webp" width="100%" alt="3D Flower Garden Toy — Interactive 3D Flower Garden with Wind built by Gemini 4 Neon, Kimi K3.1 Pro and DeepSeek V4.1 Flash"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/3d-flower-garden-toy?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

3D Flower Garden Toy is a full-screen planting toy built around a small, sculpted meadow. Visitors choose one of four flower forms, then click or tap open grass to grow a clump. Stems rise first and petals open a moment later, so every planting has a visible response. The meadow begins with an original seeded arrangement, while a flower counter, adjustable wind, camera controls, and a confirmed reset make the toy easy to understand without a tutorial wall.

The visual direction is a sunlit botanical diorama with paper-like petals, an asymmetric earth island, soft shadows, and a compact field-kit interface. All terrain, grass, flowers, and interface glyphs are drawn in code. Shared geometry, instanced meshes, and adaptive pixel density support hundreds of animated blooms without turning each flower into a separate draw call. Dragging orbits the view, scrolling or pinching zooms, and reduced-motion visitors receive static plants and short interface fades.

This template suits designers, creators, educators, and developers who want a small interactive experience rather than a conventional landing page. It can become a seasonal garden, a prairie patch, or a branded moment of calm by changing the brand, garden name, headline, and ordered flower list. Because the content is centralized, adapting the toy does not require rewriting the renderer; the same four geometry families and interaction model remain in place throughout. The snapshot button exports only the garden as a PNG on the visitor's device; nothing is uploaded. The finished site is a single static page with local fonts and icons, no backend, no account, and no external asset requests.

| | |
|---|---|
| Category | [Games, 3D & Interactive Toys](../../README.md#games-3d--interactive-toys) |
| Site type | [Interactive Toy](../../types/toy.md) |
| Style | [Playful](../../styles/playful.md) |
| Effects | 3D / WebGL, Micro-interactions, Generative / Canvas |
| Stack | Vite 5 + TypeScript 5 + Vanilla CSS + three + lucide |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/kimi.svg"><img src="https://vibefather.ai/icons/tools/kimi.svg" width="13" height="13" alt=""></picture> [Kimi K3.1 Pro](../../models/kimi-k3-1-pro.md) in Kimi Code, <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="13" height="13" alt=""> [DeepSeek V4.1 Flash](../../models/deepseek-v4-1-flash.md) in DeepSeek Harness |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-flower-garden-toy?case=d0526e1a-69f1-4981-b059-1708f3d15e54&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-flower-garden-toy/d0526e1a-69f1-4981-b059-1708f3d15e54/shot_desktop.67f21ec2aa.webp" width="100%" alt="3D Flower Garden Toy — Gemini 4 Neon, built by Gemini 4 Neon in Antigravity"></a><br>
<b>Gemini 4 Neon</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/3d-flower-garden-toy?case=d0526e1a-69f1-4981-b059-1708f3d15e54&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-flower-garden-toy?case=e399ce80-c391-421e-bfba-9cfb8e44f580&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-flower-garden-toy/e399ce80-c391-421e-bfba-9cfb8e44f580/shot_desktop.f2752e65f1.webp" width="100%" alt="3D Flower Garden Toy — English country meadow, built by Kimi K3.1 Pro in Kimi Code"></a><br>
<b>English country meadow</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/kimi.svg"><img src="https://vibefather.ai/icons/tools/kimi.svg" width="12" height="12" alt=""></picture>&nbsp;Kimi K3.1 Pro in Kimi Code · <a href="https://vibefather.ai/templates/3d-flower-garden-toy?case=e399ce80-c391-421e-bfba-9cfb8e44f580&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-flower-garden-toy?case=336c2b24-c257-42e0-83bf-0371a80455cc&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-flower-garden-toy/336c2b24-c257-42e0-83bf-0371a80455cc/shot_desktop.be6303142d.webp" width="100%" alt="3D Flower Garden Toy — Prairie wildflower patch, built by DeepSeek V4.1 Flash in DeepSeek Harness"></a><br>
<b>Prairie wildflower patch</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="12" height="12" alt="">&nbsp;DeepSeek V4.1 Flash in DeepSeek Harness · <a href="https://vibefather.ai/templates/3d-flower-garden-toy?case=336c2b24-c257-42e0-83bf-0371a80455cc&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Garden brand | Meadowmint |
| `[GARDEN_NAME]` | Garden name | Wanderlight Meadow |
| `[HEADLINE]` | Welcome headline | Plant a little joy. |
| `[FLOWER_SET]` | Four flower names | Daisy, tulip, bluebell, cosmos |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add 3d-flower-garden-toy` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A botanical garden or nursery: set BRAND to your name, GARDEN_NAME to your grounds, and FLOWER_SET to four species you actually sell, then link the snapshot to your newsletter.
- A classroom or nature educator: use GARDEN_NAME for a habitat like a prairie patch and rewrite the help copy to name each flower form as a learning prompt.
- A wellness or meditation brand: keep the calm HEADLINE, lower the default wind, and use FLOWER_SET names that match your seasonal campaign rather than real species.
- A portfolio piece for a creative developer: keep the seeded meadow, change BRAND and HEADLINE to your studio, and publish the snapshot as a shareable postcard.

## FAQ

### What can visitors actually do in the 3D Flower Garden Toy?
Visitors to the 3D Flower Garden Toy pick one of four flower forms, then click or tap open grass to plant a clump of six flowers. Stems rise first and petals open a moment later. They can drag to orbit the camera, scroll or pinch to zoom, adjust one shared wind slider, reset to the original seeded meadow, and download a PNG snapshot of the garden. A flower counter shows how many blooms are planted.

### How do I change the flowers and colors in the 3D Flower Garden Toy?
The 3D Flower Garden Toy keeps its content in one place: BRAND, HEADLINE, FLOWER_SET and GARDEN_NAME. FLOWER_SET holds exactly four comma-separated flower names, and each name maps in order to a radial, cup, bell or star geometry. To change the flowers, rename the four buttons and adjust their botanical colors; the four geometry families and the interaction model stay as they are, so you do not rewrite the renderer.

### Is the 3D Flower Garden Toy template free to use?
The 3D Flower Garden Toy is a free template. Its prompt and the DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. Commercial and client work needs Pro, and Pro also includes the source code of the demos. The template shows its brief, stack and variables publicly, and Pro members see the full prompt.

### Can the 3D Flower Garden Toy run without a backend or account?
The 3D Flower Garden Toy is a single static page with no backend, no account and no external asset requests. Fonts and icons are local, and the snapshot button exports only the garden as a PNG on the visitor's device, so nothing is uploaded. It builds to static files you can host anywhere, and the animation loop pauses while the browser tab is hidden.

### How does the 3D Flower Garden Toy handle accessibility and reduced motion?
The 3D Flower Garden Toy makes the canvas focusable with a visible planting ring. Arrow keys move the ring over valid ground, Enter or Space plants, and number keys 1 to 4 select flower types, without intercepting keys while a control has focus. When a visitor prefers reduced motion, flowers render grown immediately, wind freezes at a slight static lean, and interface fades become opacity-only, while planting and export stay available.

### How do I build a 3D flower garden toy website template with AI?
Copy the prompt from this page or run npx vibefather add 3d-flower-garden-toy, replace [BRAND], [GARDEN_NAME], [HEADLINE] and [FLOWER_SET] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the 3D Flower Garden Toy website template demo?
The Gemini 4 Neon case was built by Gemini 4 Neon in Antigravity; the English country meadow case was built by Kimi K3.1 Pro in Kimi Code; the Prairie wildflower patch case was built by DeepSeek V4.1 Flash in DeepSeek Harness. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the 3D Flower Garden Toy website template use?
3D Flower Garden Toy is a single-page website template tailored for fun & play and creative, built with Plain HTML and Three.js and 3d / webgl, micro-interactions and generative / canvas. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the 3D Flower Garden Toy website template for a client or a business?
The 3D Flower Garden Toy website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the 3D Flower Garden Toy website template work on mobile?
Yes. Every 3D Flower Garden Toy build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

## Credits

- Inspired by [3D Flower Garden Toy](https://www.kimi.com/showcases/3dmake)
- Everything in the demos — code, copy and imagery — was generated for VibeFather; nothing was copied from the source of inspiration.

---

[← All templates](../../README.md) · [More Games, 3D & Interactive Toys](../../README.md#games-3d--interactive-toys) · [3D Flower Garden Toy on VibeFather](https://vibefather.ai/templates/3d-flower-garden-toy?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
