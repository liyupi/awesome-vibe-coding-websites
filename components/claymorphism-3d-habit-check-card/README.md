# Claymorphism 3D Habit Check Card

> Plush 32px matte 3D clay daily habit checklist with press-squish physics, circular completion meter, and marimba chimes.

<a href="https://vibefather.ai/components/claymorphism-3d-habit-check-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/claymorphism-3d-habit-check-card/6f044771-521d-45a9-b917-a078e731c1f8/webp.e95698dc90.webp" width="100%" alt="Claymorphism 3D Habit Check Card — Plush 3D Claymorphism Daily Habit Check Card built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/claymorphism-3d-habit-check-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Claymorphism 3D Habit Check Card is a tactile, cheerful standalone UI component crafted for wellness apps, daily planners, productivity suites, and friendly consumer interfaces. Centered on a uniform warm soft cream studio canvas with zero permanent navigation, marketing paragraphs, or footer clutter, the sculpted matte clay card uses generous 32px rounded corners layered with calibrated soft outer shadows, crisp top-left inner highlights, and warm bottom-right inner shading to achieve unmistakable soft-sculpted 3D depth. Inside sit five plush interactive clay ritual rows — Morning Walk, Deep Sketch, Hydrate 2L, Read 20 Pages, and Evening Stretch — opening at 3 of 5 completed so visitors immediately see both active pastel clay badges and inviting uncompleted rows. Clicking any row delivers buoyant press-squish spring physics and an ascending warm wooden marimba chime synthesized cleanly via the Web Audio API. In the card header, an animated circular clay completion meter tracks progress smoothly from 3/5 to 5/5, unlocking a celebratory spring bounce, a soft burst of pastel clay confetti dots, and a joyful marimba triad chord when all five rituals are checked. Built with React, TypeScript, Tailwind CSS, and self-hosted Nunito and Plus Jakarta Sans fonts with zero external requests, it folds mute controls, clay surface palette toggles, and a clean copyable shadcn and Tailwind React TypeScript component snippet inside one collapsed bottom-right corner capsule carrying data-vf-stage-chrome.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Claymorphism, Playful, Warm |
| Effects | Micro-interactions, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react + @tailwindcss/vite |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/claymorphism-3d-habit-check-card.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/claymorphism-3d-habit-check-card?case=6f044771-521d-45a9-b917-a078e731c1f8&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/claymorphism-3d-habit-check-card/6f044771-521d-45a9-b917-a078e731c1f8/shot_desktop.0990248cad.webp" width="100%" alt="Claymorphism 3D Habit Check Card — Daily wellness ritual card, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Daily wellness ritual card</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/claymorphism-3d-habit-check-card?case=6f044771-521d-45a9-b917-a078e731c1f8&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Fictional Wellness App Name | Pebble Loom |
| `[CARD_TITLE]` | Habit Card Title | Daily Rituals |
| `[CARD_SUBTITLE]` | Habit Card Subtitle | Tap each clay tile to check off your day |
| `[COMPLETION_BADGE]` | 5/5 Celebratory Label | All 5 rituals complete! |

## How to use it

1. Install directly with `npx shadcn@latest add https://vibefather.ai/r/claymorphism-3d-habit-check-card.json`, or copy [prompt.md](prompt.md) / run `npx vibefather add claymorphism-3d-habit-check-card`.
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A wellness coach's client page: set the brand to your practice, rewrite the five rituals as your daily habits, and swap the completion badge for your own encouragement line.
- A kids' reading tracker: rename the rows to reading goals, pick brighter clay tints, and keep the marimba chimes and 5/5 confetti as the reward.
- A productivity app onboarding demo: change the card title to your first-week checklist and reset the starting ratio so new users see one row already checked.
- A design portfolio piece: keep the default rituals, retune the clay surface palette in the controls popover, and export the component snippet as a live interaction sample.

## FAQ

### How do I change the five habit rows and the starting 3/5 progress in the Claymorphism 3D Habit Check Card?
The Claymorphism 3D Habit Check Card keeps all copy in one content file, so you edit the five ritual rows there: Morning Walk, Deep Sketch, Hydrate 2L, Read 20 Pages and Evening Stretch, each with its duration hint, pastel clay color and checked state. Change the names, hints and colors to your own rituals, and set which rows start checked if you want the card to open at a different ratio than 3/5.

### Does the Claymorphism 3D Habit Check Card play sound, and can I turn the marimba chimes off?
The Claymorphism 3D Habit Check Card synthesizes its own marimba notes in the browser with the Web Audio API, so there are no audio files to host. Checking a row plays an ascending warm wooden chime, unchecking plays a mellow pop, and reaching 5/5 plays a short arpeggio chord. A mute toggle sits in the collapsed bottom-right corner capsule, and sound only starts after the first tap.

### What happens when all five rituals are checked in the Claymorphism 3D Habit Check Card?
When the Claymorphism 3D Habit Check Card reaches 5/5, the circular clay completion meter springs past its mark, a small burst of pastel clay confetti dots pops inside the card header, and a marimba chord plays. The footer label switches to your completion badge text, and a small Reset 3/5 button appears so you can replay the 3/5 to 5/5 celebration.

### Is the Claymorphism 3D Habit Check Card free to use, and can I copy the component into my own app?
The Claymorphism 3D Habit Check Card prompt and its DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0, and Pro is needed for commercial or client work. A collapsed capsule in the bottom-right corner opens a code drawer with a copyable React and Tailwind CSS component snippet, so you can paste the standalone card into your own project.

### Can I embed the Claymorphism 3D Habit Check Card inside an existing wellness or planner app?
Yes. The Claymorphism 3D Habit Check Card is built as a standalone card with no navigation, marketing copy or footer clutter, so it drops into a page or app screen as a single centered element. The code drawer exports a standalone React and TypeScript component with keyboard support, and you can rename the brand, card title and subtitle to match your product.

### How do I install or reuse the Claymorphism 3D Habit Check Card UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/claymorphism-3d-habit-check-card.json for direct React + Tailwind integration, or copy the prompt (npx vibefather add claymorphism-3d-habit-check-card) and replace [BRAND], [CARD_TITLE], [CARD_SUBTITLE] and [COMPLETION_BADGE] inside Claude Code, Cursor, or Codex.

### Does Claymorphism 3D Habit Check Card work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Claymorphism 3D Habit Check Card includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Can I use Claymorphism 3D Habit Check Card in personal and commercial projects?
Claymorphism 3D Habit Check Card's live demo, prompt, DESIGN.md, and shadcn Registry endpoint are free for personal non-commercial projects under CC BY-NC 4.0. Commercial apps and client delivery require VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Claymorphism 3D Habit Check Card on VibeFather](https://vibefather.ai/components/claymorphism-3d-habit-check-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
