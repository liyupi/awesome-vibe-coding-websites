# Physics Card Deck Swipe Stack <sup>PRO</sup>

> Zero-chrome tactile spring-physics draggable card swipe stack with momentum throw-off, ink stamps, undo, and shuffle.

<a href="https://vibefather.ai/components/physics-card-deck-swipe-stack?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/physics-card-deck-swipe-stack/9d3c2c08-3204-40e5-97ee-a2e54e12dbd3/webp.3613414b98.webp" width="100%" alt="Physics Card Deck Swipe Stack — Tactile Spring-Physics Card Swipe Stack built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/physics-card-deck-swipe-stack?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Physics Card Deck Swipe Stack is a standalone, zero-chrome tactile UI component set on a warm alabaster studio canvas. Built for product engineers, interaction designers, and editorial app makers, it presents a richly layered deck of seven architectural sanctuary folio cards rendered with bespoke geometric SVG illustrations, warm ivory paper texture, and humanist serif typography. Grab and drag the top card with real pointer velocity to feel natural rotational tilt, directional emerald Save and terracotta Skip ink-stamp badges that scale and fade proportionally with drag distance, and smooth velocity-aware momentum throw-off exits. As the top card moves away from center, the underlying stacked cards continuously lift, straighten, and scale forward in real time so every gesture feels physically connected. Releasing before the throw threshold snaps the card back into alignment with buoyant spring recoil. Directly beneath the card deck sits a compact tactile action dock offering Skip, Undo, Shuffle, and Save controls synchronized with keyboard shortcuts so users can fly previously swiped cards straight back onto the stack or fan-shuffle the remaining deck on demand. Subtle procedural Web Audio paper-flick synthesis enhances every swipe and snap after the first user gesture, while unobtrusive bottom-right Controls and Code pills open collapsible drawers to tune spring stiffness, throw threshold, tilt angle, and stack spread or copy clean React and Motion TSX code.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Warm Humanist SaaS, Tactile, Minimal |
| Effects | Drag & Physics, Micro-interactions, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/physics-card-deck-swipe-stack.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/components/physics-card-deck-swipe-stack?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/physics-card-deck-swipe-stack?case=9d3c2c08-3204-40e5-97ee-a2e54e12dbd3&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/physics-card-deck-swipe-stack/9d3c2c08-3204-40e5-97ee-a2e54e12dbd3/shot_desktop.9237b2eb21.webp" width="100%" alt="Physics Card Deck Swipe Stack — Architectural folio deck, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Architectural folio deck</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/physics-card-deck-swipe-stack?case=9d3c2c08-3204-40e5-97ee-a2e54e12dbd3&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Editorial collection mark | ATELIER FOLIO |
| `[TOP_CARD_TITLE]` | First card title | Solstice Bathhouse |
| `[TOP_CARD_LOCATION]` | First card location | Fjord Coast, North |
| `[SAVE_LABEL]` | Right-swipe stamp label | SAVE |
| `[SKIP_LABEL]` | Left-swipe stamp label | SKIP |

## How to use it

1. Install via your Pro `@vibefather` shadcn Registry or get the full prompt on the [component page](https://vibefather.ai/components/physics-card-deck-swipe-stack?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto).
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A design studio portfolio: set [BRAND] to your studio name and replace the folio cards with project covers, location lines and a short note per case.
- A product launch teaser: relabel [SAVE_LABEL] and [SKIP_LABEL] to Shortlist and Pass, and swap the cards for colourways or bundles with prices.
- A hiring or onboarding flow: turn the deck into role cards or team values, keeping Undo and Shuffle so people can reconsider a swipe before committing.
- An editorial reading list: use the folios for book or essay covers, set [BRAND] to your publication and let readers save picks into a shortlist.

## FAQ

### What can I change in the Physics Card Deck Swipe Stack without touching the motion code?
The Physics Card Deck Swipe Stack keeps its copy and settings in one content file. You set [BRAND] for the curatorial mark printed inside each card, [TOP_CARD_TITLE] and [TOP_CARD_LOCATION] for the card on top when the page loads, and [SAVE_LABEL] and [SKIP_LABEL] for the two ink stamps. The seven architectural folio cards, the stamp text and the physics defaults live in the same place, so editing them updates the deck and the React and Motion code you can copy out.

### How do the drag physics and the Save and Skip stamps actually work?
Grab the top card and drag it with your pointer: the Physics Card Deck Swipe Stack tilts the card with your velocity, scales the emerald Save or terracotta Skip stamp with how far you have pulled, and lifts and straightens the cards underneath as the top one leaves center. Release past the throw threshold and the card flies off with momentum; release early and it springs back into alignment. Skip, Undo, Shuffle and Save sit in the dock beneath the deck and mirror the keyboard shortcuts.

### Can I tune the spring stiffness, throw threshold and stack spread?
Yes. The bottom-right Controls pill on the Physics Card Deck Swipe Stack opens a collapsible drawer where you adjust spring stiffness, throw threshold, tilt angle and stack spread, then watch the deck respond. The Code pill beside it opens a second drawer that gives you clean React and Motion TSX, so whatever you settle on can be carried into your own project. The paper-flick sound is procedural and only starts after your first gesture.

### Is the Physics Card Deck Swipe Stack usable for a client project?
Commercial and client use needs VibeFather Pro. The Physics Card Deck Swipe Stack is a Pro template: its brief, stack and variables are public, the full prompt and the demo source code come with Pro membership. Free templates' prompts and every DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. You can add the template to a project with the command npx vibefather add physics-card-deck-swipe-stack.

### What kind of site is a swipe card deck actually good for?
A swipe card deck suits anything where people sort or browse one item at a time. The Physics Card Deck Swipe Stack was built for card triage, curation decks, onboarding flows and editorial discovery, which is why the demo shows seven architectural sanctuary folios you save or skip. Swap the folio cards for portfolio projects, product variants, property listings or reading picks and the same gestures and undo behaviour still fit.

### How do I install or reuse the Physics Card Deck Swipe Stack UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/physics-card-deck-swipe-stack.json for direct React + Tailwind integration, or copy the full Pro prompt (npx vibefather add physics-card-deck-swipe-stack) and replace [BRAND], [TOP_CARD_TITLE], [TOP_CARD_LOCATION] and [SAVE_LABEL] inside Claude Code, Cursor, or Codex.

### Does Physics Card Deck Swipe Stack work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Physics Card Deck Swipe Stack includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Is the Physics Card Deck Swipe Stack component free or Pro?
You can play with the live Physics Card Deck Swipe Stack demo and copy its DESIGN.md for free. The complete prompt, downloadable source code, private shadcn Registry access, and commercial client-delivery license come with VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Physics Card Deck Swipe Stack on VibeFather](https://vibefather.ai/components/physics-card-deck-swipe-stack?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
