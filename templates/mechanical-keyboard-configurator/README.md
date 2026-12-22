# Mechanical Keyboard Configurator <sup>PRO</sup>

> Shape a working keyboard in 3D, hear its switches and compare two builds.

<a href="https://vibefather.ai/templates/mechanical-keyboard-configurator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/mechanical-keyboard-configurator/80b7609f-06d5-4837-903c-072e7f9833ec/webp.7f62677ecc.webp" width="100%" alt="Mechanical Keyboard Configurator — Interactive 3D Switch and Keycap Studio built by GPT-6.2 Astra and Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/mechanical-keyboard-configurator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A keyboard changes character one component at a time. This interactive workbench lets visitors assemble a mechanical keyboard, turn it under a pair of studio lights and play it before placing a simulated order. The first view presents a complete board. A warm key field and a single orange escape key give the viewer a point of reference as they move from a compact layout to a tenkeyless one.

The parts inspector keeps finish, plate, switch and keycap decisions close to the object. Swatches describe the actual materials on the model, with the price difference alongside each choice. A side view exposes the plate and the profile of the sculpted caps. Visitors can pull up the typing test to hear a linear, tactile or clicky switch. The sound comes from short synthesized envelopes. The test counts the words and errors in the text actually entered.

A build can be saved on the device or shared in a link that reconstructs the same choices for another visitor. A comparison sheet puts two boards, their prices and their differing parts side by side. An itemized local order closes the experience. A keyboard maker can adapt the catalog, material definitions and pricing table in one place. A product designer can use the geometry and finish controls to explore how the same small set of parts reads in different combinations.

| | |
|---|---|
| Category | [E-commerce & Product Pages](../../README.md#e-commerce--product-pages) |
| Site type | [E-commerce](../../types/ecommerce.md) |
| Style | [Dark](../../styles/dark.md), [Minimal](../../styles/minimal.md) |
| Effects | 3D / WebGL, Micro-interactions, Drag & Physics |
| Stack | React 19 + Vite + Vanilla CSS + Three.js |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.2 Astra](../../models/gpt-6-2-astra.md) in Codex, <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/mechanical-keyboard-configurator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/mechanical-keyboard-configurator?case=80b7609f-06d5-4837-903c-072e7f9833ec&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/mechanical-keyboard-configurator/80b7609f-06d5-4837-903c-072e7f9833ec/shot_desktop.3d2beb2841.webp" width="100%" alt="Mechanical Keyboard Configurator — Studio keyboard, built by GPT-6.2 Astra in Codex"></a><br>
<b>Studio keyboard</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.2 Astra in Codex · <a href="https://vibefather.ai/templates/mechanical-keyboard-configurator?case=80b7609f-06d5-4837-903c-072e7f9833ec&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/mechanical-keyboard-configurator?case=7137f71b-db9f-4e94-85dd-5156fa4e8c50&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/mechanical-keyboard-configurator/7137f71b-db9f-4e94-85dd-5156fa4e8c50/shot_desktop.f4f5672b97.webp" width="100%" alt="Mechanical Keyboard Configurator — Foundry keyboard, built by Gemini 4 Neon in Antigravity"></a><br>
<b>Foundry keyboard</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/mechanical-keyboard-configurator?case=7137f71b-db9f-4e94-85dd-5156fa4e8c50&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Keyboard studio | Relay Capworks |
| `[BOARD]` | Board family | Relay One |
| `[COLORWAY]` | Default keycap set | Workshop Cream |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/mechanical-keyboard-configurator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A small keyboard studio: set BRAND to your workshop name, BOARD to your board family and COLORWAY to your default keycap set, then replace the catalog parts and prices with your own.
- A keycap maker: keep the 3D board and swap the keycap swatches and material definitions for your own sets, so buyers compare finishes and profiles on the model.
- A switch vendor: use the typing test as the centerpiece, mapping the linear, tactile and clicky sounds to your switch line and linking each build to your order form.
- A product designer: use the geometry and finish controls to test how one small set of parts reads across layouts before committing to a production run.

## FAQ

### What can visitors actually do on the Mechanical Keyboard Configurator template?
Visitors to the Mechanical Keyboard Configurator template assemble a mechanical keyboard in 3D, change finish, plate, switch and keycaps with the price difference shown beside each choice, view the board from the side to see the plate and keycap profile, run a typing test to hear a linear, tactile or clicky switch, save a build on the device or share it as a link, compare two builds side by side, and finish with an itemized local order. The first view shows a complete board under studio lights.

### How do I make the keyboard configurator match my own brand and product line?
The Mechanical Keyboard Configurator template keeps its catalog, material definitions and pricing table in one place, so you change your brand with the BRAND variable, the board family with BOARD and the default keycap set with COLORWAY, then update the catalog entries and prices to match your real parts. Rewrite the headlines and labels in the content module for your values so the copy matches the product you sell.

### How does the typing test and switch sound work in the keyboard configurator?
The typing test in the Mechanical Keyboard Configurator template plays short synthesized sound envelopes for a linear, tactile or clicky switch, so visitors hear how each switch character differs before ordering. The test counts the words and errors in the text actually entered, which gives the sound a purpose beyond a sample. Sound is generated locally, so there are no audio files or external services to host.

### Can I use the Mechanical Keyboard Configurator for a client project or my own shop?
The Mechanical Keyboard Configurator is a Pro template. Its brief, stack and variables are public, the full prompt and the demo source code come with Pro, and Pro covers commercial and client use. Free templates' prompts and every DESIGN.md are licensed for personal, non-commercial use only. The demo is a simulated order with no backend, so a client shop needs its order step connected to a real checkout.

### How do I share or save a keyboard build with someone else?
The Mechanical Keyboard Configurator template saves a build on the visitor's device and can produce a link that reconstructs the same choices for another visitor. That makes it easy to send a configuration to a friend or return to it later. Because the demo has no backend, saved builds and shared links live in the browser rather than in an account.

### How do I build a mechanical keyboard configurator website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add mechanical-keyboard-configurator, replace [BRAND], [BOARD] and [COLORWAY] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Mechanical Keyboard Configurator website template demo?
The Studio keyboard case was built by GPT-6.2 Astra in Codex; the Foundry keyboard case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Mechanical Keyboard Configurator website template use?
Mechanical Keyboard Configurator is a single-page website template tailored for selling online and creative, built with React and Three.js and 3d / webgl, micro-interactions and drag & physics. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Mechanical Keyboard Configurator website template free to use?
Mechanical Keyboard Configurator is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Mechanical Keyboard Configurator website template work on mobile?
Yes. Every Mechanical Keyboard Configurator build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More E-commerce & Product Pages](../../README.md#e-commerce--product-pages) · [Mechanical Keyboard Configurator on VibeFather](https://vibefather.ai/templates/mechanical-keyboard-configurator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
