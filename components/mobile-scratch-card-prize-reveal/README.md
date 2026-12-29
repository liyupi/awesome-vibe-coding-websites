# Mobile Scratch Card Prize Reveal <sup>PRO</sup>

> Tactile HTML5 Canvas metallic brushed-gold foil scratch-off reward card with foil dust, 55% auto-reveal confetti, and voucher copy.

<a href="https://vibefather.ai/components/mobile-scratch-card-prize-reveal?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/mobile-scratch-card-prize-reveal/85c2e764-756a-43ca-918b-455d9a0a2b0f/webp.71b89a408b.webp" width="100%" alt="Mobile Scratch Card Prize Reveal — Mobile Foil Scratch-Off Prize Card UI built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/mobile-scratch-card-prize-reveal?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Mobile Scratch Card Prize Reveal is a standalone, zero-chrome React and HTML5 Canvas UI primitive crafted like a letterpress stationery reward ticket resting on a warm ivory studio stage. Centered cleanly with zero surrounding page headers, sidebars, or clutter, the ticket pairs heavy cotton paper tones and perforated stub notches with a procedurally rendered brushed-gold metallic foil layer drawn at full retina resolution. Dragging a finger or pointer across the foil smoothly erases the metallic coating using interpolated destination-out coin strokes while shedding tiny shimmering foil flecks onto a dedicated particle canvas and synthesizing subtle velocity-sensitive scratch grain via the Web Audio API. As soon as offscreen alpha sampling confirms at least 55 percent of the foil window has been cleared, the remaining metallic veil gracefully dissolves, an exuberant geometric confetti burst fires across the card, and the perforated bottom stub unlocks the hidden discount code with one-tap Copy Code confirmation and a New Card deal button that rotates through four original reward tiers. An accessible keyboard reveal fallback and full prefers-reduced-motion handling ensure every visitor can uncover the prize smoothly. A compact floating Controls and Code pill pinned to the bottom-right corner lets developers switch between Brushed Gold, Sterling Silver, and Rose Copper finishes, adjust coin brush size, jump states, mute synthesized audio, and copy clean typed TSX integration code—all powered by self-hosted OFL typography with zero external requests and zero overflow on 390px viewports.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Warm Paper, Tactile, Editorial |
| Effects | Generative / Canvas, Micro-interactions, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS v4 + motion + lucide-react |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/mobile-scratch-card-prize-reveal.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/components/mobile-scratch-card-prize-reveal?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/mobile-scratch-card-prize-reveal?case=85c2e764-756a-43ca-918b-455d9a0a2b0f&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/mobile-scratch-card-prize-reveal/85c2e764-756a-43ca-918b-455d9a0a2b0f/shot_desktop.4ff5e4ed25.webp" width="100%" alt="Mobile Scratch Card Prize Reveal — Specialty roastery member perk, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Specialty roastery member perk</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/mobile-scratch-card-prize-reveal?case=85c2e764-756a-43ca-918b-455d9a0a2b0f&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Fictional shop or studio name on the ticket | Kestrel Coffee Atelier |
| `[CARD_SUBTITLE]` | Short prompt encouraging the user to rub the foil | Rub the brushed gold foil to uncover your studio reward. |
| `[PRIZE_HEADLINE]` | Primary revealed discount or reward headline | 25% OFF |
| `[PRIZE_DETAIL]` | Supporting description of what the reward applies to | Any single-origin roast or ceramic pour-over set |
| `[REWARD_CODE]` | Default monospace promo voucher code | KESTREL25 |

## How to use it

1. Install via your Pro `@vibefather` shadcn Registry or get the full prompt on the [component page](https://vibefather.ai/components/mobile-scratch-card-prize-reveal?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto).
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A specialty coffee roastery: set [BRAND] to your roastery, [PRIZE_HEADLINE] to a member discount, and [REWARD_CODE] to a code your checkout accepts.
- A cosmetics or skincare shop: use the Rose Copper finish, set [PRIZE_DETAIL] to a product line, and link the unlocked code to your cart.
- A loyalty app for a local bakery: swap the four reward tiers for weekly offers and keep the New Card button so members can play again.
- A launch campaign microsite: set [CARD_SUBTITLE] to a short invitation and point the unlocked code at a landing page for the offer.

## FAQ

### How does the Mobile Scratch Card Prize Reveal decide when the prize is unlocked?
The Mobile Scratch Card Prize Reveal watches how much of the foil window has been cleared and dissolves the remaining metallic veil once about 55 percent is scratched away. At that point a geometric confetti burst fires across the ticket, the perforated bottom stub unlocks the reward code, and the Copy Code button becomes available. Visitors can also reveal the prize with the keyboard instead of dragging.

### Can I change the prize, the shop name and the voucher code on the scratch card?
Yes. The Mobile Scratch Card Prize Reveal is driven by a small set of named variables: [BRAND] for the shop or studio name, [CARD_SUBTITLE] for the short instruction above the foil, [PRIZE_HEADLINE] and [PRIZE_DETAIL] for the reward that appears underneath, and [REWARD_CODE] for the monospace voucher in the bottom stub. The prompt also rotates through four reward tiers on the New Card button.

### What does the floating Controls and Code pill on the scratch card let me do?
The floating Controls and Code pill pinned to the bottom-right corner of the Mobile Scratch Card Prize Reveal switches the foil between Brushed Gold, Sterling Silver and Rose Copper finishes, changes the coin brush size, jumps between states, mutes the synthesized scratch audio, and copies clean typed TSX integration code. It is tagged so you can find and remove it once you move the card into your own app.

### Does the scratch-off card make sound, and can visitors turn it off?
The Mobile Scratch Card Prize Reveal synthesizes velocity-sensitive metallic scratch grain, button clicks and a warm unlock chime with the Web Audio API, and nothing plays until the visitor's first touch or click. The Controls pill includes a mute toggle, and the card also respects prefers-reduced-motion so visitors who ask for less motion get a calmer reveal.

### Can I use the Mobile Scratch Card Prize Reveal in a client project or my own shop?
Commercial and client use of the Mobile Scratch Card Prize Reveal needs a VibeFather Pro membership. The template is a Pro template, so its brief, stack and variables are shown publicly while the full prompt and the source code of the demo come with Pro. Free templates on VibeFather are licensed for personal, non-commercial use only.

### How do I install or reuse the Mobile Scratch Card Prize Reveal UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/mobile-scratch-card-prize-reveal.json for direct React + Tailwind integration, or copy the full Pro prompt (npx vibefather add mobile-scratch-card-prize-reveal) and replace [BRAND], [CARD_SUBTITLE], [PRIZE_HEADLINE] and [PRIZE_DETAIL] inside Claude Code, Cursor, or Codex.

### Does Mobile Scratch Card Prize Reveal work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Mobile Scratch Card Prize Reveal includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Is the Mobile Scratch Card Prize Reveal component free or Pro?
You can play with the live Mobile Scratch Card Prize Reveal demo and copy its DESIGN.md for free. The complete prompt, downloadable source code, private shadcn Registry access, and commercial client-delivery license come with VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Mobile Scratch Card Prize Reveal on VibeFather](https://vibefather.ai/components/mobile-scratch-card-prize-reveal?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
