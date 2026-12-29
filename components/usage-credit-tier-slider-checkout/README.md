# Usage Credit Tier Slider Checkout

> Tactile metered billing slider with magnetic volume tier unlocks, rolling prices, and copyable TSX.

<a href="https://vibefather.ai/components/usage-credit-tier-slider-checkout?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/usage-credit-tier-slider-checkout/d27a07d5-4672-49ac-bb67-c81ab8e58636/webp.6c97bf488e.webp" width="100%" alt="Usage Credit Tier Slider Checkout — Metered Credit Tier Slider Checkout Widget built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/usage-credit-tier-slider-checkout?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Usage Credit Tier Slider Checkout is a standalone luminous fintech UI component built for metered AI platforms, API gateways, and usage-based cloud products. Centered cleanly on a uniform alabaster studio canvas with zero surrounding marketing chrome, the checkout card opens directly in its signature active state at the Growth tier so visitors immediately experience unlocked volume savings, live effective unit pricing, and tactile pricing feedback. Users can scrub across a custom spring-detent range rail with magnetic snap stops at four transparent volume tiers—Starter, Growth, Scale, and Enterprise—or tap any tier milestone chip to glide directly to that allocation. Total cost, crossed-out list price, per-unit effective rate, and dollar savings animate smoothly using tabular monospace figures so digits never jitter during rapid drags. A segmented cadence toggle switches between one-time credit top-ups and auto-refill with an extra five percent loyalty discount, while optional synthesized Web Audio API detent ticks and tier-unlock chimes add subtle mechanical tactility after the first gesture. Clicking the primary checkout button transitions the card into an interactive client-side confirmation receipt with a downloadable JSON summary and one-click reset. A minimal floating corner pill pinned to the bottom-right carries preset unit packs, a sound mute toggle, and a slide-over code drawer containing clean, copyable React and Tailwind TSX source ready to drop into any product. Every font and icon is self-hosted locally with zero external requests, and all brand copy, tier curves, and labels live in a single content file for fast adaptation.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Luminous Fintech Mesh, Minimal |
| Effects | Micro-interactions, Tactile Sound, Drag & Physics |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + framer-motion + lucide-react |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/usage-credit-tier-slider-checkout.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Cursor |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/usage-credit-tier-slider-checkout?case=d27a07d5-4672-49ac-bb67-c81ab8e58636&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/usage-credit-tier-slider-checkout/d27a07d5-4672-49ac-bb67-c81ab8e58636/shot_desktop.9fd65493d3.webp" width="100%" alt="Usage Credit Tier Slider Checkout — AI inference credits, built by Claude Opus 5.6 in Cursor"></a><br>
<b>AI inference credits</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Cursor · <a href="https://vibefather.ai/components/usage-credit-tier-slider-checkout?case=d27a07d5-4672-49ac-bb67-c81ab8e58636&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Product or platform name | Kestrel Compute |
| `[UNIT_NAME]` | Metered credit unit label | Inference Credits |
| `[BASE_RATE_LABEL]` | Starting list unit rate | $1.00 / 1k credits |
| `[PRIMARY_CTA]` | Checkout button action label | Purchase Credits |

## How to use it

1. Install directly with `npx shadcn@latest add https://vibefather.ai/r/usage-credit-tier-slider-checkout.json`, or copy [prompt.md](prompt.md) / run `npx vibefather add usage-credit-tier-slider-checkout`.
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- An API gateway selling request bundles: set the brand and unit name to requests, rewrite the four tier thresholds and discounts, and link the checkout button to your billing page.
- A cloud compute provider: change the unit label to GPU hours, set the base rate to your list price, and adjust the auto-refill bonus to match your loyalty terms.
- A design engineer building a component library: keep the default tiers, swap the brand mark for your own inline SVG emblem, and copy the TSX drawer into your product.
- A startup founder testing pricing: edit the tier curves in the content file to compare discount brackets, then use the downloadable JSON receipt to review what each volume costs.

## FAQ

### Is the Usage Credit Tier Slider Checkout free to use?
The Usage Credit Tier Slider Checkout prompt and its DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. Commercial use, client work and the demo source code require VibeFather Pro. The template is a single-page React component with no backend, so you can run it locally, preview the slider and copy the TSX before deciding.

### How do I change the tier names, discounts and credit unit in the slider checkout?
All default copy, tier definitions, pricing curves, preset packs and the copyable component source live in one content file, so editing it updates every visible label. Set the brand name, the credit unit label and the starting list rate, then rewrite each tier's volume threshold and discount percentage. The card opens on the Growth tier by default, so check that tier first after your edits.

### Does the Usage Credit Tier Slider Checkout play sound, and can I turn it off?
The Usage Credit Tier Slider Checkout synthesizes detent ticks and tier-unlock chimes with the browser Web Audio API, and the audio context only starts after the first pointer or keyboard interaction. A sound mute toggle sits in the floating corner pill at the bottom right. If a visitor has reduced motion enabled, spring transitions collapse to instant swaps.

### Can I drop the Usage Credit Tier Slider Checkout into my own product?
Yes. The floating corner pill opens a slide-over code drawer with copyable React and Tailwind CSS TSX source for the standalone component, and the demo itself is a single centered card with no navigation or marketing chrome. You can also add it with the VibeFather CLI command, then wire the purchase button to your own billing flow instead of the simulated receipt.

### What does the checkout button do in the Usage Credit Tier Slider Checkout?
Clicking the primary checkout button transitions the card into an interactive client-side confirmation receipt with a drawn checkmark, a downloadable JSON summary of the selected volume and price, and a one-click reset back to purchase mode. Nothing is charged and no server is involved, so the flow is a preview of the purchase experience rather than a live transaction.

### How do I install or reuse the Usage Credit Tier Slider Checkout UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/usage-credit-tier-slider-checkout.json for direct React + Tailwind integration, or copy the prompt (npx vibefather add usage-credit-tier-slider-checkout) and replace [BRAND], [UNIT_NAME], [BASE_RATE_LABEL] and [PRIMARY_CTA] inside Claude Code, Cursor, or Codex.

### Does Usage Credit Tier Slider Checkout work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Usage Credit Tier Slider Checkout includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Can I use Usage Credit Tier Slider Checkout in personal and commercial projects?
Usage Credit Tier Slider Checkout's live demo, prompt, DESIGN.md, and shadcn Registry endpoint are free for personal non-commercial projects under CC BY-NC 4.0. Commercial apps and client delivery require VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Usage Credit Tier Slider Checkout on VibeFather](https://vibefather.ai/components/usage-credit-tier-slider-checkout?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
