# Mobile Swipe Card Match Stack

> Zero-chrome playful mobile swipe card deck with 3-way angular physics, kinetic stamps, and spring rewind.

<a href="https://vibefather.ai/components/mobile-swipe-card-match-stack?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/mobile-swipe-card-match-stack/e90c3dd5-8871-4888-b15c-68b81e9f17bb/webp.f00d7dc8d0.webp" width="100%" alt="Mobile Swipe Card Match Stack — Playful Mobile Physics Swipe Card Match Stack built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/mobile-swipe-card-match-stack?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Mobile Swipe Card Match Stack is a standalone, zero-chrome tactile swipe deck component crafted for travel discovery apps, boutique stay matchers, recipe pickers, and playful frosted-daylight interfaces. Centered cleanly on a bright architectural studio canvas (#F5F7FA) with zero outer navigation bars, marketing headers, page footers, or fake commercial phone frames, the component presents a depth-scaled stack of five illustrated weekend-escape cards hovering directly above a frosted spring action dock. Each card carries bespoke, code-drawn modernist architectural landscape SVG artwork paired with a translucent frosted-glass bottom overlay showing authentic stay details, nightly rate pills, drive-time distance, and vibe tags. Grabbing the front card with mouse or touch engages real angular rotation physics that tilts smoothly proportionally to horizontal travel and fling velocity, progressively revealing kinetic tilted SAVE (emerald right), SKIP (coral left), and STAR (amber-gold upward) frosted stamps. Simultaneously, the next two depth-scaled cards nested visibly beneath the front card glide smoothly forward in scale, vertical elevation, and opacity as the top card leaves the center. Beneath the deck, four crisp tactile circular buttons—Rewind, Skip, Star, and Save—offer effortless one-tap controls and keyboard shortcuts alongside a spring-loaded Rewind button that swooshes the last dismissed card cleanly back onto the top of the deck. A single compact floating Controls and Code pill pinned strictly at the bottom-right corner with data-vf-stage-chrome lets developers trigger directional swipes, tune swipe threshold and tilt angle, swap spring bounciness, reset the deck, or copy clean reusable TSX and CSS snippets.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Playful, Frosted Daylight Product, Glass |
| Effects | Drag & Physics, Micro-interactions, Page Transitions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/mobile-swipe-card-match-stack.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/mobile-swipe-card-match-stack?case=e90c3dd5-8871-4888-b15c-68b81e9f17bb&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/mobile-swipe-card-match-stack/e90c3dd5-8871-4888-b15c-68b81e9f17bb/shot_desktop.042a190cca.webp" width="100%" alt="Mobile Swipe Card Match Stack — Driftstay cabin escape deck, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Driftstay cabin escape deck</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/mobile-swipe-card-match-stack?case=e90c3dd5-8871-4888-b15c-68b81e9f17bb&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Invented getaway discovery brand | Driftstay |
| `[DECK_LABEL]` | Curated stack header label | Weekend Escapes |
| `[LEAD_CARD_TITLE]` | Top card featured escape title | Opal Cliff Glasshouse |
| `[LEAD_CARD_META]` | Top card location and rate | Cedar Coast · 2h drive · $240/nt |
| `[LEAD_BADGE]` | Top card match score badge | 96% Match |

## How to use it

1. Install directly with `npx shadcn@latest add https://vibefather.ai/r/mobile-swipe-card-match-stack.json`, or copy [prompt.md](prompt.md) / run `npx vibefather add mobile-swipe-card-match-stack`.
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A boutique hotel booking app: set BRAND to your property group, replace the five escapes with your rooms and nightly rates, and keep the Save stamp wired to your waitlist.
- A recipe discovery app for home cooks: swap the getaway cards for dishes, use the vibe tags for cuisine and prep time, and rename Save to Cook Later.
- A travel startup testing swipe-to-match concepts: keep the Driftstay palette, change DECK_LABEL to your collection name, and export the TSX and CSS snippets into your product.
- A designer building a portfolio piece: replace the card scenes with your own illustrated projects, set LEAD_BADGE to a client or year label, and demo the drag physics live.

## FAQ

### Is the Mobile Swipe Card Match Stack template free to use?
The Mobile Swipe Card Match Stack template is free, and its prompt and DESIGN.md are licensed for personal, non-commercial use under CC BY-NC 4.0. Commercial work, including client projects, needs Pro. The demo was built by Claude Opus 5.6 in Claude Code, and you can install the template with npx vibefather add mobile-swipe-card-match-stack.

### How do I change the swipe card content and branding?
The Mobile Swipe Card Match Stack template keeps its configurable defaults in one content file: BRAND, DECK_LABEL, LEAD_CARD_TITLE, LEAD_CARD_META and LEAD_BADGE. The five getaway cards, their palettes, stay metrics and vibe tags live there too. Swap those values for your own destinations, rates and labels, then rewrite any copy that referenced the original Driftstay deck.

### Can I tune the swipe threshold, tilt angle and spring bounciness?
Yes. The Mobile Swipe Card Match Stack template includes a floating Controls and Code pill in the bottom-right corner. From there you can trigger directional swipes, adjust the swipe threshold and tilt angle, switch between the Playful, Snappy and Floaty spring presets, reset the deck, and copy reusable TSX and CSS snippets. The defaults are a 105px horizontal or 95px upward commit distance.

### Does the swipe deck support keyboard shortcuts and reduced motion?
The Mobile Swipe Card Match Stack template supports ArrowLeft, ArrowRight and ArrowUp to skip, save or star the front card, and Z to rewind the last dismissed card. Drag rotation, stamp pops and stack promotions all honor prefers-reduced-motion, falling back to clean crossfade transitions instead of physics motion.

### Where are the card illustrations from, and can I use my own images?
The Mobile Swipe Card Match Stack template draws all five getaway scenes as code-generated architectural landscape SVG artwork, so there are no raster photos or external image URLs. If you want your own photography, replace the scene artwork inside each card while keeping the frosted detail overlay, rate pill, drive time and vibe tags intact.

### How do I install or reuse the Mobile Swipe Card Match Stack UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/mobile-swipe-card-match-stack.json for direct React + Tailwind integration, or copy the prompt (npx vibefather add mobile-swipe-card-match-stack) and replace [BRAND], [DECK_LABEL], [LEAD_CARD_TITLE] and [LEAD_CARD_META] inside Claude Code, Cursor, or Codex.

### Does Mobile Swipe Card Match Stack work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Mobile Swipe Card Match Stack includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Can I use Mobile Swipe Card Match Stack in personal and commercial projects?
Mobile Swipe Card Match Stack's live demo, prompt, DESIGN.md, and shadcn Registry endpoint are free for personal non-commercial projects under CC BY-NC 4.0. Commercial apps and client delivery require VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Mobile Swipe Card Match Stack on VibeFather](https://vibefather.ai/components/mobile-swipe-card-match-stack?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
