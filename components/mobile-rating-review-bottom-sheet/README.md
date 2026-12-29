# Mobile Rating Review Bottom Sheet

> Expressive mobile rating bottom sheet with morphing SVG faces, contextual chips, tactile audio, and confetti confirmation.

<a href="https://vibefather.ai/components/mobile-rating-review-bottom-sheet?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/mobile-rating-review-bottom-sheet/8b60b4db-e536-45d1-afd7-99a38a4c24c4/webp.bdca59bd6c.webp" width="100%" alt="Mobile Rating Review Bottom Sheet — Mobile Rating Review Bottom Sheet UI built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/mobile-rating-review-bottom-sheet?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Mobile Rating Review Bottom Sheet is a standalone, zero-chrome React and Tailwind UI primitive designed for mobile product teams who want post-order, post-stay, or post-session feedback flows that feel genuinely alive. Presented directly on a quiet warm ivory studio stage with zero surrounding page clutter, the sheet opens in its signature active state so visitors immediately see the full typographic hierarchy, tactile surfaces, and interactive polish. At the focal point sits an original geometric SVG expression medallion that smoothly interpolates eyebrow angle, eye shape, cheek warmth, and mouth curvature across five rating levels using spring physics. Users can tap individual slots, use keyboard arrows, or scrub horizontally across the five-point track while synthesized Web Audio micro-clicks provide crisp, optional feedback. Selecting a score dynamically swaps a six-pill grid of contextual quick-tag chips, shifting tone and copy from recovery prompts on low scores to appreciation tags on high scores, paired with a compact optional note textarea with live character counting. Submitting triggers a localized warm-palette confetti burst and transitions smoothly into a clean confirmation card with one-tap replay. All demo configuration—scenario presets, rating display mode, Web Audio mute toggle, state switcher, and copyable TSX integration code—lives inside a minimal floating Controls and Code pill anchored to the bottom-right corner. Built with self-hosted OFL fonts, zero external requests, full prefers-reduced-motion support, and clean zero-overflow responsiveness down to 390px viewports, every string and scenario lives in a single content file for fast drop-in adaptation.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Warm Humanist SaaS, Tactile, Minimal |
| Effects | Micro-interactions, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS v4 + motion + lucide-react |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/mobile-rating-review-bottom-sheet.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/mobile-rating-review-bottom-sheet?case=8b60b4db-e536-45d1-afd7-99a38a4c24c4&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/mobile-rating-review-bottom-sheet/8b60b4db-e536-45d1-afd7-99a38a4c24c4/shot_desktop.f856d6342c.webp" width="100%" alt="Mobile Rating Review Bottom Sheet — Artisan bakery delivery, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Artisan bakery delivery</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/mobile-rating-review-bottom-sheet?case=8b60b4db-e536-45d1-afd7-99a38a4c24c4&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Fictional service or shop name | Hearthstone Bakehouse |
| `[ORDER_REF]` | Reference label without dates or years | Order #HB-4082 |
| `[PROMPT_HEADING]` | Primary feedback question inside the sheet | How was your morning pastry box? |
| `[SUBHEADING]` | Supporting helper line beneath the heading | Takes five seconds and goes straight to our bakers. |
| `[REWARD_NOTE]` | Confirmation perk line shown after submit | 15% thank-you perk unlocked for your next morning order. |

## How to use it

1. Install directly with `npx shadcn@latest add https://vibefather.ai/r/mobile-rating-review-bottom-sheet.json`, or copy [prompt.md](prompt.md) / run `npx vibefather add mobile-rating-review-bottom-sheet`.
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A coffee roaster taking post-order feedback: set the brand badge to your roastery, rewrite the question for a bag of beans, and replace the thank-you perk with a discount on the next roast.
- A boutique hotel asking about a stay: swap the order reference for a room or booking label, change the heading to the stay, and rewrite the chip tags for check-in, cleanliness and quiet.
- A fitness studio collecting post-class ratings: retitle the sheet for a session, adjust the mood captions to match effort, and point the note field at feedback for the instructor.
- An indie developer shipping a feedback drawer: keep the component as is, set the scenario presets to your product's moments, and wire the submit handler to your own endpoint.

## FAQ

### How do I change the rating question and thank-you message to match my own shop or app?
Every string in the Mobile Rating Review Bottom Sheet lives in one content file, so you swap the brand name in the order context badge, the question above the morphing face, the helper line beneath it, and the thank-you perk line shown after submit in a single pass. The demo uses an artisan bakery delivery scenario as a placeholder; rewrite each line to the same length and tone and the layout, colors and motion stay as designed.

### Can I use the morphing faces and rating track inside my own React app instead of running the whole demo?
The Mobile Rating Review Bottom Sheet is built as a standalone React and Tailwind CSS primitive with typed props, and the floating Code pill shows copyable TSX you can paste into an existing app. You keep the five-point scrubbable track, the spring-animated SVG expression face, the contextual chip grid and the confetti confirmation, then point the content file at your own copy and scenario presets.

### How do the contextual feedback chips change between low and high ratings?
The Mobile Rating Review Bottom Sheet swaps a six-pill grid of quick-tag chips depending on the score. Low scores in the first two tiers surface recovery prompts, the middle tier shows neutral feedback tags, and high scores in the last two tiers show appreciation tags, with a short cascade as the grid cross-fades. Selected chips take the blush apricot fill, and the change falls back to an instant swap when reduced motion is on.

### Is the tactile click and chime sound optional, and does it work on phones?
Sound in the Mobile Rating Review Bottom Sheet is synthesized with Web Audio rather than loaded from files, and it only starts after the first tap or keypress, so browsers allow it. A mute toggle sits in the floating Controls pill, and the click, chip pop and completion chime stay silent until you choose otherwise. Nothing is downloaded, so the sheet makes no external requests.

### What is free and what needs Pro for the Mobile Rating Review Bottom Sheet?
The Mobile Rating Review Bottom Sheet prompt and its DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0, so you can study the brief, the scenario presets and the interaction notes at no cost. Commercial use, client projects and the demo source code come with VibeFather Pro, and you can add the template to a project with the vibefather add command.

### How do I install or reuse the Mobile Rating Review Bottom Sheet UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/mobile-rating-review-bottom-sheet.json for direct React + Tailwind integration, or copy the prompt (npx vibefather add mobile-rating-review-bottom-sheet) and replace [BRAND], [ORDER_REF], [PROMPT_HEADING] and [SUBHEADING] inside Claude Code, Cursor, or Codex.

### Does Mobile Rating Review Bottom Sheet work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Mobile Rating Review Bottom Sheet includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Can I use Mobile Rating Review Bottom Sheet in personal and commercial projects?
Mobile Rating Review Bottom Sheet's live demo, prompt, DESIGN.md, and shadcn Registry endpoint are free for personal non-commercial projects under CC BY-NC 4.0. Commercial apps and client delivery require VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Mobile Rating Review Bottom Sheet on VibeFather](https://vibefather.ai/components/mobile-rating-review-bottom-sheet?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
