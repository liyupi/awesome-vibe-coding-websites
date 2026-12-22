# Daily Journal Mood Tracker App

> Zero-bezel mobile daily reflection journal with 5-mood check-in, 12-week SVG heatmap, and insights.

<a href="https://vibefather.ai/templates/daily-journal-mood-tracker-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/daily-journal-mood-tracker-app/333cd423-aca1-4e1a-9aaf-885eff93a282/webp.591b45516e.webp" width="100%" alt="Daily Journal Mood Tracker App — Mobile-First Daily Journal &amp; Mood Heatmap PWA built by MiniMax M4 and Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/daily-journal-mood-tracker-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Daily Journal Mood Tracker App is a warm, tactile zero-bezel mobile-first reflection journal and mood pattern tracker PWA crafted for personal wellness makers, mindful writers, and mobile product designers. Rendering edge-to-edge on mobile and centered calmly at 440px on desktop with zero artificial phone frames, the app opens onto a tranquil warm-linen Today check-in canvas. Users tap one of five botanical mood tokens—Radiant, Grounded, Reflective, Stretched, or Weary—adjust an energy level slider, tag daily habits (Deep Work, Walk, Reading, Good Sleep, Friends, Coffee), optionally shuffle a thoughtful reflection prompt, and save a freeform entry straight into localStorage. The searchable Timeline feed organizes past entries with serene editorial typography, mood color pills, and instant edit or delete controls. Switching to the Insights tab unveils an interactive 12-week SVG Mood Mosaic Heatmap where tapping any past day tile previews that day's reflection, paired with mood distribution bars, writing streak counter, and top habit-to-mood correlations plus one-click JSON journal backup export. Built with Vite, React, TypeScript, Tailwind CSS, and self-hosted Fraunces, Plus Jakarta Sans, and IBM Plex Mono fonts, the entire journal remains private and completely offline.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Mobile App](../../types/mobile-app.md), [Personal Site](../../types/personal.md) |
| Style | [Editorial](../../styles/editorial.md), [Minimal](../../styles/minimal.md) |
| Effects | Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/minimax.svg" width="13" height="13" alt=""> [MiniMax M4](../../models/minimax-m4.md) in MiniMax Code, <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/daily-journal-mood-tracker-app?case=333cd423-aca1-4e1a-9aaf-885eff93a282&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/daily-journal-mood-tracker-app/333cd423-aca1-4e1a-9aaf-885eff93a282/shot_desktop.a59cf3c8e9.webp" width="100%" alt="Daily Journal Mood Tracker App — Sunnote — Botanical Mood Journal, built by MiniMax M4 in MiniMax Code"></a><br>
<b>Sunnote — Botanical Mood Journal</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/minimax.svg" width="12" height="12" alt="">&nbsp;MiniMax M4 in MiniMax Code · <a href="https://vibefather.ai/templates/daily-journal-mood-tracker-app?case=333cd423-aca1-4e1a-9aaf-885eff93a282&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/daily-journal-mood-tracker-app?case=f5f8ade3-5e09-4ba7-ab2a-ab71f2f07f68&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/daily-journal-mood-tracker-app/f5f8ade3-5e09-4ba7-ab2a-ab71f2f07f68/shot_desktop.27d892b0ec.webp" width="100%" alt="Daily Journal Mood Tracker App — FolioDay — Mindful Reflection PWA, built by Gemini 4 Neon in Antigravity"></a><br>
<b>FolioDay — Mindful Reflection PWA</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/daily-journal-mood-tracker-app?case=f5f8ade3-5e09-4ba7-ab2a-ab71f2f07f68&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Journal app name | FolioDay |
| `[GREETING_NAME]` | User first name | Maya |
| `[DAILY_GOAL_WORDS]` | Gentle writing cue | 80 words |
| `[DEFAULT_PROMPT]` | Initial reflection prompt | What gave you quiet energy today, and what drained it? |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add daily-journal-mood-tracker-app` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A therapist or coach sharing a reflection tool: set BRAND to your practice name, keep the five moods, and rewrite the twelve prompts around your session themes.
- A wellness creator building a habit tracker: repurpose the habit tags for your own routines and use the correlation card to show which habits pair with good days.
- An indie founder shipping a private journal: set GREETING_NAME as a placeholder, adjust DAILY_GOAL_WORDS, and point the JSON export at your own backup instructions.
- A mobile product designer testing a PWA: keep the zero-bezel shell and 440px desktop column, then swap the botanical mood glyphs for your own icon set.

## FAQ

### How do I change the mood labels and habits in the Daily Journal Mood Tracker App?
The Daily Journal Mood Tracker App ships with five botanical mood tokens (Radiant, Grounded, Reflective, Stretched, Weary) and eight habit tags, including Deep Work, Walk and Good Sleep. The prompt keeps all copy in one content file keyed by section, so you can rename moods, add or drop habits and rewrite the reflection prompts without touching layout or motion. Ask your AI agent to update that content file and keep the same tone.

### Where does the Daily Journal Mood Tracker App store journal entries, and can I export them?
The Daily Journal Mood Tracker App saves every entry to localStorage in the browser, so the journal stays private and works offline with no backend or external API. A JSON Export button in the top header lets you download a backup of your entries, and the Insights tab includes a one-click JSON journal backup export as well. Restoring means writing entries back into the same browser storage.

### What does the 12-week mood heatmap in the Daily Journal Mood Tracker App show?
The Insights tab of the Daily Journal Mood Tracker App renders a 12-week SVG Mood Mosaic Heatmap of 84 color-coded day tiles. Tapping any tile previews that day's mood, energy level, habit tags and a note snippet, and saving a Today entry updates the latest tile and the Insights counts immediately. Mood distribution bars and top habit-to-mood correlations sit alongside it.

### Can I rename the app and greeting in the Daily Journal Mood Tracker App?
Yes. The Daily Journal Mood Tracker App exposes four variables: BRAND for the app name, GREETING_NAME for the first name in the quiet daily greeting, DEFAULT_PROMPT for the starter reflection question, and DAILY_GOAL_WORDS for the soft writing target badge. Set them before you generate, then rewrite any headline or label that still references the default values so the copy stays consistent.

### Is the Daily Journal Mood Tracker App prompt free to use?
The Daily Journal Mood Tracker App prompt and its DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. Commercial use, client work and the source code of the live demos require a VibeFather Pro license. The page shows the brief, stack and variables publicly, and Pro members see the full prompt. Two demos, FolioDay and Sunnote, were built from it with Gemini 4 Neon and MiniMax M4.

### How do I build a daily journal mood tracker app template with AI?
Copy the prompt from this page or run npx vibefather add daily-journal-mood-tracker-app, replace [BRAND], [GREETING_NAME], [DAILY_GOAL_WORDS] and [DEFAULT_PROMPT] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Daily Journal Mood Tracker App template demo?
The Sunnote — Botanical Mood Journal case was built by MiniMax M4 in MiniMax Code; the FolioDay — Mindful Reflection PWA case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Daily Journal Mood Tracker App template use?
Daily Journal Mood Tracker App is a single-page website template tailored for personal branding and fun & play, built with React and Tailwind CSS and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Daily Journal Mood Tracker App template for a client or a business?
The Daily Journal Mood Tracker App template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Daily Journal Mood Tracker App template work on mobile?
Yes. Every Daily Journal Mood Tracker App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Daily Journal Mood Tracker App on VibeFather](https://vibefather.ai/templates/daily-journal-mood-tracker-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
