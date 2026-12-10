# Mechanical Keyboard Configurator <sup>PRO</sup>

> Shape a working keyboard in 3D, hear its switches and compare two builds.

<a href="https://vibefather.ai/templates/mechanical-keyboard-configurator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/mechanical-keyboard-configurator/80b7609f-06d5-4837-903c-072e7f9833ec/webp.7f62677ecc.webp" width="100%" alt="Mechanical Keyboard Configurator — Interactive 3D Switch and Keycap Studio built by GPT-6.2 Astra and Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/mechanical-keyboard-configurator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A keyboard changes character one component at a time. This interactive workbench lets visitors assemble a mechanical keyboard, turn it under a pair of studio lights and play it before placing a simulated order. The first view presents a complete board. A warm key field and a single orange escape key give the viewer a point of reference as they move from a compact layout to a tenkeyless one.

The parts inspector keeps finish, plate, switch and keycap decisions close to the object. Swatches describe the actual materials on the model, with the price difference alongside each choice. A side view exposes the plate and the profile of the sculpted caps. Visitors can pull up the typing test to hear a linear, tactile or clicky switch. The sound comes from short synthesized envelopes. The test counts the words and errors in the text actually entered.

A build can be saved on the device or shared in a link that reconstructs the same choices for another visitor. A comparison sheet puts two boards, their prices and their differing parts side by side. An itemized local order closes the experience. A keyboard maker can adapt the catalog, material definitions and pricing table in one place. A product designer can use the geometry and finish controls to explore how the same small set of parts reads in different combinations.

| | |
|---|---|
| Category | [E-commerce & Product Pages](../../README.md#e-commerce--product-pages) |
| Site type | [E-commerce](../../types/ecommerce.md) |
| Style | [Minimal](../../styles/minimal.md), [Dark](../../styles/dark.md) |
| Effects | Drag & Physics, 3D / WebGL, Micro-interactions |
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

- A custom keyboard studio: set BRAND to your workshop, BOARD to your flagship layout and COLORWAY to your signature keycap set, then load your own switch and plate options.
- A keycap artisan shop: keep the 3D board but replace the catalog with your keycap sets, so the swatches and price differences describe your own materials and finishes.
- A product design team: use the geometry and finish controls to explore how one small set of parts reads in different combinations before committing to a build.
- A keyboard retailer: link the itemized local order to your real checkout, and use the comparison sheet to help customers choose between two boards and their differing parts.

## FAQ

### How does the switch sound test work in the Mechanical Keyboard Configurator?
The typing test plays short synthesized envelopes to approximate a linear, tactile or clicky switch as you type. It counts the words and errors in the text you actually enter, so the result reflects your own typing on the selected switch. The sound is generated locally in the browser, not sampled from a recording, and follows whichever switch you pick in the parts inspector.

### Can visitors save a keyboard build and share it with someone else?
Yes. A build can be saved on the device, or shared as a link that reconstructs the same choices for whoever opens it. The comparison sheet then puts two boards, their prices and their differing parts side by side. Everything runs in the browser with no backend, so saved builds live locally and shared links carry the configuration rather than an account.

### How do I change the keyboard catalog, materials and prices to match my own products?
The catalog, material definitions and pricing table are kept in one place, so a keyboard maker can adapt them without touching the rest of the site. Set the BRAND, BOARD and COLORWAY variables to your studio, board family and default keycap set, then rewrite the labels and sample content for your parts, finishes and prices.

### What can I change first to make the Mechanical Keyboard Configurator fit my brand?
Start with the three variables: BRAND for your studio name, BOARD for the board family shown in the first view, and COLORWAY for the default keycap set. Then update the swatches, plate and switch options in the catalog, and rewrite the headings and labels so they describe your own layouts, materials and prices instead of the default Relay Capworks set.

### Can I use the Mechanical Keyboard Configurator for client work or a commercial keyboard store?
Commercial and client use needs Pro. The Mechanical Keyboard Configurator template shows its brief, stack and variables publicly, and Pro members get the full prompt plus the source code of the demos. Free prompts and every DESIGN.md are licensed for personal, non-commercial use only, so a shop selling boards to customers falls under Pro.

### How do I build a mechanical keyboard configurator website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add mechanical-keyboard-configurator, replace [BRAND], [BOARD] and [COLORWAY] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Mechanical Keyboard Configurator website template demo?
The Studio keyboard case was built by GPT-6.2 Astra in Codex; the Foundry keyboard case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Mechanical Keyboard Configurator website template use?
Mechanical Keyboard Configurator is a single-page website template tailored for selling online and creative, built with Three.js and React and drag & physics, 3d / webgl and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Mechanical Keyboard Configurator website template free to use?
Mechanical Keyboard Configurator is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Mechanical Keyboard Configurator website template work on mobile?
Yes. Every Mechanical Keyboard Configurator build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More E-commerce & Product Pages](../../README.md#e-commerce--product-pages) · [Mechanical Keyboard Configurator on VibeFather](https://vibefather.ai/templates/mechanical-keyboard-configurator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
