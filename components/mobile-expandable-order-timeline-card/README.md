# Mobile Expandable Order Timeline Card <sup>PRO</sup>

> Zero-chrome daylight parcel tracking card unfolding from a glowing progress rail into 5 live courier milestones.

<a href="https://vibefather.ai/components/mobile-expandable-order-timeline-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/mobile-expandable-order-timeline-card/679148b5-bc1a-41ad-8932-178e7d0efc0d/webp.2fd8aa45d9.webp" width="100%" alt="Mobile Expandable Order Timeline Card — Mobile Expandable Order Tracking Card built by GPT-6.3 Astra"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/mobile-expandable-order-timeline-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Mobile Expandable Order Timeline Card is a standalone, zero-chrome calm workspace UI primitive engineered for mobile e-commerce post-purchase flows, courier trackers, and live fulfillment status widgets. Centered on a crisp daylight studio backdrop without outer headers, navigation chrome, or smartphone mockups, the component presents an ultra-legible tracking card that transitions smoothly between a compact summary pill and an unfolded five-checkpoint courier timeline. Its persistent summary header pairs the current transit status badge, route origin and destination, relative arrival estimate, a one-tap tracking ID copy pill with inline confirmation feedback, and a glowing animated horizontal progress rail. Tapping the header folds or expands the full vertical milestone stack with calibrated spring height physics, revealing completed checkmarks, a pulsing live courier node, upcoming steps, and a vertical progress connector that fills dynamically as the shipment moves forward. A tactile Simulate Advance action lets visitors step the parcel from order confirmation through final doorstep delivery with crisp checkmark animations, status updates, and optional Web Audio feedback ticks synthesized locally in the browser. All timestamps use relative elapsed intervals with zero calendar dates. A compact bottom-right Controls and Code pill lets designers toggle collapsed or expanded states, jump directly to any of the five milestones, switch accent palettes, mute audio cues, or copy clean React and Tailwind source code.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Calm Modular Workspace, Minimal, Frosted Daylight Product |
| Effects | Micro-interactions, Page Transitions, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/mobile-expandable-order-timeline-card.json` |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/components/mobile-expandable-order-timeline-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/mobile-expandable-order-timeline-card?case=679148b5-bc1a-41ad-8932-178e7d0efc0d&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/mobile-expandable-order-timeline-card/679148b5-bc1a-41ad-8932-178e7d0efc0d/shot_desktop.96853f13e8.webp" width="100%" alt="Mobile Expandable Order Timeline Card — Wayline Express Parcel, built by GPT-6.3 Astra in Codex"></a><br>
<b>Wayline Express Parcel</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/components/mobile-expandable-order-timeline-card?case=679148b5-bc1a-41ad-8932-178e7d0efc0d&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Courier service name | Wayline |
| `[ITEM_NAME]` | Shipped item title | Ceramic Pour-Over Set |
| `[TRACKING_ID]` | Parcel tracking code | WL-8492-KX7 |
| `[ORIGIN_HUB]` | Origin dispatch hub | Portland Depot |
| `[DESTINATION_CITY]` | Destination area | Seattle North |

## How to use it

1. Install via your Pro `@vibefather` shadcn Registry or get the full prompt on the [component page](https://vibefather.ai/components/mobile-expandable-order-timeline-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto).
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- An independent courier or delivery startup: set the brand, origin hub and destination city to your routes, then swap the five milestone labels for your own pickup, transit and handover steps.
- A small online shop selling fragile goods: change the item name to your product and rewrite the milestone copy to mention careful handling and signature on delivery.
- A design-system team: keep the card as a reference primitive, switch accent palettes per product line and reuse the copy chip and progress rail inside your own order pages.
- A fulfillment dashboard for operations staff: jump straight to any milestone with the Controls pill and use Simulate Advance to walk new hires through what each transit status looks like.

## FAQ

### What can I change in the Mobile Expandable Order Timeline Card without touching the layout?
The Mobile Expandable Order Timeline Card keeps its editable content in one place: the courier name, the shipped item title, the tracking ID, the origin hub and the destination city, plus the five milestone labels with relative elapsed timestamps. Change those values and the summary header, route strip, copy chip and milestone stack update together, while the frosted daylight canvas, spring expand motion and glowing progress rail stay as designed.

### How does the Simulate Advance button move a parcel through the five milestones?
The Simulate Advance action on the Mobile Expandable Order Timeline Card steps the shipment forward one checkpoint at a time, from order confirmation through final doorstep delivery. Each step updates the status badge, the relative arrival estimate and the vertical progress connector, plays a checkmark animation on the completed node and moves the pulsing live node to the next milestone. Optional Web Audio ticks and a delivery chime unlock after the first tap.

### Can I use the Mobile Expandable Order Timeline Card in a client project?
The Mobile Expandable Order Timeline Card is a Pro template. Its brief, stack and variables are visible to everyone, while the full prompt and the demo source code come with Pro membership. Pro covers commercial and client use; the free prompts and every DESIGN.md on VibeFather are licensed for personal, non-commercial use.

### Does the tracking card need a backend or a courier API to show live status?
The Mobile Expandable Order Timeline Card runs as static files with no backend, no server code and no external APIs. Milestone progression is driven locally by the Simulate Advance control, and every timestamp is a relative elapsed interval rather than a calendar date. To connect real shipments, you would replace the local milestone state with your own fulfillment data while keeping the card's collapse, expand and copy behaviour.

### How do I add the Mobile Expandable Order Timeline Card to my own project?
Run npx vibefather add mobile-expandable-order-timeline-card to pull the template into a Vite, React and Tailwind CSS project. The card is a single standalone component with a floating Controls and Code pill that toggles collapsed and expanded states, jumps to any of the five milestones, switches accent palettes, mutes audio cues and copies clean React and Tailwind source. The demo was built by GPT-6.3 Astra in Codex.

### How do I install or reuse the Mobile Expandable Order Timeline Card UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/mobile-expandable-order-timeline-card.json for direct React + Tailwind integration, or copy the full Pro prompt (npx vibefather add mobile-expandable-order-timeline-card) and replace [BRAND], [ITEM_NAME], [TRACKING_ID] and [ORIGIN_HUB] inside Claude Code, Cursor, or Codex.

### Does Mobile Expandable Order Timeline Card work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Mobile Expandable Order Timeline Card includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Is the Mobile Expandable Order Timeline Card component free or Pro?
You can play with the live Mobile Expandable Order Timeline Card demo and copy its DESIGN.md for free. The complete prompt, downloadable source code, private shadcn Registry access, and commercial client-delivery license come with VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Mobile Expandable Order Timeline Card on VibeFather](https://vibefather.ai/components/mobile-expandable-order-timeline-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
