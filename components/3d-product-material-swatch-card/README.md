# 3D Product Material Swatch Card <sup>PRO</sup>

> Luxury industrial 3D material swatch configurator with pointer-lit sculptural orb, 5 physical finishes, and metallic tap audio.

<a href="https://vibefather.ai/components/3d-product-material-swatch-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/3d-product-material-swatch-card/801c2840-c0f3-4862-bd7d-6e22edb610c3/webp.44adc9eed8.webp" width="100%" alt="3D Product Material Swatch Card — Luxury 3D Material Swatch Configurator Card built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/3d-product-material-swatch-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

3D Product Material Swatch Card is a gallery-grade luxury industrial e-commerce configurator resting on a warm travertine studio canvas. Built with zero surrounding storefront headers, hero marketing copy, or footers, the centered matte limestone card showcases an original sculpted architectural desk-monolith and acoustic resonance orb rendered live on a high-DPI interactive HTML5 Canvas. Moving your pointer across the studio alcove shifts real-time directional key lighting, Fresnel rim reflections, micro-brushed anisotropy, and cast contact shadows across the sculpted form without external 3D asset downloads or heavy WebGL runtime stutter. Directly below sits a tactile row of five machined material swatch pills: Brushed Titanium, Kiln Terracotta, Anodized Moss, Obsidian Ceramic, and Champagne Brass. Selecting any finish smoothly interpolates surface albedo, roughness, metallic sheen, mineral grain, animated tabular weight from 420g to 680g, and price readout while triggering a subtle material-calibrated Web Audio tap calibrated to titanium ring, dry terracotta knock, anodized tick, ceramic clink, or warm brass chime. Built in React, TypeScript, and Tailwind CSS with self-hosted Cormorant Garamond, Inter, and JetBrains Mono fonts and zero external network calls, it tucks audio mute, studio light-rig and auto-orbit controls, and a clean copyable shadcn and Tailwind React TypeScript component snippet inside a collapsed bottom-right corner pill tagged with data-vf-stage-chrome.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Luxury, Tactile, Minimal |
| Effects | 3D / WebGL, Micro-interactions, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react + @tailwindcss/vite |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/3d-product-material-swatch-card.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/components/3d-product-material-swatch-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/3d-product-material-swatch-card?case=801c2840-c0f3-4862-bd7d-6e22edb610c3&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-product-material-swatch-card/801c2840-c0f3-4862-bd7d-6e22edb610c3/shot_desktop.2c910249c4.webp" width="100%" alt="3D Product Material Swatch Card — Sculpted acoustic monolith, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Sculpted acoustic monolith</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/3d-product-material-swatch-card?case=801c2840-c0f3-4862-bd7d-6e22edb610c3&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Fictional Luxury Industrial Studio | Vaelen Objects |
| `[PRODUCT_NAME]` | Sculpted Industrial Object Name | Monolith O1 Acoustic Orb |
| `[EDITION_CODE]` | Monospace Series Spec Tag | STUDIO ED. 01 |
| `[CURRENCY_SYMBOL]` | Price Currency Prefix | $ |
| `[CTA_LABEL]` | Primary Action Button Copy | Reserve Edition |

## How to use it

1. Install via your Pro `@vibefather` shadcn Registry or get the full prompt on the [component page](https://vibefather.ai/components/3d-product-material-swatch-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto).
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A lighting or furniture studio: set [BRAND] and [PRODUCT_NAME] to your piece, then replace the five finishes with your own metals, stone and lacquer options and their weights and prices.
- An audio hardware maker: keep the acoustic orb framing, set [CTA_LABEL] to pre-order wording and rewrite the surface notes to describe driver housings and grille finishes.
- A materials supplier: turn the swatch pills into a sample request tool, adjusting the finish list, finish codes and weights, and linking the reserve button to your sample form.
- A jewellery or watch designer: rename [PRODUCT_NAME] to a single object, swap the finishes for your alloys and glazes, and set [CURRENCY_SYMBOL] to your market's currency.

## FAQ

### How do I change the brand name, product name and price currency in the 3D Product Material Swatch Card?
The 3D Product Material Swatch Card prompt exposes five variables: [BRAND] for the studio name in the card eyebrow and exported component header, [PRODUCT_NAME] for the serif product title, [EDITION_CODE] for the monospace series tag, [CURRENCY_SYMBOL] for the price prefix, and [CTA_LABEL] for the button next to the live price. Set them to your own values before handing the prompt to your AI coding agent, then rewrite any default copy that still mentions the sample studio.

### Can I change the five material finishes, their weights and their prices?
Yes. The 3D Product Material Swatch Card defines five physical finishes, each with its own colour, metalness, roughness, clearcoat, grain, weight and price: Brushed Titanium at 460g, Kiln Terracotta at 590g, Anodized Moss at 420g, Obsidian Ceramic at 680g and Champagne Brass at 640g. Edit those values to match your real materials, and the swatch pills, the animated weight and price readouts, the lighting and the tap sounds follow the same data.

### How does the pointer lighting and the material tap sound work on this swatch card?
The 3D Product Material Swatch Card renders its sculpted monolith and acoustic orb on an interactive HTML5 Canvas, tracking your pointer as a directional key light so specular highlights, Fresnel rims and the contact shadow move across the form. Each selected finish also plays a short Web Audio tap tuned to that material, such as a metallic ring for titanium or a dry knock for terracotta. Audio starts only after your first interaction and has a mute toggle.

### Can I use the 3D Product Material Swatch Card for a client project or a real product launch?
The 3D Product Material Swatch Card is a Pro template, so commercial and client use is covered. Pro members see the full prompt and can take the source code of the demo, which is built in React, TypeScript and Tailwind CSS with self-hosted fonts and no external network calls. Free templates' prompts and every DESIGN.md are free for personal, non-commercial use.

### Does the 3D Product Material Swatch Card need WebGL or external 3D models, and what should I change first?
The 3D Product Material Swatch Card renders on a high-DPI HTML5 Canvas with procedural grain and no external 3D assets, textures or WebGL runtime, so it loads without downloads. Change [BRAND], [PRODUCT_NAME] and the five finish values first, then point the reserve button at your own fulfilment flow: by default it only toggles an inline confirmation pill and submits nothing. A copyable React and Tailwind component snippet sits in the collapsed corner control.

### How do I install or reuse the 3D Product Material Swatch Card UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/3d-product-material-swatch-card.json for direct React + Tailwind integration, or copy the full Pro prompt (npx vibefather add 3d-product-material-swatch-card) and replace [BRAND], [PRODUCT_NAME], [EDITION_CODE] and [CURRENCY_SYMBOL] inside Claude Code, Cursor, or Codex.

### Does 3D Product Material Swatch Card work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, 3D Product Material Swatch Card includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Is the 3D Product Material Swatch Card component free or Pro?
You can play with the live 3D Product Material Swatch Card demo and copy its DESIGN.md for free. The complete prompt, downloadable source code, private shadcn Registry access, and commercial client-delivery license come with VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [3D Product Material Swatch Card on VibeFather](https://vibefather.ai/components/3d-product-material-swatch-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
