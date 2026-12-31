# Spaced-Repetition Language Study App <sup>PRO</sup>

> Minimalist warm-paper SRS flashcard app with 3D flip cards, SM-2 intervals, phonetics, and retention curves.

<a href="https://vibefather.ai/templates/language-flashcard-srs-study-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/language-flashcard-srs-study-app/d3baafd0-9586-4568-bfe7-e6826411e311/webp.923577a7ac.webp" width="100%" alt="Spaced-Repetition Language Study App — Warm-Paper Editorial SRS Flashcard App built by GPT-6.3 Astra"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/language-flashcard-srs-study-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

This minimalist spaced-repetition study application brings calm bookcraft typography and genuine SM-2 memory scheduling to language learners on mobile, tablet, and desktop. Designed as a true three-breakpoint responsive web app with a native-feeling bottom tab bar on mobile viewports and an editorial left rail paired with a spacious study stage on larger screens, it fills the browser directly without any artificial phone frame. Opening straight into an active review session, learners flip tactile 3D paper vocabulary cards across four preloaded decks in Japanese, Spanish, French, and German, rating recall with live Again, Hard, Good, and Easy SM-2 interval calculations and keyboard shortcuts. A built-in pronunciation control drives the browser Web Speech synthesizer at natural or 0.7x articulation speed with a soft procedural Web Audio fallback, paired with a toggleable IPA phonetic, pitch-accent, and syllable breakdown strip. The retention workspace pairs an interactive SVG Ebbinghaus forgetting-and-retention curve simulator with a ten-week rolling daily review heatmap labeled cleanly by relative week and weekday with zero calendar dates. A full deck editor supports instant search, creating or editing cards, exporting formatted JSON deck backups, and importing JSON decks directly into localStorage. All vocabulary content, decks, and learner defaults live in a single content module driven by five clean variables so anyone can rebrand the study space or adapt it to any subject.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../categories/saas-ai-apps.md) |
| Site type | [Mobile App](../../types/mobile-app.md), [Dashboard](../../types/dashboard.md) |
| Style | [Warm Paper](../../styles/warm-paper.md), [Minimal](../../styles/minimal.md), [Editorial](../../styles/editorial.md) |
| Effects | 3D / WebGL, Micro-interactions, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 4 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/templates/language-flashcard-srs-study-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/language-flashcard-srs-study-app?case=d3baafd0-9586-4568-bfe7-e6826411e311&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/language-flashcard-srs-study-app/d3baafd0-9586-4568-bfe7-e6826411e311/shot_desktop.6464f65797.webp" width="100%" alt="Spaced-Repetition Language Study App — Multilingual vocabulary SRS, built by GPT-6.3 Astra in Codex"></a><br>
<b>Multilingual vocabulary SRS</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/templates/language-flashcard-srs-study-app?case=d3baafd0-9586-4568-bfe7-e6826411e311&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | App brand name | LexiPulse |
| `[LEARNER_NAME]` | Learner first name | Elena |
| `[DEFAULT_DECK]` | Initial active language deck | Japanese |
| `[DAILY_GOAL]` | Daily card review target | 25 |
| `[TTS_ACCENT_SPEED]` | Default pronunciation playback rate | 1.0 |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/language-flashcard-srs-study-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A university language department: set the brand to your faculty name, keep the four decks, and import JSON decks for each course module.
- A private tutor: set the learner name to each student, lower the daily goal, and export decks so students can import them at home.
- A medical or law exam coach: rename the brand, replace the vocabulary with terminology decks, and keep the retention curve and heatmap.
- A polyglot self-learner: choose your strongest language as the default deck, raise the daily target, and start playback at 0.7x for new scripts.

## FAQ

### How do I change the brand name, learner name and daily review goal in the study app?
The Spaced-Repetition Language Study App keeps its brand strings, learner defaults and deck content in one content file driven by five variables. Set the brand name (default LexiPulse), the learner first name (default Elena), the deck that opens first (Japanese, Spanish, French or German), the daily review target (default 25) and the default pronunciation speed of 1.0 or 0.7. Edit those values and the rail, headers, goal progress ring and document title update together.

### How does the SM-2 scheduling work when I rate a card Again, Hard, Good or Easy?
The Spaced-Repetition Language Study App runs genuine SM-2 scheduling, so each rating recalculates the card's ease factor, interval in days and status of new, learning, review or mature. Again, Hard, Good and Easy each show a live preview of the next interval before you commit, and the ease factor never drops below a floor of 1.30. Keyboard shortcuts let you rate cards without reaching for the mouse.

### Can learners hear the words pronounced and see phonetics in the flashcard app?
The Spaced-Repetition Language Study App uses the browser's built-in speech synthesis to pronounce each term in its own language, at natural pace or a slower 0.7x speed you can toggle live, with a gentle procedural audio fallback and a persistent mute control. A toggleable strip alongside each card shows the IPA phonetics, pitch accent and syllable breakdown, plus reading aids for Japanese kana.

### How do I add my own vocabulary and back up decks in the study app?
The deck editor in the Spaced-Repetition Language Study App has instant search, lets you create and edit cards, and writes everything to browser storage so progress survives a refresh. You can export decks as formatted JSON backups and import a JSON deck straight back in, so a class set of vocabulary can be shared between learners. Reset Demo Library restores the four preloaded decks and clears your edits.

### Can I use this spaced-repetition template for client work or a paid course?
Commercial and client use of the Spaced-Repetition Language Study App requires a VibeFather Pro membership. The brief, stack and variables are shown publicly, while the full prompt and the demo source code come with Pro. Free templates' prompts and every DESIGN.md are licensed for personal, non-commercial use only, so a tutoring business or paid course needs Pro before you ship.

### How do I build a Spaced-Repetition language study app template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add language-flashcard-srs-study-app, replace [BRAND], [LEARNER_NAME], [DEFAULT_DECK] and [DAILY_GOAL] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Spaced-Repetition Language Study App template demo?
The Multilingual vocabulary SRS case was built by GPT-6.3 Astra in Codex. Each build used the published prompt with nothing added.

### What tech stack and pages does the Spaced-Repetition Language Study App template use?
Spaced-Repetition Language Study App is a 4-page website template tailored for teaching & explaining and data & metrics, built with React and Tailwind CSS and 3d / webgl, micro-interactions and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Spaced-Repetition Language Study App template free to use?
Spaced-Repetition Language Study App is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Spaced-Repetition Language Study App template work on mobile?
Yes. Every Spaced-Repetition Language Study App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More SaaS, AI & App Sites](../../categories/saas-ai-apps.md) · [Spaced-Repetition Language Study App on VibeFather](https://vibefather.ai/templates/language-flashcard-srs-study-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
