# Mobile Multi-Currency FX Converter Card <sup>PRO</sup>

> Frosted daylight mobile FX converter card with spring swap orb, live keypad, fee savings pill, and scrubbable sparkline.

<a href="https://vibefather.ai/components/mobile-multi-currency-fx-converter-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/mobile-multi-currency-fx-converter-card/74a87f04-82af-4ea1-a2a6-0e59ec5b99f9/webp.b76a1906a7.webp" width="100%" alt="Mobile Multi-Currency FX Converter Card — Frosted Daylight Mobile FX Converter Card built by GPT-6.3 Astra"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/mobile-multi-currency-fx-converter-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

This standalone interactive UI component presents a luminous daylight multi-currency foreign exchange converter card built for mobile wallets, global checkout screens, and cross-border treasury flows. Centered on a clean frosted-daylight studio backdrop with zero outer page chrome, the porcelain-white card opens immediately in an active USD-to-EUR conversion state with tabular numerals, custom geometric SVG currency badges, and a floating 180-degree spring-rotating swap orb nestled between the two recessed currency wells. Users can edit either the send or receive figure directly, tap quick preset amounts, or expand a tactile 3x4 mobile numeric keypad for authentic thumb-driven entry while watching the mid-market rate, transparent fee breakdown, and dynamic bank-savings comparison pill recalculate in real time across six major currencies. Below the conversion wells sits a smooth SVG 7-point trend sparkline with pointer and touch scrubbing that displays relative rate movement without cluttering the interface with external dependencies or calendar dates. All brand strings, default currency pairs, fee tiers, and rate tables live in one clean content configuration so product teams can plug in real treasury quotes effortlessly. A subtle frosted Controls and Code pill pinned to the bottom-right corner lets designers test currency pairs, fee tiers, and keypad visibility or copy the standalone React and TypeScript component source while preserving 0px horizontal overflow at 390px mobile viewports.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Luminous Fintech Mesh, Frosted Daylight Product, Minimal |
| Effects | Micro-interactions, Text Animation |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/mobile-multi-currency-fx-converter-card.json` |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/components/mobile-multi-currency-fx-converter-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/mobile-multi-currency-fx-converter-card?case=74a87f04-82af-4ea1-a2a6-0e59ec5b99f9&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/mobile-multi-currency-fx-converter-card/74a87f04-82af-4ea1-a2a6-0e59ec5b99f9/shot_desktop.06f967d034.webp" width="100%" alt="Mobile Multi-Currency FX Converter Card — Cross-border consumer transfer, built by GPT-6.3 Astra in Codex"></a><br>
<b>Cross-border consumer transfer</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/components/mobile-multi-currency-fx-converter-card?case=74a87f04-82af-4ea1-a2a6-0e59ec5b99f9&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Fictional fintech or FX brand name | Veridian FX |
| `[DEFAULT_FROM]` | Initial source currency code | USD |
| `[DEFAULT_TO]` | Initial target currency code | EUR |
| `[DEFAULT_AMOUNT]` | Initial numeric send amount | 1000 |
| `[CTA_LABEL]` | Primary action button copy | Convert & Lock Rate |

## How to use it

1. Install via your Pro `@vibefather` shadcn Registry or get the full prompt on the [component page](https://vibefather.ai/components/mobile-multi-currency-fx-converter-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto).
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A remittance startup: set the brand and default pair to your main corridor, rename the button to Send Money, and point the savings pill at your published fee tiers.
- A travel wallet app: default the card to your home currency and the destination currency, and keep the keypad expanded so travelers can enter amounts by thumb.
- A cross-border treasury tool: start on a high-value pair such as USD to SGD, label the sparkline as a weekly relative trend, and keep the fee breakdown visible.
- A payments design team: use the card as a component library specimen, switching currency pairs and keypad visibility in the corner inspector before handing the source to engineers.

## FAQ

### How do I change the default currency pair and starting amount in the FX converter card?
The Mobile Multi-Currency FX Converter Card reads its starting state from one content configuration. Set the brand name, the source and target currency codes (choose from USD, EUR, GBP, JPY, CHF and SGD), the initial send amount as a plain number without a symbol, and the button label such as Convert & Lock Rate. The card then opens on that pair and amount, and the swap orb, fee breakdown and savings pill recalculate from there.

### Can the FX converter card show real live exchange rates instead of stored ones?
The Mobile Multi-Currency FX Converter Card ships with deterministic mid-market rates, a fee tier setup and a seven-point trend series stored in its content file, so it makes no external rate requests. To show live quotes you would replace that rate table with values from your own treasury or rates source, keeping the same currency codes and fee tiers. The conversion wells, savings pill and scrubbable sparkline then update from whatever numbers you supply.

### What does the scrubbable sparkline and fee savings pill actually show?
The Mobile Multi-Currency FX Converter Card includes a seven-point SVG trend sparkline under the currency wells that you can drag with a pointer or finger to read relative rate movement, with no calendar dates attached. The savings pill compares the fee you pay against a typical bank margin and recalculates as you edit either amount. Both sit on the same card as the mid-market rate and the transparent fee breakdown.

### How do I get the React component source for this converter card?
The Mobile Multi-Currency FX Converter Card is a Pro template, so its full prompt and standalone React and TypeScript component source come with Pro membership. The brief, stack and variables are shown publicly on the page. You can also add it to a project with the VibeFather command line tool, and the demo includes a Controls and Code pill for testing currency pairs, fee tiers and keypad visibility before you copy the source.

### Can I use the FX converter card inside my own fintech app or client project?
The Mobile Multi-Currency FX Converter Card is built as a standalone React and TypeScript component with no backend and no external APIs, so it can be dropped into a wallet, checkout screen or treasury calculator. Commercial and client use requires Pro, which also gives you the full prompt and source. Swap the brand name and default pair first, then connect the rate table to your own quotes.

### How do I install or reuse the Mobile Multi-Currency FX Converter Card UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/mobile-multi-currency-fx-converter-card.json for direct React + Tailwind integration, or copy the full Pro prompt (npx vibefather add mobile-multi-currency-fx-converter-card) and replace [BRAND], [DEFAULT_FROM], [DEFAULT_TO] and [DEFAULT_AMOUNT] inside Claude Code, Cursor, or Codex.

### Does Mobile Multi-Currency FX Converter Card work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Mobile Multi-Currency FX Converter Card includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Is the Mobile Multi-Currency FX Converter Card component free or Pro?
You can play with the live Mobile Multi-Currency FX Converter Card demo and copy its DESIGN.md for free. The complete prompt, downloadable source code, private shadcn Registry access, and commercial client-delivery license come with VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Mobile Multi-Currency FX Converter Card on VibeFather](https://vibefather.ai/components/mobile-multi-currency-fx-converter-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
