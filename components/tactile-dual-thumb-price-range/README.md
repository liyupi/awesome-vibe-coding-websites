# Tactile Dual-Thumb Price Range <sup>PRO</sup>

> Warm archival dual-thumb price range widget with 28-bar histogram, machined handles, presets, and detent ticks.

<a href="https://vibefather.ai/components/tactile-dual-thumb-price-range?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/tactile-dual-thumb-price-range/8b632a84-307d-4fe1-8265-2ca76618a8c2/webp.e15296421d.webp" width="100%" alt="Tactile Dual-Thumb Price Range — Tactile Dual-Thumb Price Range Histogram UI built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/tactile-dual-thumb-price-range?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Tactile Dual-Thumb Price Range is an industrial-precision standalone filter component resting on a warm archival linen studio canvas. Engineered for modern storefronts, curation catalogs, and tactile commerce interfaces, the widget pairs a live 28-bar distribution histogram directly above a recessed slider track with two machined circular handles featuring knurled micro-ridges and magnetic snap ticks. As you drag either handle or step with keyboard arrows, histogram bars inside the active price bracket illuminate in warm kiln terracotta while out-of-range bars recede gently, matched inventory totals recalculate in real time, and a gesture-gated Web Audio synthesizer produces crisp mechanical vernier detent ticks at every snap increment. Opening in its balanced default bracket from $120 to $640, the card stays bidirectionally synchronized with two tabular monospace currency input pills and three one-click budget presets for Starter, Studio, and Flagship tiers. Built in React, TypeScript, and Tailwind CSS with self-hosted typography and zero external network calls, it tucks audio mute, distribution and snap-step controls, and a clean copyable shadcn and Tailwind React TypeScript component snippet into a collapsed bottom-right corner capsule tagged with data-vf-stage-chrome.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Tactile, Minimal, Warm |
| Effects | Drag & Physics, Micro-interactions, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/tactile-dual-thumb-price-range.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/components/tactile-dual-thumb-price-range?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/tactile-dual-thumb-price-range?case=8b632a84-307d-4fe1-8265-2ca76618a8c2&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/tactile-dual-thumb-price-range/8b632a84-307d-4fe1-8265-2ca76618a8c2/shot_desktop.7230a7c21e.webp" width="100%" alt="Tactile Dual-Thumb Price Range — Modular desk objects, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Modular desk objects</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/tactile-dual-thumb-price-range?case=8b632a84-307d-4fe1-8265-2ca76618a8c2&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Fictional Industrial Design Store | Atelier Kova |
| `[WIDGET_TITLE]` | Filter Widget Heading | Price Range |
| `[CATALOG_LABEL]` | Filtered Collection Caption | Modular Desk Objects |
| `[CURRENCY_SYMBOL]` | Currency Prefix Symbol | $ |
| `[ITEMS_NOUN]` | Matched Catalog Item Noun | pieces |

## How to use it

1. Install via your Pro `@vibefather` shadcn Registry or get the full prompt on the [component page](https://vibefather.ai/components/tactile-dual-thumb-price-range?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto).
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A ceramics studio selling small batches: set the brand to your workshop, rename the item noun to pieces, and rebuild the histogram buckets from your own glaze price spread.
- A furniture maker with tiered collections: keep the Starter, Studio and Flagship presets but rename them to your own ranges and set the currency symbol to match your market.
- An audio gear retailer: raise the scale labels above 1,000, widen the snap step, and switch the distribution curve to Entry Heavy if most stock sits at the low end.
- A design systems team: lift the copied component into your storefront filter bar, keep the keyboard arrow and Home/End support, and drop the corner capsule entirely.

## FAQ

### How do I change the price range, currency symbol and starting bracket in the Tactile Dual-Thumb Price Range?
The Tactile Dual-Thumb Price Range opens at 120 to 640 with a snap step of 20 and a minimum gap of 40, and the prompt asks the agent to keep that default bracket, so edit those values in the content file before generating. Set the currency symbol and the matched item noun there too, then replace the three Starter, Studio and Flagship presets with the price tiers your catalog actually sells in.

### Can I use the Tactile Dual-Thumb Price Range widget on a commercial client storefront?
Commercial and client use of the Tactile Dual-Thumb Price Range template requires a VibeFather Pro membership. Pro templates show the brief, stack and variables publicly and the full prompt to Pro members, and the source code of the demos comes with Pro. Free templates' prompts and every DESIGN.md are licensed for personal, non-commercial use only.

### Where does the 28-bar histogram data come from, and how do I point it at my own catalog?
The Tactile Dual-Thumb Price Range ships with 28 deterministic histogram buckets spanning 0 to 1000, split across three selectable distribution curves: Artisan Bell, Bimodal Boutique and Entry Heavy. Each bucket holds an item count, and the header badge sums the buckets inside the active bracket. Replace those bucket counts with the real price distribution of your own products so the matched count stays honest.

### How does the mechanical detent sound work, and can visitors turn it off?
The Tactile Dual-Thumb Price Range synthesizes its vernier detent tick with the Web Audio API, so there are no audio files to host, and the sound only starts after a visitor's first gesture. A mute toggle sits in the floating corner capsule at the bottom right, alongside the controls popover for distribution and snap-step settings and the copyable component drawer.

### Can I copy the price range slider into my own React project as a component?
The Tactile Dual-Thumb Price Range includes a code drawer in the floating bottom-right capsule that copies a standalone shadcn and Tailwind CSS React TypeScript snippet of the widget. The slider component is kept separate from the corner controls, so the copied snippet carries the histogram, dual handles, currency pills and presets without the mute toggle, controls popover or code drawer.

### How do I install or reuse the Tactile Dual-Thumb Price Range UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/tactile-dual-thumb-price-range.json for direct React + Tailwind integration, or copy the full Pro prompt (npx vibefather add tactile-dual-thumb-price-range) and replace [BRAND], [WIDGET_TITLE], [CATALOG_LABEL] and [CURRENCY_SYMBOL] inside Claude Code, Cursor, or Codex.

### Does Tactile Dual-Thumb Price Range work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Tactile Dual-Thumb Price Range includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Is the Tactile Dual-Thumb Price Range component free or Pro?
You can play with the live Tactile Dual-Thumb Price Range demo and copy its DESIGN.md for free. The complete prompt, downloadable source code, private shadcn Registry access, and commercial client-delivery license come with VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Tactile Dual-Thumb Price Range on VibeFather](https://vibefather.ai/components/tactile-dual-thumb-price-range?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
